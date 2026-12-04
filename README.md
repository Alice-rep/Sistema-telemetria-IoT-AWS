# Sistema-telemetria-IoT-AWS
Documentação de sistema de arquitetura híbrida para frota de milhares de caminhões
# 👁️ RETINA — Arquitetura Distribuída em Nuvem para Telemetria IoT

Projeto de arquitetura de sistemas distribuídos focado no rastreamento e monitoramento em tempo real de uma frota de milhares de caminhões, integrando **Edge Computing** e serviços gerenciados da **AWS**.

---

## 🎯 O Desafio e Contexto do Projeto

Este projeto nasceu como um desafio de arquitetura de soluções baseado na trilha **AWS Cloud Foundations** (Sistemas Distribuídos). 

**O Cenário:** Uma empresa de logística precisava modernizar seu sistema de rastreamento de frotas, saindo de um modelo tradicional para uma arquitetura distribuída baseada em microsserviços. O sistema deveria:
* Receber telemetria contínua via **HTTP/HTTPS** de milhares de sensores IoT embarcados em veículos corporativos.
* Processar os dados de forma paralela, absorvendo picos repentinos de tráfego (como o início do turno da frota) sem degradação.
* Garantir armazenamento distribuído e não relacional (**NoSQL**) de alta vazão para coordenadas e métricas em tempo real.
* Aplicar boas práticas de segurança em nuvem seguindo o **Modelo de Responsabilidade Compartilhada da AWS**.

### 💡 A Solução: Sistema RETINA
Para atender a esses requisitos, foi projetada uma arquitetura híbrida (**Edge + Cloud**) dividida em duas frentes operacionais:
* **RETINA Driver:** Aplicativo embarcado para motoristas que exibe estado da conexão, latência em tempo real, histórico de retentativas (*retries*), telemetria da carga e canal direto com o suporte.
* **RETINA Support:** Painel operacional para a equipe de suporte monitorar a saúde da frota, responder chamados e analisar pacotes suspeitos ou malformados sinalizados pelo **Amazon CloudWatch**.


---

## 🏗️ Arquitetura do Sistema

### 1. Visão Macro (Edge, WAN e Cloud)
![Diagrama de Sistema RETINA](assets/arquitetura-do-sistema.png)

### 2. Detalhamento Interno da VPC (Microsserviços)
![Diagrama de Microsserviços VPC](assets/microservicos-vpc.png)

---

## 🗄️ Por que NoSQL (Amazon DynamoDB) em vez de SQL?

A escolha do **Amazon DynamoDB** em detrimento de bancos relacionais tradicionais (SQL) baseia-se em três pilares técnicos:
1. **Alta Taxa de Escrita (*Throughput*):** Em uma frota de 3.000 caminhões enviando pacotes a cada 10 segundos (~300 escritas/segundo contínuas), o DynamoDB escala horizontalmente de forma nativa sem exigir particionamento manual complexo prévio.
2. **Padrão de Leitura Temporal:** Os dados de telemetria são consultados por intervalos de tempo específicos, dispensando *JOINs* relacionais custosos entre múltiplas tabelas.
3. **Flexibilidade de Esquema (*Schema-less*):** Novos atributos de sensores (ex: novos parâmetros de refrigeração) podem ser adicionados aos payloads JSON sem exigir migrações de tabela ou *downtime*.

---

## ⚡ Escalabilidade e Controle de Concorrência

Para evitar picos simultâneos de requisições (*Thundering Herd Problem*) no início dos turnos ou em sincronizações periódicas:
* **Agendamento Cadenciado em 30 Grupos:** Cada veículo é atribuído a um dos 30 grupos de transmissão utilizando o **ID único de usuário** como indexador. Os envios são distribuídos em janelas escalonadas de `0.33s` dentro de um ciclo de `10s`:
  * *Grupo 01:* `0.00s`, `10.00s`, `20.00s`...
  * *Grupo 02:* `0.33s`, `10.33s`, `20.33s`...
  * *Grupo 30:* `9.66s`, `19.66s`, `29.66s`...
* **Elasticidade na Nuvem:** O tráfego passa pelo **API Gateway** e é distribuído por um **Elastic Load Balancer (ELB)** entre instâncias **EC2** gerenciadas por um **Auto Scaling Group (ASG)**, escalando automaticamente conforme métricas monitoradas pelo **CloudWatch**.

---

## 🛡️ Resiliência, Tolerância a Falhas e Edge Computing

Como caminhões transitam por áreas com instabilidade de sinal, o módulo embarcado implementa mecanismos de *failsafe*:
* **Fallback e Armazenamento Local:** Se a latência do servidor ultrapassar **450ms** (*Timeout*), o módulo entra em *standby* e armazena até 1 dia de telemetria localmente.
* **Simplificação de Payload (Deduplicação):** Quando o veículo permanece parado no mesmo local, o JSON é compactado registrando apenas o *timestamp* inicial e o primeiro *timestamp* após a movimentação.
* **Exponential Backoff:** Em caso de queda de conexão, o sistema executa **3 tentativas de reenvio** com espaçamento exponencial (`4s`, `16s` e `64s`).
* **Idempotência via UUID:** Cada pacote recebe um identificador único universal (**UUID**) gerado na borda (*Edge*). Instâncias EC2 ignoram UUIDs já gravados no DynamoDB, evitando duplicidade de dados após retentativas de rede.
* **Tabela de Quarentena:** Payloads com formatação inválida ou suspeita (ex: formato de hora no campo de coordenadas) são isolados em uma tabela de quarentena no DynamoDB e geram alertas via CloudWatch para análise da equipe de suporte.

---

## 🔐 Segurança e Responsabilidade Compartilhada (AWS)

O sistema aplica criptografia em trânsito (**HTTPS / TLS 1.2+**), criptografia em repouso (**AWS KMS**) e políticas de menor privilégio via **IAM** (sem chaves estáticas nas instâncias EC2).

| Camada | Responsabilidade da AWS | Responsabilidade do Sistema RETINA |
| :--- | :--- | :--- |
| **Física** | Segurança física dos Data Centers. | Nenhuma (sem acesso físico). |
| **Infraestrutura** | Disponibilidade do DynamoDB, KMS, API Gateway, CloudWatch e Shield Standard. | Configuração dos serviços, políticas de backup e recuperação. |
| **Rede** | Infraestrutura global e proteção básica contra DDoS. | Configuração de VPC, Security Groups e ELB interno. |
| **Identidade e Acesso** | Infraestrutura do AWS IAM. | Políticas de menor privilégio, roles IAM para EC2 e segregação de acesso do suporte (alto vs. baixo privilégio). |
| **Dados** | Criptografia subjacente dos serviços gerenciados. | Obrigatoriedade de TLS 1.2+, gestão de chaves KMS, tabela de quarentena, UUID e conformidade com a LGPD. |
| **Monitoramento** | Atualização dos serviços gerenciados. | Atualização do SO das instâncias EC2, microsserviços e resposta a incidentes. |

---

## 📚 Glossário de Componentes

| Componente | Camada | Função no Sistema |
| :--- | :--- | :--- |
| **Sensores do Caminhão** | Edge | Coletam telemetria bruta (temperatura, localização, velocidade média). |
| **Módulo Principal** | Edge | Processa dados localmente, gera UUIDs, aplica simplificação de JSON e gerencia o buffer local. |
| **App do Motorista** | Edge | Exibe status da rede, latência, histórico de *retries* e canal de suporte. |
| **API Gateway** | Cloud (Entrada) | Porta de entrada HTTPS; valida IDs de usuários autenticados. |
| **ELB & Auto Scaling** | Cloud (Compute) | Distribui requisições e ajusta a quantidade de instâncias EC2 sob demanda. |
| **EC2 (Microsserviços)** | Cloud (Compute) | Valida integridade e formatação do payload, roteando dados válidos ou suspeitos. |
| **Amazon DynamoDB** | Cloud (Database) | Armazena dados válidos (evitando duplicatas via UUID) e isola anomalias na tabela de quarentena. |
| **AWS KMS** | Cloud (Segurança) | Gerencia chaves de criptografia para proteção de dados sensíveis em repouso. |
| **Amazon CloudWatch** | Cloud (Observabilidade) | Monitora métricas de infraestrutura e dispara alertas de anomalias para a equipe de suporte. |

---

## 📄 Contexto Acadêmico
* **Autora:** Alice de Almeida Pimenta
* **Disciplina:** Sistemas Distribuídos (Projeto A3 — Trilha AWS Cloud Foundations)



* 📄 **[Acessar / Baixar Documentação Completa (PDF)]](Documentacao-RETINA-AWS.pdf)**
