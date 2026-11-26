# Especificação de Requisitos Funcionais (RF) — Portal de Internacionalização

> Artefato referente à Issue **`[US] Levantar requisitos funcionais`** (Milestone M1/M2 — Elicitação e Especificação), atualizado após entrevista com **Marcelo Ponte (Supervisor de Apoio Docente — DRI Unifor)**.

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 29/10/2026 | 1.0 | Levantamento e especificação inicial dos Requisitos Funcionais | Ana Luíza Dos Santos Souza (Grupo 9) |
| 23/11/2026 | 1.1 | Atualização dos Requisitos Funcionais após entrevista com Marcelo Ponte (DRI): autenticação institucional obrigatória, idiomas PT-BR/EN, linhas gerais de aproveitamento, agendamento presencial para custos, autonomia de hospedagem e governança Diretoria DRI + Marketing | Ana Luíza Dos Santos Souza (Grupo 9) |

---

## 1. Visão Geral

Este documento especifica os **Requisitos Funcionais (RF)** do **Portal de Internacionalização da Unifor (`requisitos-20262-grupo9`)**, mantendo rastreabilidade direta com as necessidades validadas (`NEC-`), funcionalidades da Visão da Demanda (`F-`), atores (`AT-`), Regras de Negócio (`RN-`) e Casos de Uso (`CDU-`).

---

## 2. Catálogo de Requisitos Funcionais Validados

| ID | Requisito Funcional | Descrição Detalhada (Validada com a DRI) | Atores | Prioridade | Rastreabilidade (VD / RN / CDU) |
| --- | --- | --- | --- | --- | --- |
| **RF-01** | **Autenticar usuário e consultar catálogo de intercâmbio e dupla titulação** | O sistema deve exigir autenticação institucional (`Unifor Online` — restrita a alunos, professores, funcionários e gestores da Unifor) e permitir a consulta aos programas de intercâmbio acadêmico (+170 instituições) e acordos de dupla titulação (15 programas), exibindo país, instituição parceira, cursos elegíveis, idioma exigido e duração, sem jamais expor dados pessoais de alunos (LGPD). | `AT-01`, `AT-02`, `AT-05`, `AT-06` | **Essencial (Alta)** | `NEC-01` · `F-01` · `RN-06`, `RN-07`, `RN-09` · `CDU-01` |
| **RF-02** | **Buscar e filtrar programas e conteúdos por abas** | O sistema deve organizar a navegação em abas independentes (ocultando seções não selecionadas) e disponibilizar barra de busca e filtros combinados por modalidade (*Intercâmbio* ou *Dupla Titulação*), país de destino, centro/curso da Unifor e idioma exigido. | `AT-01`, `AT-02`, `AT-03`, `AT-05` | **Essencial (Alta)** | `NEC-01`, `NEC-06` · `F-07` · `CDU-01` |
| **RF-03** | **Consultar guias e checklists de vistos e documentação** | O sistema deve apresentar guias passo a passo e checklists interativos com a relação de documentos acadêmicos e consulares exigidos para passaporte, carta de aceite (*Acceptance Letter*), tradução/apostilamento, seguro-saúde internacional e visto estudantil. | `AT-01`, `AT-03` | **Essencial (Alta)** | `NEC-02` · `F-02` · `RN-04` · `CDU-01` |
| **RF-04** | **Consultar linhas gerais de aproveitamento de disciplinas** | O sistema deve exibir as linhas gerais institucionais para aproveitamento de disciplinas cursadas no exterior, explicando que a análise técnica da Coordenação de Curso obedece a critérios de **compatibilidade de carga horária e percentual de conteúdo programático**, que variam de acordo com cada universidade parceira. | `AT-01`, `AT-05` | **Essencial (Alta)** | `NEC-03` · `F-03` · `RN-05` · `CDU-01` |
| **RF-05** | **Apresentar regras de taxas, autonomia de hospedagem e direcionar custos para atendimento presencial** | O sistema deve informar as regras gerais de taxas na Unifor (inscrição e trancamento), esclarecer que **informações detalhadas de custos são tratadas pessoalmente na DRI mediante agendamento** e informar que **a DRI não indica locais específicos de hospedagem**, ficando a critério do aluno escolher residência universitária (onde houver) ou alugar casa/apartamento. | `AT-01`, `AT-03` | **Essencial (Alta)** | `NEC-04` · `F-04` · `RN-04` · `CDU-01` |
| **RF-06** | **Consultar serviços da DRI por perfil (Aluno, Docente e Staff)** | O sistema deve organizar os serviços da DRI em trilhas por perfil: **Estudante Unifor (*Outgoing*)**, **Estudante Estrangeiro Vinculado (*Incoming*)**, **Docente e Coordenador** (pilares *Identifica, Estimula e Acompanha* e fluxo de afastamento) e **Corpo Técnico-Administrativo (Staff — DRI + DRH)**. | `AT-01`, `AT-02`, `AT-03`, `AT-05` | **Essencial (Alta)** | `NEC-05`, `NEC-08` · `F-05` · `CDU-01` |
| **RF-07** | **Consultar setores e contatos oficiais da equipe DRI** | O sistema deve exibir os setores da DRI (*Coordenação Geral*, *Setor de Apoio ao Intercâmbio Discente* e *Setor de Projetos de Fomento e Convênios*) e seus canais oficiais de atendimento institucional. | `AT-01`, `AT-02`, `AT-03` | **Essencial (Alta)** | `NEC-05` · `F-06` · `CDU-01` |
| **RF-08** | **Agendar atendimento presencial na DRI (orientação de custos e mobilidade)** | O sistema deve permitir que estudantes e docentes autenticados solicitem **agendamento de atendimento presencial na DRI** (para tratativa personalizada de custos e orientações de intercâmbio) ou enviem dúvidas categorizadas, com termo de ciência LGPD e geração de protocolo. | `AT-01`, `AT-02`, `AT-03`, `AT-04` | **Essencial (Alta)** | `NEC-04`, `NEC-05` · `F-04`, `F-06` · `RN-04`, `RN-07`, `RN-08` |
| **RF-09** | **Alternar idioma (Português e Inglês) e controles de acessibilidade** | O sistema deve permitir ao usuário alternar o idioma de exibição do portal entre **Português (`PT-BR`) e Inglês (`EN`)** — conforme definição da DRI — e acionar controles de alto contraste e tamanho de fonte (`A-`, `A`, `A+`). | `AT-01`, `AT-02`, `AT-03` | **Essencial (Alta)** | `NEC-06` · `F-08` · `RN-03` · `CDU-01` |
| **RF-10** | **Submeter, aprovar (Diretoria DRI) e publicar conteúdos (Marketing Unifor)** | O sistema deve prover painel de governança editorial com fluxo em duas etapas: 1) elaboração pela equipe da DRI e aprovação pelo **crivo da Diretora da DRI**; 2) revisão, correção e publicação oficial pelo **Departamento de Marketing da Unifor**. | `AT-04`, `AT-06`, `AT-07` | **Essencial (Alta)** | `NEC-07` · `F-09` · `RN-01`, `RN-03`, `RN-07` · `CDU-02` |
| **RF-11** | **Exibir selo de governança, data de revisão e bloqueio LGPD** | O sistema deve registrar a data da última revisão e os responsáveis pela aprovação (Diretoria DRI + Marketing), além de impedir o cadastro ou exibição pública de dados pessoais/sensíveis de alunos (nomes, idades, nacionalidades). | `AT-04`, `AT-07` | **Importante (Média)** | `NEC-07` · `F-09` · `RN-01`, `RN-02`, `RN-07` · `CDU-02` |
| **RF-12** | **Gerenciar agendamentos presenciais e solicitações de orientação** | O sistema deve permitir que a equipe da DRI consulte, confirme e atualize o status dos pedidos de agendamento presencial (orientação de custos e mobilidade) solicitados pelos alunos e docentes autenticados. | `AT-04` | **Importante (Média)** | `NEC-04`, `NEC-05` · `F-10` · `RN-08` · `CDU-02` |

---

## 3. Matriz de Rastreabilidade (Necessidades × Requisitos Funcionais × User Stories)

| Necessidade (VD) | Funcionalidade (VD) | Requisitos Funcionais | User Stories Relacionadas ([Backlog](BacklogPriorizado.md)) |
| --- | --- | --- | --- |
| `NEC-01` (Acesso Autenticado a Intercâmbio e Dupla Titulação) | `F-01`, `F-07` | `RF-01`, `RF-02` | `US-01`, `US-02` |
| `NEC-02` (Vistos e Documentação) | `F-02` | `RF-03` | `US-03` |
| `NEC-03` (Linhas Gerais de Aproveitamento: Carga Horária e % Conteúdo) | `F-03` | `RF-04` | `US-04` |
| `NEC-04` (Custos por Agendamento Presencial e Autonomia de Hospedagem) | `F-04`, `F-06` | `RF-05`, `RF-08` | `US-08`, `US-10` |
| `NEC-05` (Setores, Contatos e Agendamento DRI) | `F-05`, `F-06`, `F-10` | `RF-06`, `RF-07`, `RF-08`, `RF-12` | `US-05`, `US-10`, `US-11` |
| `NEC-06` (Navegação em Abas, Acessibilidade e Bilíngue PT/EN) | `F-07`, `F-08` | `RF-02`, `RF-09` | `US-02`, `US-06`, `US-09` |
| `NEC-07` (Governança Diretora DRI + Marketing Unifor + LGPD) | `F-09`, `F-10` | `RF-10`, `RF-11`, `RF-12` | `US-07`, `US-11` |
| `NEC-08` (Serviços para Docentes e Staff) | `F-05` | `RF-06` | `US-05` |
