# 🌍 Portal de Internacionalização — Unifor (`requisitos-20262-grupo9`)

Repositório de Engenharia de Requisitos do **Grupo 9** (Semestre 2026.2), referente ao **Projeto 4 do Eixo I — Internacionalização**.

Por: **Ana Luíza Dos Santos Souza**

---

Professor: **Marcelo Bezerra de Alcântara**

---

## Sobre o Projeto

- **Tema:** 4. Portal de Internacionalização
- **Problema investigado:** Como melhorar a experiência de estudantes e docentes na busca por informações e serviços de internacionalização?
- **Validação com Stakeholder Oficial da DRI Unifor:** Requisitos elicitados e validados em entrevista com **Marcelo Ponte** (*Supervisor de Apoio Docente da Diretoria de Relações Internacionais — DRI Unifor*, sob diretoria da **Profa. Gina Pompeu**).
- **Escopo validado (Baseline v1.1):** Portal institucional de **acesso restrito à comunidade interna da Unifor** (alunos, professores, funcionários e gestores via autenticação Unifor Online — `RN-09`), bilíngue (**Português `PT-BR` e Inglês `EN`** — `RN-03`), contendo catálogo de intercâmbio (+170 IES) e dupla titulação (15 programas), checklists de vistos, **linhas gerais de aproveitamento de disciplinas** (critérios de carga horária e percentual de conteúdo programático — `RN-05`), diretrizes de autonomia de hospedagem e **agendamento de atendimento presencial na DRI para detalhamento de custos** (`RN-04`), com fluxo de governança em duas etapas (**crivo da Diretora da DRI + revisão e publicação pelo Departamento de Marketing da Unifor** — `RN-01`) e proteção estrita de dados pessoais e sensíveis de alunos sob a **LGPD (`RN-07`)**.

---

## Índice de Entregáveis Obrigatórios (P1 & P2 — Milestones M1 e M2)

### 1. Documento SRS (Padrão IEEE 830) e Revisão de Consistência (P2)

- **[Documento SRS (Padrão IEEE 830) — Versionado v1.1](Requisitos/SRS-IEEE-830.md)** (*1. Introdução, 2. Descrição Geral, 3. Requisitos Detalhados e Casos de Uso*)
- **[Revisão de Consistência — Alinhamento entre UML e Requisitos](Requisitos/RevisaoConsistencia-UML-Requisitos.md)** (*Matriz de Rastreabilidade Requisitos ↔ Regras de Negócio ↔ Casos de Uso ↔ Diagramas UML*)
- **[Gestão de Configuração, Evolução por Sprint (Sprint 1 → Sprint 2) e Issues Fechadas](GestaoConfiguracao/README.md)**

### 2. Elicitação, Validação e Definição de Requisitos (`Requisitos/Elicitacao/`)

- [Documento de Visão da Demanda (VD) v1.1](Requisitos/Elicitacao/VisaoDemanda.md)
- [Glossário de Termos v1.1](Requisitos/Elicitacao/Glossario.md)
- [Identificação e Matriz de Stakeholders v1.1](Requisitos/Elicitacao/Stakeholders.md)
- [Roteiro e Registro de Entrevistas (Marcelo Ponte — DRI Unifor) v1.1](Requisitos/Elicitacao/RoteiroEntrevistas.md)
- [Especificação de Requisitos Funcionais (RF-01 a RF-12) v1.1](Requisitos/Elicitacao/RequisitosFuncionais.md)
- [Backlog Priorizado (User Stories US-01 a US-11) v1.1](Requisitos/Elicitacao/BacklogPriorizado.md)

### 3. Especificações de RNFs, Regras de Negócio e Casos de Uso

- [Especificação de Requisitos Não Funcionais (RNF-01 a RNF-28) v1.1](Requisitos/Requisitos%20N%C3%A3o%20Funcionais/RequisitosNaoFuncionais.md)
- [Especificação de Regras de Negócio (RN-01 a RN-09) v1.1](Requisitos/Especifica%C3%A7%C3%A3o%20de%20Regra%20de%20Negocio/RegrasDeNegocio.md)
- [CDU-01 — Consultar Programas de Mobilidade, Dupla Titulação e Guias de Internacionalização v1.1](Requisitos/Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-01-Consultar-Guias-Mobilidade-Dupla-Titulacao.md)
- [CDU-02 — Gerenciar, Aprovar e Publicar Conteúdos do Portal (Governança DRI e Marketing Unifor) v1.1](Requisitos/Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-02-Gerenciar-Conteudos-Portal-DRI.md)

### 4. Modelagem UML Atualizada (`diagrams/`)

- [Documentação Completa dos Diagramas UML v1.1](diagrams/README.md)
  - [Diagrama Geral de Casos de Uso (SVG Clássico P&B)](diagrams/diagrama-casos-de-uso.svg) | [Fonte PlantUML](diagrams/diagrama-casos-de-uso.puml)
  - [Diagrama de Caso de Uso — CDU-01 (SVG Clássico P&B)](diagrams/cdu-01-diagrama.svg)
  - [Diagrama de Caso de Uso — CDU-02 (SVG Clássico P&B)](diagrams/cdu-02-diagrama.svg)
  - [Fonte Mermaid — Diagrama de Classes de Domínio](diagrams/diagrama-classes.mmd)
  - [Fonte Mermaid — Diagrama de Sequência](diagrams/diagrama-sequencia.mmd)
  - [Fonte Mermaid — Diagrama de Componentes](diagrams/diagrama-componentes.mmd)
  - [Fonte Mermaid — Diagrama de Implantação](diagrams/diagrama-implantacao.mmd)

### 5. Protótipo Navegável

- **Acesso Online (Protótipo Navegável Publicado):** https://portal-internacionalizacao.netlify.app/
- **Código-fonte local:** [Portal de Internacionalização Unifor com Login Unifor Online (`index.html`)](index.html)
- **Credenciais de Demonstração (Tela de Login Unifor Online):**
  - **Perfil Comunidade Acadêmica / Aluno (CDU-01):** Matrícula `2410492` | Senha `12345678`
  - **Perfil Administrador / Governança DRI (CDU-02):** Login `admin.dri` | Senha `12345678`

---

## Estrutura de Pastas do Repositório

```text
├── diagrams/                              # Diagramas UML (Casos de Uso P&B, Classes, Sequência, Componentes, Implantação)
├── GestaoConfiguracao/                    # Evolução por Sprint (Sprint 1 -> Sprint 2), Baselines e Issues fechadas
├── images/                                # Recursos visuais do protótipo
├── Requisitos/                            # Artefatos de Engenharia de Requisitos
│   ├── SRS-IEEE-830.md                    # Documento SRS consolidado e versionado no padrão IEEE 830
│   ├── RevisaoConsistencia-UML-Requisitos.md # Matriz de alinhamento e consistência entre UML e Requisitos
│   ├── Artefatos/
│   │   └── Templates/                     # Templates base (Visão da Demanda, Glossário, CDU, RNF, RN)
│   ├── Elicitacao/                        # Documento de Visão, Glossário, Stakeholders, Entrevistas e Backlog
│   ├── Especificação de Casos de Uso/     # Especificações de Casos de Uso (CDU-01 e CDU-02)
│   ├── Especificação de Regra de Negocio/ # Regras de Negócio (RN-01 a RN-09)
│   └── Requisitos Não Funcionais/         # Requisitos Não Funcionais (RNF-01 a RNF-28)
├── index.html                             # Protótipo navegável do Portal de Internacionalização (DRI Unifor)
└── README.md
```
