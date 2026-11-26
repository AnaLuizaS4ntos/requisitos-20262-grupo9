# Gestão de Configuração, Evolução por Sprint e Rastreabilidade de Issues

Esta pasta reúne os artefatos de **Gestão de Configuração de Software (GCS)** do projeto **Portal de Internacionalização — Unifor (`requisitos-20262-grupo9`)**, documentando a evolução das baselines entre as **Sprints 1 (P1)** e **Sprint 2 (P2)**, o controle de mudanças decorrente da entrevista de validação com a **Diretoria de Relações Internacionais (DRI Unifor)** e o quadro de **Issues fechadas por Sprint**.

---

## 1. Política de Versionamento e Baselines

Todos os artefatos de Engenharia de Requisitos do repositório seguem versionamento controlado em tabela de histórico no topo de cada documento:

| Baseline | Sprint / Etapa | Versão dos Artefatos | Data de Fechamento | Escopo da Baseline |
| --- | --- | --- | --- | --- |
| **BL-01 (M1 / P1)** | **Sprint 1 — Elicitação e Modelagem Inicial** | `v1.0` | 29/10/2026 | Documento de Visão da Demanda, Glossário, Stakeholders e Personas, Roteiro de Entrevista estruturado, Requisitos Funcionais (`RF-01` a `RF-12`), Requisitos Não Funcionais (`RNF-01` a `RNF-28`), Regras de Negócio (`RN-01` a `RN-08`), Backlog Priorizado (`US-01` a `US-11`), Casos de Uso (`CDU-01` e `CDU-02`) e 5 Diagramas UML preliminares. |
| **BL-02 (M2 / P2)** | **Sprint 2 — Validação com Stakeholder, SRS IEEE 830, Consistência UML e Prototipação** | `v1.1` | 23/11/2026 | Registro e incorporação da entrevista oficial com **Marcelo Ponte (Supervisor de Apoio Docente — DRI Unifor)**, criação do **Documento SRS no padrão IEEE 830**, criação da **Revisão de Consistência (Alinhamento entre UML e Requisitos)**, inclusão da regra `RN-09` (acesso restrito via Unifor Online) e do ator `AT-07` (Marketing Unifor), atualização dos Diagramas UML e construção do Protótipo Navegável ([index.html](../index.html)). |

---

## 2. Evolução do Projeto por Sprint

```mermaid
flowchart LR
    subgraph Sprint1["Sprint 1 (P1 / Milestone M1) — Baseline v1.0"]
        S1_A["1. Elicitação Inicial (Visão, Glossário, Stakeholders)"]
        S1_B["2. Especificação Preliminar (RF-01..12, RNF-01..28, RN-01..08)"]
        S1_C["3. Modelagem UML v1.0 (Casos de Uso, Classes, Sequência)"]
        S1_A --> S1_B --> S1_C
    end

    subgraph Validacao["Validação Real com a DRI Unifor"]
        ENT["Entrevista Oficial (23/11/2026) - Marcelo Ponte (Supervisor DRI)"]
    end

    subgraph Sprint2["Sprint 2 (P2 / Milestone M2) — Baseline v1.1"]
        S2_A["1. Refinamento Pós-Entrevista (RN-09 Login Restrito, PT/EN, LGPD, Marketing)"]
        S2_B["2. Documento SRS (IEEE 830) e Revisão de Consistência UML"]
        S2_C["3. Diagramas UML Clássicos v1.1 e Protótipo Navegável (index.html)"]
        S2_A --> S2_B --> S2_C
    end

    Sprint1 --> Validacao --> Sprint2
```

### 2.1. O que foi construído na Sprint 1 (P1 — Baseline `v1.0`)
- Levantamento do problema de fragmentação das informações de internacionalização da Unifor;
- Mapeamento preliminar dos stakeholders, glossário do domínio e elaboração do roteiro de entrevista com 5 questões abertas de validação (`PQ-01` a `PQ-05`);
- Especificação inicial dos requisitos funcionais, não funcionais, regras de negócio, backlog MoSCoW e modelagem UML inicial.

### 2.2. O que evoluiu na Sprint 2 (P2 — Baseline `v1.1` Pós-Entrevista DRI)
A partir das respostas oficiais de **Marcelo Ponte** (*Supervisor de Apoio Docente da DRI Unifor*), 6 decisões reais de negócio transformaram a arquitetura e os artefatos do projeto na **Sprint 2**:

| # | Questão Investigada | Hipótese Inicial na Sprint 1 (`v1.0`) | Decisão Validada na Sprint 2 com Marcelo Ponte (`v1.1`) | Artefatos Impactados (`v1.1`) |
| --- | --- | --- | --- | --- |
| **1** | **Acesso ao Portal (`PQ-05`)** | Portal aberto ao público externo na internet | **Acesso restrito a alunos, professores, funcionários e gestores da Unifor** via login `Unifor Online` (`RN-09`) | `SRS-IEEE-830.md`, `VisaoDemanda.md`, `RegrasDeNegocio.md` (`RN-09`), `CDU-01`, Diagramas UML e Tela de Login Unifor Online em `index.html` |
| **2** | **Idiomas (`PQ-01`)** | Trilíngue (`PT-BR`, `EN`, `ES`) | **Bilíngue: Português (`PT-BR`) e Inglês (`EN`)** — remoção do Espanhol (`RN-03`) | `SRS-IEEE-830.md`, `RF-09`, `RNF-20`, `RN-03`, `diagrama-classes.mmd` (`1..2`), `index.html` |
| **3** | **Governança Editorial (`PQ-02`)** | Publicação direta pela equipe da DRI | **Dupla validação obrigatória:** Crivo da **Diretora da DRI (Profa. Gina Pompeu)** + Revisão, correção e publicação pelo **Departamento de Marketing da Unifor** (`RN-01`) | `SRS-IEEE-830.md`, `Stakeholders.md` (`STK-02`), `RF-10`, `RN-01`, `CDU-02`, `AT-07` nos Diagramas UML e Painel Gestor em `index.html` |
| **4** | **Custos e Hospedagem (`PQ-03`)** | Tabelas estimadas de custo em Euros e dicas de bairros no portal | **Custos tratados pessoalmente na DRI mediante agendamento**; e **a DRI não indica locais de hospedagem** (escolha autônoma do aluno entre residência universitária ou aluguel) (`RN-04`) | `SRS-IEEE-830.md`, `RF-05`, `RF-08`, `RN-04`, `CDU-01`, `diagrama-classes.mmd` (`OrientacaoCustosHospedagem`) e Guias 3 e 4 em `index.html` |
| **5** | **Aproveitamento de Estudos (`PQ-04`)** | Possível matriz prévia de equivalência por curso | **Apenas linhas gerais**, explicando que a análise obedece a **critérios de carga horária e percentual de conteúdo**, que variam conforme cada universidade parceira (`RN-05`) | `SRS-IEEE-830.md`, `RF-04`, `RN-05`, `CDU-01` e Guia 2 em `index.html` |
| **6** | **Proteção de Dados — LGPD** | Consentimento básico em formulário | **Proibição legal estrita (LGPD):** Dados pessoais e sensíveis de alunos (nomes, idades, nacionalidades etc.) **jamais podem ser divulgados publicamente** (`RN-07`) | `SRS-IEEE-830.md`, `Stakeholders.md`, `RN-07`, `RNF-16`, `RNF-17`, `CDU-02`, `LogGovernanca` e `index.html` |

---

## 3. Rastreabilidade de Issues Fechadas por Sprint

### 3.1. Sprint 1 — Milestone M1 (Elicitação, Definição e Modelagem Inicial)

| Issue / Tarefa | Tipo | Artefato Entregue no Repositório | Status |
| --- | --- | --- | --- |
| `[US] Elaborar Documento de Visão da Demanda` | Documentação / Elicitação | [Requisitos/Elicitacao/VisaoDemanda.md](../Requisitos/Elicitacao/VisaoDemanda.md) | Concluída (Fechada) |
| `[US] Criar Glossário de Termos do Domínio` | Documentação / Elicitação | [Requisitos/Elicitacao/Glossario.md](../Requisitos/Elicitacao/Glossario.md) | Concluída (Fechada) |
| `[US] Identificar Stakeholders e Personas` | Documentação / Elicitação | [Requisitos/Elicitacao/Stakeholders.md](../Requisitos/Elicitacao/Stakeholders.md) | Concluída (Fechada) |
| `[US] Elaborar Roteiro de Entrevistas` | Elicitação | [Requisitos/Elicitacao/RoteiroEntrevistas.md](../Requisitos/Elicitacao/RoteiroEntrevistas.md) | Concluída (Fechada) |
| `[US] Especificar Requisitos Funcionais e Backlog Priorizado` | Especificação | [Requisitos/Elicitacao/RequisitosFuncionais.md](../Requisitos/Elicitacao/RequisitosFuncionais.md) e [BacklogPriorizado.md](../Requisitos/Elicitacao/BacklogPriorizado.md) | Concluída (Fechada) |
| `[US] Especificar Requisitos Não Funcionais e Regras de Negócio` | Especificação | [RequisitosNaoFuncionais.md](../Requisitos/Requisitos%20N%C3%A3o%20Funcionais/RequisitosNaoFuncionais.md) e [RegrasDeNegocio.md](../Requisitos/Especifica%C3%A7%C3%A3o%20de%20Regra%20de%20Negocio/RegrasDeNegocio.md) | Concluída (Fechada) |
| `[US] Criar Diagrama de Casos de Uso` | Modelagem UML | [diagrams/diagrama-casos-de-uso.svg](../diagrams/diagrama-casos-de-uso.svg) | Concluída (Fechada) |
| `[US] Criar Diagrama de Classes` | Modelagem UML | [diagrams/diagrama-classes.mmd](../diagrams/diagrama-classes.mmd) | Concluída (Fechada) |
| `[US] Criar Diagrama de Sequência` | Modelagem UML | [diagrams/diagrama-sequencia.mmd](../diagrams/diagrama-sequencia.mmd) | Concluída (Fechada) |

### 3.2. Sprint 2 — Milestone M2 (Validação com Stakeholder, SRS IEEE 830, Consistência e Protótipo)

| Issue / Tarefa | Tipo | Artefato Entregue no Repositório | Status |
| --- | --- | --- | --- |
| `[US] Realizar e documentar entrevista de validação com a DRI Unifor (Marcelo Ponte)` | Validação | [Requisitos/Elicitacao/RoteiroEntrevistas.md](../Requisitos/Elicitacao/RoteiroEntrevistas.md) (`v1.1`) | Concluída (Fechada) |
| `[US] Atualizar Requisitos, Regras de Negócio (RN-01 a RN-09) e Casos de Uso pós-entrevista` | Especificação | [CDU-01](../Requisitos/Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-01-Consultar-Guias-Mobilidade-Dupla-Titulacao.md), [CDU-02](../Requisitos/Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-02-Gerenciar-Conteudos-Portal-DRI.md) e [RegrasDeNegocio.md](../Requisitos/Especifica%C3%A7%C3%A3o%20de%20Regra%20de%20Negocio/RegrasDeNegocio.md) (`v1.1`) | Concluída (Fechada) |
| `[US] Elaborar Documento SRS versionado no padrão IEEE 830` | Entregável Obrigatório P2 | [Requisitos/SRS-IEEE-830.md](../Requisitos/SRS-IEEE-830.md) (`v1.1`) | Concluída (Fechada) |
| `[US] Realizar Revisão de Consistência e Alinhamento entre UML e Requisitos` | Entregável Obrigatório P2 | [Requisitos/RevisaoConsistencia-UML-Requisitos.md](../Requisitos/RevisaoConsistencia-UML-Requisitos.md) | Concluída (Fechada) |
| `[US] Atualizar Diagramas UML (Casos de Uso P&B, Classes, Sequência, Componentes e Implantação)` | Modelagem UML | [diagrams/README.md](../diagrams/README.md), [cdu-01-diagrama.svg](../diagrams/cdu-01-diagrama.svg) e [cdu-02-diagrama.svg](../diagrams/cdu-02-diagrama.svg) | Concluída (Fechada) |
| `[US] Desenvolver Protótipo Navegável com Login Unifor Online e Navegação por Abas` | Prototipação | [index.html](../index.html) | Concluída (Fechada) |

---

## 4. Convenção de Commits Adotada

O repositório utiliza o padrão *Conventional Commits* para rastreabilidade das alterações:
- `docs(srs): ...` — criação ou atualização do Documento SRS (IEEE 830) e especificações de casos de uso;
- `docs(elicitacao): ...` — atualização de entrevistas, visão da demanda, glossário e stakeholders;
- `docs(uml): ...` — evolução dos diagramas de casos de uso, classes, sequência, componentes e implantação;
- `feat(prototipo): ...` — evolução do protótipo navegável (`index.html`).
