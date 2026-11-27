<div align="center">

<br />

# DOUROVINHOS MOBILE SALES
### Análise Funcional · Engenharia de Requisitos · Processos (Offline-First HORECA)

*"Compreender precede transformar."*

<br />

![Baseline](https://img.shields.io/badge/BASELINE-v2.3%20PRE--BUILD-0A111D?style=for-the-badge&labelColor=1E232B&color=C1A673)
![Role](https://img.shields.io/badge/PAPEL-ANALISTA%20FUNCIONAL-0A111D?style=for-the-badge&labelColor=1E232B&color=0A111D)
![Domain](https://img.shields.io/badge/DOMÍNIO-DISTRIBUIÇÃO%20%7C%20HORECA-0A111D?style=for-the-badge&labelColor=1E232B&color=0A111D)
![Gates](https://img.shields.io/badge/ÂMBITO-GATES%20G0--G3%20%7C%20G4%20BLOQ.-1E232B?style=for-the-badge&labelColor=12151A&color=C1A673)

<br />

![DouroVinhos Cover](./assets/project-cover.png)

</div>

---

> **Declaração de Natureza do Projeto & Integridade Probatória (Pre-Build)**  
> Este repositório apresenta um **Estudo de Caso Anonimizado de Análise Funcional e Engenharia de Requisitos** (*DouroVinhos Premium Lda.*), originado a partir de conversas reais de levantamento exploratório com o gestor comercial de uma cave e distribuidora vitivinícola no Norte de Portugal. A iniciativa não avançou para contratação devido à resistência cultural da direção sénior à adoção tecnológica, sendo estruturada como **Baseline Documental v2.3 (Pre-Build)** para demonstração rigorosa de competências em Análise Funcional.  
> **Não há código em produção, testes executados, UAT assinado ou aprovação comercial/Go-Live neste repositório.**

---

## 01 · O Desafio de Negócio

A **DouroVinhos Premium Lda.** atua na distribuição de vinhos no canal **HORECA** (hotéis, restaurantes e cafetarias) no Norte de Portugal com uma força de **15 vendedores externos**, equipa de Backoffice e **ERP PHC**.

A operação manual em caves e adegas subterrâneas sem cobertura móvel gerava quatro vulnerabilidades estruturais:

| Dor Operacional | Causa Raiz | Impacto no Negócio |
| :--- | :--- | :--- |
| **Stock Fantasma & Ruturas Tardias** | Pedidos anotados em papel e enviados horas depois via WhatsApp para redigitação no ERP PHC (`EV-001`, `EV-004`). | Promessa de stock já consumido, cancelamentos tardios e perda de confiança no canal HORECA. |
| **Exposição de Margem e Crédito** | Ausência de visibilidade offline sobre as **5 tabelas de preço**, piso `Preco_Minimo` e limite de crédito (`EV-005`, `EV-009`, `EV-012`). | Vendas abaixo da margem sem rasto de aprovação e risco de incobráveis. |
| **Retrabalho Administrativo** | Consolidação e transcrição manual diária de pedidos de 15 vendedores (`EV-002` — baseline a cronometrar em `Q-009`). | Erro humano na troca de colheitas/moradas e carga operacional na sede. |
| **Restrição de ERP Legado** | O ERP PHC atual não possui API REST síncrona nativa; opera via Views SQL e Job batch a cada 10 minutos (`EV-003`). | Inviabiliza reserva síncrona de stock em tempo real a partir do terreno. |

---

## 02 · A Solução Especificada (Offline-First & Consistência Eventual)

Para equilibrar **autonomia comercial em caves sem rede** com **proteção de margem, crédito e integridade do ERP PHC**, a solução foi desenhada sobre seis pilares funcionais e de governação:

| Pilar | Decisão Especificada (`v2.3`) | Referência |
| :--- | :--- | :--- |
| **1. Operação Offline-First** | Captura autónoma com autosave de `Rascunho`, persistência transacional na `Outbox` (`ID_Mobile` UUID v4) e imutabilidade pós-submissão na App. | `D10` · `D15` · `DEC-002` · `DEC-007` |
| **2. Full Sync Atómico & Freshness** | Sincronização matinal `INT-001` em modo **Full Sync Atómico** (`catalog_version`, `checksum_sha256`, rollback em falha). Alerta visual `> 12h`; bloqueio apenas de finalização de novos pedidos `> 24h` via relógio monotónico (mantendo catálogo e envio da Outbox). | `D11` · `D12-FS` · `D18` · `DEC-008` |
| **3. 5 Tabelas & Exceção por Alçada** | Pré-preenchimento automático de `Preco_Unit` pelas 5 tabelas (`PVP`, `Revenda A/B`, `Distribuidor`, `VIP`). Abaixo de `Preco_Minimo` (sem senha fixa offline): submissão condicional com `Motivo` + `Audit_Event` -> estado `Suspenso` -> **Nuno (`<= 10,00%`)** ou **António (`> 10,00%`)** em até **48h úteis (`Europe/Lisbon` + `PT-HOLIDAYS-YYYY`)**, decisão atómica multi-linha e anti-replay. | `D12` (`BRL-002`, `BRL-006`) · `DEC-005` · `DEC-006` |
| **4. Bonificação 12+1 & Revalidação Central** | Fórmula `floor(Qtd_Base / 12)` em todos os múltiplos (`12+1`, `24+2`, `36+3`, `48+4`) com revalidação obrigatória no Middleware (`HTTP 400` em bypass) e verificação de stock físico total (`Qtd_Base + Qtd_Oferta`) no Job ERP. | `D12` (`BRL-001`) · `D14` (`AC-002.4/.5`) |
| **5. Crédito + Outbox & Rutura FIFO** | Validação local somando pedidos do mesmo cliente já na Outbox (`BRL-003`). Job ERP de 10 min processa por ordem **FIFO (`ID_Seq ASC`)**, criando encomenda antes de marcar `Sucesso` e encaminhando ruturas para `Suspenso` (Backoffice). | `D12` (`BRL-003`, `BRL-004`) · `D07` · `DEC-001` |
| **6. Contrato Distribuído & Segurança G4** | Matriz distribuída `App ↔ Middleware ↔ ERP` (`202/409/400/401/403/404/5xx`), 5 retries com backoff `[1m, 5m, 15m, 30m, 60m]` -> DLQ TI (30 dias), reconciliação via `INT-004` e especificação de segurança/STRIDE (`OAuth2/JWT`, *device binding*, segregação `Vendedor_ID`, *wipe* remoto) como pré-condição bloqueante do Gate G4. | `D15` · `D18` · `D22` (`TC-012`) |

---

## 03 · Arquitetura Visual (BPMN 2.0.2 & UML 2.5.1)

### Processo Proposto (TO-BE — BPMN 2.0.2 · `PROC-002`)
![BPMN TO-BE](./diagrams/02_bpmn_to_be_proc002.png)

### Modelo de Dados Lógico (ERD — UML 2.5.1 · 9 Entidades Canónicas)
![ERD Lógico](./diagrams/05_uml_erd_logical.png)

### Máquina de Estados (UML 2.5.1 · Ciclo de Vida do Pedido)
![Máquina de Estados](./diagrams/04_uml_state_model.png)

<details>
<summary><strong>Ver restantes diagramas (BPMN AS-IS · Casos de Uso UML · Sequência de Integração)</strong></summary>

<br />

#### Processo Atual (AS-IS — BPMN 2.0.2 · `PROC-001`)
![BPMN AS-IS](./diagrams/01_bpmn_as_is_proc001.png)

#### Casos de Uso (UML 2.5.1 · Fronteira Única `UC-01` a `UC-07`)
![Casos de Uso](./diagrams/03_uml_use_cases.png)

#### Sequência de Integração (`INT-002` / `INT-003` / `INT-004`)
![Diagrama de Sequência](./diagrams/06_uml_sequence_integration.png)

</details>

---

## 04 · Arquitetura Documental da Baseline (`v2.3`)

Todos os **21 artefactos individuais** encontram-se reconciliados na versão **v2.3** (sem adendas externas) e organizados por fase do ciclo de Análise Funcional:

* **[`D00_Indice_Mestre_e_Configuracao_v2.3.docx`](./D00_Indice_Mestre_e_Configuracao_v2.3.docx)** — Índice mestre, taxonomia oficial de 7 estados, corte de escopo e registo de IDs não aplicáveis (`D09`, `D17`, `D19`, `D21`, `D24–D26`).

### [`01_Discovery_and_Scope/`](./01_Discovery_and_Scope/) · Gates G0–G2
* `D01` — Problem / Opportunity Statement *(evidências, hipóteses e KPIs separados Backoffice vs. Vendedores)*
* `D02` — Solution Vision & Scope *(fronteiras MVP vs. R1.1/Fase 2, personas e alçadas)*
* `D03` — Business Case / Value Hypothesis *(Light Business Case, opções e direcionadores TCO)*
* `D04` — Stakeholder Register & RACI *(regra estrita de exatamente um `A` por decisão e gate)*
* `D05` — Discovery Dossier, Evidence Ledger & Disposição *(fontes reconstituídas `Anexo A` + disposição integral `DISC-01..08`)*

### [`02_Process_and_Rules/`](./02_Process_and_Rules/) · Gates G1–G3
* `D06` — AS-IS Process Model *(BPMN 2.0.2 com eventos de espera e rotulagem facto vs. `[hipótese analítica]`)*
* `D07` — TO-BE Process Model *(BPMN 2.0.2 com Data Stores, Message Flows e ramo de alçada)*
* `D08` — Glossary & Conceptual Domain Model *(linguagem ubíqua, `Europe/Lisbon`, `Sync_Substatus` e escala MoSCoW)*
* `D12` — Business Rules Catalogue *(`BRL-001` a `BRL-006` com fórmulas, múltiplos 12+1 e invariantes multi-linha)*

### [`03_Requirements_and_UseCases/`](./03_Requirements_and_UseCases/) · Gate G3
* `D10` — Functional Requirements Catalogue *(`FR-001` a `FR-012` atómicos, livres de prescrição tecnológica)*
* `D11` — Quality Attributes / NFR Catalogue *(taxonomia exata `ISO/IEC 25010:2023` e origem de limiares)*
* `D12-FS` — Functional Specification End-to-End *(fluxo determinístico Fases 1–6 e códigos `VAL-001..008` / `SYNC-001..003`)*
* `D13` — Use Cases & User Stories *(`UC-01` a `UC-07` em fronteira única UML 2.5.1 e `US-01` a `US-06`)*
* `D14` — Acceptance Criteria Catalogue *(cenários BDD Given/When/Then `AC-001` a `AC-013`, limites e negativos)*
* `D15` — State Model & Distributed Matrix *(6 estados canónicos, matriz distribuída `App/Mid/ERP`, retry/DLQ e `INT-004`)*

### [`04_Data_and_Integration/`](./04_Data_and_Integration/) · Gate G3 (Lógico/Funcional) · Gate G4 (Técnico)
* `D16` — Data Dictionary & Logical Data Model *(ERD 9 entidades, constraints anti-replay e mapeamento de estados)*
* `D18` — Integration Contracts & Security Spec *(schema JSON Full Sync `INT-001`, sequência UML e Threat Model STRIDE)*

### [`05_Governance_and_Verification/`](./05_Governance_and_Verification/) · Gate G3
* `D20` — Decision Log & RAID Register *(`DEC-001` a `DEC-008` como propostas pendentes + riscos/dependências)*
* `D22` — Verification Scenarios *(`TC-001` a `TC-012` — 13 cenários `Not Run`, separando acessibilidade `TC-011b` de segurança `TC-012`)*
* `D23` — RTM & Audit Response *(rastreabilidade bidirecional contínua `N-01..N-12` + Painel de 7 Estados)*

---

## 05 · Painel de Maturidade & Estado Real (`v2.3`)

Para total transparência probatória, cada dimensão de maturidade é reportada separadamente:

| Dimensão | Estado Atual | Universo / Fórmula | Evidência |
| :--- | :---: | :--- | :--- |
| **Especificado** | `100%` | `12/12` Necessidades MVP (`N-01..N-12`) | Baseline documental `D00–D23 v2.3` reconciliada. |
| **Rastreado** | `100%` | `12/12` MVP + `8/8` Discovery (`DISC-01..08`) | RTM bidirecional + disposição integral em `D05` e `D23`. |
| **Bloqueado (G4)** | `1 P0 Téc.` | `Q-001 / DEP-02` (Segurança Técnica) | Especificado em `D18 §3`; aguarda aprovação/implementação TI. |
| **Implementado** | `0%` | `0/12` FRs em build candidata | Fase `Pre-Build` (sem código produtivo neste repositório). |
| **Executado / Passou** | `0%` | `0/13` Cenários (`TC-001..TC-012`) | Estado `Not Run` (sem ambiente PHC — `DEP-01`). |
| **Aceite / Aprovado** | `0%` | `0/8` Gates (`G0–G7`) | Estudo de caso de portfólio; aprovação comercial pendente. |

---

## 06 · Evolução Metodológica (`v1.0 → v2.3`)

Este repositório preserva em [`99_Archive_Superseded/`](./99_Archive_Superseded/) a versão histórica inicial (*superseded*) para evidenciar a evolução de rigor técnico:

| Dimensão | Versão Histórica (`v1.0 / Doc. A`) | Baseline Atual (`v2.3`) |
| :--- | :--- | :--- |
| **Integridade Factual** | Misturava especificação com alegações de "Project Completed" e "Go-Live". | Separação estrita em **7 estados de maturidade** (`Pre-Build` / `Not Run`). |
| **Discovery & Escopo** | Requisitos elicitados desapareciam sem registo; Recolhas misturadas no MVP. | Disposição formal de 100% do Discovery (`DISC-01..08`); R1.1 formalmente diferida. |
| **Regras de Negócio** | Senha fixa offline para preço mínimo; sem origem do preço; bypass 12+1. | 5 tabelas (`BRL-006`); alçada offline Nuno/António em `Suspenso` (48h úteis, anti-replay); revalidação central `BRL-001/002`. |
| **Modelação & Contratos** | Diagramas desconectados e contratos genéricos. | BPMN 2.0.2 + UML 2.5.1 reconciliados, Full Sync atómico, Matriz Distribuída e Threat Model STRIDE. |

---

## 07 · Próximos Passos (Pós-Baseline FA)

Para evoluir esta baseline documental para um produto validado em ambiente real, o caminho crítico exige:
1. **Gate G4 (Engenharia & Segurança):** Aprovação formal do Threat Model (`Q-001`), schemas JSON executáveis `INT-002..004`, modelo físico (DDL/migrations/índices) e ambiente de homologação PHC (`DEP-01`).
2. **Gate G5–G6 (Build, QA & UAT):** Execução dos 13 cenários (`TC-001..TC-012`) com logs reproduzíveis, medição de baseline quantitativa (`Q-002/Q-009`), fecho fiscal de IVA (`Q-005/Q-008`) e UAT assinado.

---

<div align="center">

<br />

<img src="./assets/jd_logo_dark_official.png" alt="Jaqueline Daniel" height="44" />

<br />
**Análise de Negócios · Análise Funcional · Processos**  
Porto, Portugal

<br />

[![Site Oficial](https://img.shields.io/badge/SITE%20OFICIAL-WWW.JAQUELINEDANIEL.COM-C1A673?style=for-the-badge&labelColor=0A111D)](https://www.jaquelinedaniel.com)
[![GitHub](https://img.shields.io/badge/GITHUB-JAQUELINEDANIEL--PT-0A111D?style=for-the-badge&labelColor=6B7382&logo=github&logoColor=white)](https://github.com/jaquelinedaniel-pt)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-JAQUELINE%20DANIEL-0A111D?style=for-the-badge&labelColor=6B7382)](https://www.linkedin.com/in/jaquelinedaniel-pt)
[![E-mail](https://img.shields.io/badge/E--MAIL-JAQUELINEDANIEL.PT%40GMAIL.COM-0A111D?style=for-the-badge&labelColor=6B7382&logo=gmail&logoColor=white)](mailto:jaquelinedaniel.pt@gmail.com)

</div>
