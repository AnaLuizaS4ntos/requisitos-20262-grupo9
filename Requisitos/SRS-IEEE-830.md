# Especificação de Requisitos de Software (SRS — Padrão IEEE 830)
## Portal de Internacionalização da Universidade de Fortaleza (DRI Unifor)

---

## Histórico de Versões do SRS

| Data | Versão | Descrição da Baseline | Autor |
| --- | --- | --- | --- |
| 29/10/2026 | 1.0 | Baseline Inicial (Sprint 1 / P1): Elicitação preliminar, Visão da Demanda, Requisitos Funcionais (`RF-01` a `RF-12`), Requisitos Não Funcionais (`RNF-01` a `RNF-28`), Regras de Negócio (`RN-01` a `RN-08`) e Modelagem UML inicial | Ana Luíza Dos Santos Souza (Grupo 9) |
| 23/11/2026 | 1.1 | Baseline Validada (Sprint 2 / P2): Consolidação do SRS no padrão IEEE 830 após entrevista com **Marcelo Ponte (Supervisor de Apoio Docente — DRI Unifor)**; inclusão da regra de acesso restrito via Unifor Online (`RN-09`), escopo bilíngue (`PT-BR` e `EN`), linhas gerais de aproveitamento (`RN-05`), orientação de custos via agendamento presencial na DRI, autonomia de hospedagem (`RN-04`), governança compartilhada Diretora da DRI + Departamento de Marketing (`RN-01` / `AT-07`) e proteção estrita LGPD (`RN-07`) | Ana Luíza Dos Santos Souza (Grupo 9) |

---

## Sumário

1. [Introdução](#1-introdução)
   - 1.1. Propósito
   - 1.2. Escopo do Produto
   - 1.3. Definições, Acrônimos e Abreviações
   - 1.4. Referências
   - 1.5. Visão Geral do Documento
2. [Descrição Geral](#2-descrição-geral)
   - 2.1. Perspectiva do Produto
   - 2.2. Funções Principais do Produto
   - 2.3. Características dos Usuários (Atores)
   - 2.4. Restrições Gerais e Regulatórias
   - 2.5. Premissas e Dependências
3. [Requisitos Específicos e Detalhados](#3-requisitos-específicos-e-detalhados)
   - 3.1. Interfaces Externas
   - 3.2. Requisitos Funcionais Detalhados (`RF-01` a `RF-12`)
   - 3.3. Especificação de Casos de Uso (`CDU-01` e `CDU-02`)
   - 3.4. Requisitos Não Funcionais (`RNF-01` a `RNF-28`)
   - 3.5. Regras de Negócio (`RN-01` a `RN-09`)

---

## 1. Introdução

### 1.1. Propósito

Este documento de Especificação de Requisitos de Software (*Software Requirements Specification* — **SRS**), estruturado em conformidade com a norma **IEEE Std 830**, define de forma completa, verificável e rastreável os requisitos funcionais, requisitos não funcionais, regras de negócio, casos de uso e restrições arquiteturais do **Portal de Internacionalização da Universidade de Fortaleza (Unifor)**, vinculado à **Diretoria de Relações Internacionais (DRI)**.

O público-alvo deste documento compreende:
- O professor avaliador da disciplina de Engenharia de Requisitos (**Prof. Marcelo Bezerra de Alcântara**);
- Os stakeholders institucionais da **Diretoria de Relações Internacionais (DRI Unifor)** e do **Departamento de Marketing da Unifor**;
- A equipe de desenvolvimento, arquitetura, testes e gestão de configuração responsável pela construção e evolução do sistema.

### 1.2. Escopo do Produto

O sistema especificado é o **Portal de Internacionalização da Unifor**, uma aplicação web institucional independente, organizada em abas funcionais de leitura progressiva e de **acesso restrito à comunidade interna da Universidade de Fortaleza** (alunos, professores, funcionários e gestores autenticados via **Unifor Online** — `RN-09`).

O portal tem como objetivos:
1. Centralizar a consulta ao catálogo de mais de **170 instituições de ensino superior parceiras** em cerca de 40 países e aos **15 programas de Dupla Titulação** (`RF-01`, `RF-02`);
2. Disponibilizar guias práticos com checklist interativo de vistos e documentos pré-embarque (`RF-03`), **linhas gerais de aproveitamento de disciplinas** baseadas em carga horária e percentual de conteúdo programático (`RF-04`, `RN-05`) e esclarecimentos oficiais sobre autonomia de escolha de hospedagem (`RF-05`, `RN-04`);
3. Direcionar o estudante para o **agendamento de atendimento presencial na DRI** para tratativa detalhada de custos de mobilidade (`RF-05`, `RF-08`, `RN-04`);
4. Apresentar os serviços do Setor de Apoio Docente (*Identifica, Estimula e Acompanha*) e o fluxo institucional de afastamento internacional (`RF-06`, `RF-07`);
5. Prover interface bilíngue em **Português (`PT-BR`) e Inglês (`EN`)** (`RF-09`, `RN-03`) com controles de acessibilidade **WCAG 2.1 Nível AA** (`RF-11`);
6. Garantir a governança editorial institucional em duas instâncias — **crivo técnico da Diretora da DRI (Profa. Gina Pompeu)** e **revisão, correção e publicação pelo Departamento de Marketing da Unifor** (`RF-10`, `RN-01`) — e o cumprimento rigoroso da **Lei Geral de Proteção de Dados (LGPD — Lei nº 13.709/2018)**, vedando qualquer divulgação pública de dados pessoais ou sensíveis de estudantes (`RN-07`).

### 1.3. Definições, Acrônimos e Abreviações

O catálogo completo de termos encontra-se no [Glossário de Termos](Elicitacao/Glossario.md). Os principais conceitos adotados neste SRS são:

| Termo / Sigla | Definição |
| --- | --- |
| **DRI** | Diretoria de Relações Internacionais da Universidade de Fortaleza, dirigida pela Profa. Gina Pompeu. |
| **Outgoing** | Estudante regularmente matriculado na Unifor que realiza intercâmbio acadêmico ou dupla titulação no exterior (`AT-01`). |
| **Incoming** | Estudante estrangeiro oriundo de instituição parceira recebido para mobilidade acadêmica na Unifor (`AT-03`). |
| **Dupla Titulação** | Modalidade de mobilidade baseada em convênio específico (15 programas ativos) que confere ao estudante dois diplomas (Unifor e IES estrangeira), exigindo cumprimento mínimo do 5º semestre na Unifor (`RN-06`). |
| **Learning Agreement** | Plano de Estudos formal contendo as disciplinas a serem cursadas no exterior, avaliado pela Coordenação de Curso segundo critérios de carga horária e percentual de conteúdo programático (`RN-05`). |
| **Unifor Online (SSO)** | Sistema oficial de autenticação institucional da Unifor (`AT-06`), obrigatório para acesso ao portal (`RN-09`). |
| **LGPD** | Lei Geral de Proteção de Dados Pessoais (Lei nº 13.709/2018), que proíbe a exposição pública de dados pessoais e sensíveis de alunos (`RN-07`). |

### 1.4. Referências

1. **IEEE Std 830-1998** — *IEEE Recommended Practice for Software Requirements Specifications*.
2. **Lei Federal nº 13.709/2018** — *Lei Geral de Proteção de Dados Pessoais (LGPD)*.
3. **W3C WCAG 2.1** — *Web Content Accessibility Guidelines (W3C Recommendation), Level AA*.
4. **Entrevista de Validação com a DRI Unifor (23/11/2026)** — [Roteiro e Registro de Entrevistas](Elicitacao/RoteiroEntrevistas.md), respondida por **Marcelo Ponte** (*Supervisor de Apoio Docente da DRI Unifor*).
5. **Artefatos Complementares do Repositório (`requisitos-20262-grupo9`):**
   - [Documento de Visão da Demanda v1.1](Elicitacao/VisaoDemanda.md)
   - [Identificação e Análise de Stakeholders v1.1](Elicitacao/Stakeholders.md)
   - [Backlog Priorizado (User Stories US-01 a US-11) v1.1](Elicitacao/BacklogPriorizado.md)
   - [Documentação Completa de Modelagem UML v1.1](../diagrams/README.md)
   - [Revisão de Consistência: Alinhamento entre UML e Requisitos](RevisaoConsistencia-UML-Requisitos.md)

### 1.5. Visão Geral do Documento

O restante deste documento está organizado conforme o padrão IEEE 830:
- A **Seção 2 (Descrição Geral)** contextualiza a arquitetura do produto, o perfil dos atores autenticados, as restrições legais/institucionais validadas na entrevista com a DRI e as premissas operacionais;
- A **Seção 3 (Requisitos Específicos e Detalhados)** especifica todas as interfaces externas, os 12 Requisitos Funcionais (`RF-01` a `RF-12`), os Casos de Uso detalhados (`CDU-01` e `CDU-02`), os 28 Requisitos Não Funcionais (`RNF-01` a `RNF-28`) e as 9 Regras de Negócio (`RN-01` a `RN-09`).

---

## 2. Descrição Geral

### 2.1. Perspectiva do Produto

O **Portal de Internacionalização da Unifor** opera como um portal web dedicado da Diretoria de Relações Internacionais, desacoplado do cabeçalho comercial de captação de novos alunos do site geral da universidade, porém integrado ao ecossistema institucional por meio de duas interfaces externas essenciais:
1. **Servidor de Autenticação Institucional (`Unifor Online` — `AT-06`):** Realiza o controle de acesso restrito (`RN-09`) para garantir que apenas membros ativos da comunidade acadêmica e administrativa da Unifor consultem as informações internas de mobilidade;
2. **Gateway de E-mail Institucional:** Envia confirmações e protocolos (`RN-08`) referentes aos agendamentos de atendimento presencial na DRI (`RF-08`).

Do ponto de vista de experiência do usuário, o produto substitui páginas longas de rolagem contínua por uma **arquitetura em abas de foco único (`RNF-18`)**, na qual apenas a aba e a sub-aba selecionadas pelo usuário permanecem visíveis na tela, mantendo as demais seções ocultas para reduzir a carga cognitiva.

### 2.2. Funções Principais do Produto

| Código | Macrofunção | Requisitos Relacionados |
| --- | --- | --- |
| **F-01** | Autenticação institucional restrita à comunidade interna da Unifor (`Unifor Online`) | `RN-09`, `RNF-12`, `RNF-14` |
| **F-02** | Catálogo e busca dinâmica de convênios bilaterais (+170 IES) e acordos de Dupla Titulação (15 programas) | `RF-01`, `RF-02`, `RN-06` |
| **F-03** | Guia prático e checklist interativo de vistos e documentação pré-embarque | `RF-03`, `RN-04` |
| **F-04** | Guia com as linhas gerais de aproveitamento de disciplinas (carga horária e percentual de conteúdo programático) | `RF-04`, `RN-05` |
| **F-05** | Esclarecimento institucional sobre autonomia de hospedagem e taxas gerais na Unifor | `RF-05`, `RN-04` |
| **F-06** | Agendamento de atendimento presencial na DRI para detalhamento de custos e solicitação de orientação com protocolo | `RF-05`, `RF-08`, `RN-04`, `RN-08` |
| **F-07** | Guia de apoio docente (*Identifica, Estimula, Acompanha*), fluxo de afastamento e contatos dos setores da DRI | `RF-06`, `RF-07`, `RF-12` |
| **F-08** | Alternância bilíngue (`PT-BR` e `EN`) e barra de acessibilidade visual (`WCAG 2.1 AA`) | `RF-09`, `RF-11`, `RN-03` |
| **F-09** | Painel de governança editorial em duas etapas (Crivo da Diretora da DRI + Revisão e Publicação pelo Departamento de Marketing) com conformidade LGPD | `RF-10`, `RN-01`, `RN-02`, `RN-07` |

### 2.3. Características dos Usuários (Atores)

| ID | Ator | Perfil e Responsabilidades no Sistema |
| --- | --- | --- |
| **AT-01** | **Estudante Unifor (*Outgoing*)** | Aluno de graduação ou pós-graduação autenticado via Unifor Online. Consulta convênios, dupla titulação, vistos, linhas gerais de aproveitamento e agenda atendimento presencial na DRI para orientação de custos. |
| **AT-02** | **Docente / Pesquisador / Funcionário** | Professor ou colaborador técnico-administrativo autenticado. Consulta editais de cooperação, redes *Erasmus* e *GU8*, fluxo de afastamento internacional e ações de internacionalização em casa (DRI + DRH). |
| **AT-03** | **Estudante Internacional (*Incoming*)** | Aluno estrangeiro vinculado a convênio na Unifor. Utiliza o portal prioritariamente em Inglês (`EN`) para consultar visto brasileiro (VITEM IV), *Buddy Program* e diretrizes de moradia. |
| **AT-04** | **Equipe e Diretoria da DRI** | Supervisores da DRI (**Marcelo Ponte** e **Cremilda Moreira**) e Diretora da DRI (**Profa. Gina Pompeu**). Elaboram conteúdos técnicos, aprovam o mérito sob o crivo da Diretora da DRI e atendem presencialmente os alunos agendados. |
| **AT-05** | **Coordenador de Curso** | Docente coordenador que analisa o *Learning Agreement* e realiza a equivalência curricular conforme carga horária e percentual de conteúdo programático de cada universidade parceira (`RN-05`). |
| **AT-06** | **Autenticação Unifor Online (`<<service>>`)** | Sistema externo de Single Sign-On (SSO) que valida a matrícula/credencial funcional e o papel do usuário (`RN-09`). |
| **AT-07** | **Revisor do Departamento de Marketing Unifor** | Profissional do setor de Marketing da Unifor responsável por revisar, corrigir e publicar oficialmente no portal qualquer conteúdo previamente aprovado pela Diretora da DRI (`RN-01`). |

### 2.4. Restrições Gerais e Regulatórias

1. **Restrição de Acesso Público (`RN-09` — Validada pela DRI):** O portal não pode ficar aberto ao público externo na internet; toda consulta exige sessão autenticada no `Unifor Online`.
2. **Restrição Legal de Privacidade (`RN-07` — LGPD):** Por força da Lei nº 13.709/2018 e diretriz expressa da DRI, dados pessoais e sensíveis de alunos (nomes, idades, nacionalidades, documentos ou contatos) **não podem, por motivo algum, ser divulgados publicamente no portal**.
3. **Restrição de Governança de Comunicação (`RN-01`):** Nenhum conteúdo entra em produção sem a dupla aprovação institucional (Crivo da Diretora da DRI + Revisão e Publicação do Departamento de Marketing da Unifor).
4. **Restrição sobre Custos e Hospedagem (`RN-04`):** O portal é proibido de exibir tabelas fixas de custo de vida por destino (tratadas exclusivamente de forma presencial na DRI mediante agendamento) e não pode indicar ou endossar locais privados de hospedagem.
5. **Restrição de Idiomas (`RN-03`):** O suporte multilíngue restringe-se aos dois idiomas oficiais definidos pela DRI: **Português (`PT-BR`) e Inglês (`EN`)**.

### 2.5. Premissas e Dependências

- Disponibilidade do serviço de autenticação institucional (`Unifor Online` — OAuth2/OIDC) para validação de vínculo ativo de alunos, docentes e colaboradores;
- Atuação conjunta entre a Diretoria da DRI (submissão e aprovação técnica) e o Departamento de Marketing da Unifor (revisão textual e publicação) dentro do ciclo semestral de revisão (`RN-02`).

---

## 3. Requisitos Específicos e Detalhados

### 3.1. Interfaces Externas

#### 3.1.1. Interfaces de Usuário (UI)
- **UI-01 — Tela de Autenticação Institucional (`Unifor Online` — `RN-09`):** Tela inicial de acesso restrito (layout `1440 × 900 px` dividido entre o painel institucional da Unifor à esquerda e o card branco *"Acesse sua conta Unifor"* à direita), exigindo Matrícula e Senha de 8 dígitos para ingresso no portal.
- **UI-02 — Portal de Internacionalização DRI por Abas ([index.html](../index.html)):** Interface principal composta por Barra Superior de Acessibilidade (`A-`, `A`, `A+`, `Alto Contraste`) e Sessão Autenticada, Banner Hero (`710px`) com busca rápida e **Pílula Oficial da DRI em linha única** contendo as 5 abas principais (*1. Início & Perfis*, *2. Convênios & Dupla Titulação*, *3. Guias Práticos*, *4. Apoio Docente*, *5. Equipe & Orientação*) e o seletor bilíngue (`PT` | `EN`). As abas e sub-abas não selecionadas permanecem ocultas (`RNF-18`).
- **UI-03 — Painel de Governança Editorial DRI & Marketing (`CDU-02`):** Visão administrativa restrita aos atores `AT-04` e `AT-07` para controle do fluxo de aprovação em duas etapas, revisão semestral (`> 180 dias`) e bloqueio LGPD.

#### 3.1.2. Interfaces de Software e Comunicação
- **IS-01 — Serviço de Autenticação Unifor Online (`AT-06`):** Integração via HTTPS (`TLS 1.2+`) para validação de sessão institucional e perfil de acesso (`RBAC`).
- **IS-02 — Serviço de Notificação por E-mail (`SMTP/TLS`):** Envio de confirmação de protocolo (`DRI-AAAA-NNNN`) para solicitações de agendamento presencial na DRI (`RF-08`).

---

### 3.2. Requisitos Funcionais Detalhados (`RF-01` a `RF-12`)

> Especificação detalhada complementar: [RequisitosFuncionais.md](Elicitacao/RequisitosFuncionais.md).

| ID | Título do Requisito | Descrição Especificada (Padrão IEEE 830) | Prioridade | Regras Vinculadas |
| --- | --- | --- | --- | --- |
| **RF-01** | **Exibir Catálogo de Programas de Intercâmbio e Dupla Titulação** | O sistema deve exibir aos usuários autenticados o catálogo de programas de mobilidade internacional da Unifor (+170 IES parceiras) e os 15 programas de Dupla Titulação, apresentando instituição, país, cursos elegíveis, idioma exigido (CEFR), duração e pré-requisitos acadêmicos, sem expor dados pessoais de alunos. | Alta (Must) | `RN-01`, `RN-02`, `RN-06`, `RN-07`, `RN-09` |
| **RF-02** | **Filtrar e Pesquisar Programas e Conteúdos** | O sistema deve oferecer busca global por palavra-chave e filtros combinados por modalidade (*Intercâmbio* ou *Dupla Titulação*), centro/curso, país de destino e idioma exigido. | Alta (Must) | `RN-06` |
| **RF-03** | **Disponibilizar Guias e Checklists de Vistos e Documentação** | O sistema deve apresentar guias práticos com checklist interativo de documentos necessários para solicitação de visto estudantil e preparação pré-embarque (*Outgoing*) e regularização migratória (*Incoming*). | Alta (Must) | `RN-02`, `RN-04` |
| **RF-04** | **Apresentar Linhas Gerais de Aproveitamento de Disciplinas** | O sistema deve disponibilizar um guia com as **linhas gerais** sobre aproveitamento de estudos no exterior, explicitando que a análise de equivalência obedece aos **critérios de carga horária e percentual de conteúdo programático**, que variam conforme cada universidade parceira. | Alta (Must) | `RN-05` |
| **RF-05** | **Apresentar Diretrizes sobre Custos (via Agendamento Presencial) e Hospedagem** | O sistema deve informar as taxas acadêmicas gerais na Unifor (inscrição e trancamento), esclarecer que **o detalhamento de custos é tratado pessoalmente na DRI mediante agendamento**, e informar que **a DRI não indica locais de hospedagem**, cabendo ao aluno escolher residência universitária (onde houver) ou aluguel particular. | Alta (Must) | `RN-02`, `RN-04` |
| **RF-06** | **Apresentar Serviços da DRI, Equipe e Apoio Docente** | O sistema deve exibir a estrutura organizacional da DRI (Coordenação Geral, Intercâmbio Discente e Fomento/Convênios), contatos institucionais, o fluxo de afastamento docente e os 3 pilares de apoio docente (*Identifica, Estimula e Acompanha*). | Média (Should) | `RN-01` |
| **RF-07** | **Segmentar Navegação por Perfil Institucional em Abas Ocultas** | O sistema deve permitir alternar entre os perfis (*1. Estudante Unifor Outgoing*, *2. Estudante Estrangeiro Incoming*, *3. Docente e Coordenador*, *4. Corpo Técnico-Administrativo*), exibindo apenas o painel ativo e mantendo os demais ocultos. | Alta (Must) | `RN-09` |
| **RF-08** | **Registrar Agendamento de Atendimento Presencial e Solicitação de Orientação** | O sistema deve disponibilizar formulário para **agendamento de atendimento presencial na DRI** (obrigatório para orientação de custos) e envio de dúvidas classificadas por perfil e tema, mediante aceite LGPD e geração de protocolo único. | Média (Should) | `RN-04`, `RN-07`, `RN-08` |
| **RF-09** | **Alternar Idioma da Interface (Português e Inglês)** | O sistema deve permitir alternar o idioma da interface e dos conteúdos entre **Português (`PT-BR`) e Inglês (`EN`)** por meio de seletor único na pílula de navegação da DRI. | Alta (Must) | `RN-03` |
| **RF-10** | **Gerenciar Conteúdos com Dupla Validação (Diretora DRI + Marketing Unifor)** | O sistema deve prover painel administrativo restrito onde conteúdos elaborados pela DRI passem pelo **crivo da Diretora da DRI** e pela **revisão, correção e publicação do Departamento de Marketing da Unifor**, com bloqueio contra divulgação de dados pessoais de alunos (LGPD). | Alta (Must) | `RN-01`, `RN-02`, `RN-03`, `RN-07` |
| **RF-11** | **Disponibilizar Controles de Acessibilidade Visual** | O sistema deve oferecer controles persistentes de ajuste de fonte (`A-`, `A`, `A+`), modo de **Alto Contraste** e navegação por teclado em conformidade com a **WCAG 2.1 Nível AA**. | Média (Should) | — |
| **RF-12** | **Apresentar Perguntas Frequentes (FAQ) e Orientações Rápidas** | O sistema deve apresentar respostas rápidas sobre elegibilidade, exames de proficiência, *Buddy Program*, *Top Espanha* e *EducationUSA*. | Baixa (Could) | `RN-01`, `RN-02` |

---

### 3.3. Especificação de Casos de Uso (`CDU-01` e `CDU-02`)

O modelo completo de Casos de Uso é representado pelo diagrama geral abaixo ([diagrama-casos-de-uso.svg](../diagrams/diagrama-casos-de-uso.svg)):

![Diagrama Geral de Casos de Uso — Portal de Internacionalização](../diagrams/diagrama-casos-de-uso.svg)

#### 3.3.1. Caso de Uso `CDU-01` — Consultar Programas de Mobilidade, Dupla Titulação e Guias Práticos de Internacionalização
- **Especificação completa:** [CDU-01-Consultar-Guias-Mobilidade-Dupla-Titulacao.md](Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-01-Consultar-Guias-Mobilidade-Dupla-Titulacao.md)
- **Atores Primários:** `AT-01` (Estudante Unifor *Outgoing*), `AT-02` (Docente / Funcionário), `AT-03` (Estudante Internacional *Incoming*), `AT-05` (Coordenador de Curso).
- **Ator Secundário:** `AT-06` (`<<service>>` Autenticação Unifor Online).
- **Precondições:** Usuário autenticado no `Unifor Online` (`RN-09`); programas e guias homologados pela Diretora da DRI e pelo Departamento de Marketing (`RN-01`).
- **Resumo do Fluxo Principal:**
  1. (**P1**) O usuário realiza login na tela `Unifor Online` e acessa a Aba 1 (*Início & Perfis*), com as demais abas ocultas;
  2. (**P2**) O usuário seleciona na pílula da DRI a aba desejada ou utiliza a busca rápida (`RF-02`);
  3. (**P3**) Na Aba 2 (*Convênios & Dupla Titulação*), filtra acordos por modalidade, curso, país e idioma exigido (`RF-01`, `RN-06`);
  4. (**P4**) Na Aba 3 (*Guias Práticos*), alterna entre 4 sub-abas: (P4.1) Checklist de Vistos (`RF-03`), (P4.2) Linhas Gerais de Aproveitamento baseadas em carga horária e percentual de conteúdo (`RF-04`, `RN-05`), (P4.3) Taxas Gerais e redirecionamento para Agendamento Presencial na DRI sobre custos (`RF-05`, `RN-04`) e (P4.4) Esclarecimento de autonomia sobre Hospedagem (`RF-05`, `RN-04`).
- **Ponto de Extensão (`PE1`):** A partir do Guia de Custos (P4.3), estende para o agendamento presencial na Aba 5 (`RF-08`, `RN-08`).

![Diagrama de Caso de Uso CDU-01](../diagrams/cdu-01-diagrama.svg)

#### 3.3.2. Caso de Uso `CDU-02` — Gerenciar, Aprovar e Publicar Conteúdos do Portal (Governança DRI e Marketing Unifor)
- **Especificação completa:** [CDU-02-Gerenciar-Conteudos-Portal-DRI.md](Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-02-Gerenciar-Conteudos-Portal-DRI.md)
- **Atores Primários:** `AT-04` (Equipe e Diretora da DRI — Profa. Gina Pompeu) e `AT-07` (Revisor do Departamento de Marketing da Unifor).
- **Ator Secundário:** `AT-06` (`<<service>>` Autenticação Unifor Online).
- **Precondições:** Atores `AT-04` e `AT-07` autenticados com perfil administrativo/editorial (`RNF-12`).
- **Resumo do Fluxo Principal:**
  1. (**P1**) Acesso ao Painel de Governança Editorial com listagem de status e alertas de revisão semestral (`> 180 dias` — `RN-02`);
  2. (**P2**) Elaboração/atualização técnica do conteúdo em `PT-BR` e `EN` (`RN-03`) pela equipe da DRI, validando ausência de dados pessoais/sensíveis de alunos (`RN-07`);
  3. (**P3**) Avaliação e aprovação de mérito técnico sob o **crivo da Diretora da DRI** (`RN-01`);
  4. (**P4**) Revisão textual, correção e publicação oficial pelo **Departamento de Marketing da Unifor** (`RN-01`);
  5. (**P5**) Registro de log de auditoria com carimbo de tempo e identificação das duas instâncias aprovadoras (`RNF-13`).

![Diagrama de Caso de Uso CDU-02](../diagrams/cdu-02-diagrama.svg)

---

### 3.4. Requisitos Não Funcionais (`RNF-01` a `RNF-28`)

> Especificação detalhada complementar: [RequisitosNaoFuncionais.md](Requisitos%20N%C3%A3o%20Funcionais/RequisitosNaoFuncionais.md).

| Categoria | IDs | Síntese dos Critérios Mensuráveis de Aceitação |
| --- | --- | --- |
| **Desempenho e Eficiência** | `RNF-01` a `RNF-04` | Carregamento inicial `FCP <= 2,0s` (`LCP <= 2,5s`); filtragem de convênios `<= 500ms`; troca de idioma `PT-BR / EN <= 300ms`; suporte a `500` usuários autenticados simultâneos. |
| **Confiabilidade e Disponibilidade** | `RNF-05` a `RNF-08` | Disponibilidade `>= 99,5%`; backup diário automatizado com `RPO <= 24h` e `RTO <= 2h`; fallback automático para `PT-BR` se tradução `EN` estiver pendente (`RN-03`). |
| **Compatibilidade e Portabilidade** | `RNF-09` a `RNF-11` | Compatível com Chrome, Edge, Firefox e Safari (desktop e mobile); layout responsivo de `320px` a `1920px` e palco de login proporcional a `1440 × 900 px`. |
| **Segurança e Privacidade (LGPD)** | `RNF-12` a `RNF-17` | **Acesso restrito via login institucional Unifor Online (`RN-09`)**; RBAC para Equipe DRI, Diretora DRI e Marketing Unifor; log de auditoria imutável (`RN-01`); tráfego `HTTPS / TLS 1.2+`; **proibição absoluta de exposição pública de dados pessoais/sensíveis de alunos (`RN-07` — LGPD)**. |
| **Usabilidade e Acessibilidade** | `RNF-18` a `RNF-22` | **Arquitetura em abas que oculta conteúdos não selecionados**; localização de qualquer guia em até `3 cliques`; interface bilíngue `PT-BR` e `EN`; conformidade **WCAG 2.1 Nível AA** (contraste `>= 4.5:1`, redimensionamento de fonte até `200%`). |
| **Manutenibilidade e Padrões** | `RNF-23` a `RNF-28` | Gestão de conteúdo via CMS sem necessidade de deploy de código; alertas automáticos de revisão semestral (`> 180 dias` — `RN-02`); arquitetura modular em camadas e identidade visual oficial da Unifor homologada pelo Marketing. |

---

### 3.5. Regras de Negócio (`RN-01` a `RN-09`)

> Especificação detalhada complementar: [RegrasDeNegocio.md](Especifica%C3%A7%C3%A3o%20de%20Regra%20de%20Negocio/RegrasDeNegocio.md).

| ID | Nome da Regra de Negócio | Definição Validada com a DRI Unifor |
| --- | --- | --- |
| **RN-01** | **Governança Editorial: Crivo da Diretora da DRI e Revisão do Marketing** | Todo conteúdo publicado deve passar obrigatoriamente pelo **crivo da Diretora da DRI (Profa. Gina Pompeu)** e pela **revisão, correção e publicação do Departamento de Marketing da Unifor**. |
| **RN-02** | **Validade Semestral e Alerta de Revisão de Conteúdos** | Todo programa ou guia deve exibir sua data de última revisão e gerar alerta administrativo ao atingir **180 dias** sem atualização. |
| **RN-03** | **Disponibilidade Bilíngue Oficial (Português e Inglês)** | O portal deve operar oficialmente em **Português (`PT-BR`) e Inglês (`EN`)**, aplicando fallback com aviso caso a tradução em Inglês de um novo item ainda esteja em revisão. |
| **RN-04** | **Atendimento Presencial para Custos e Autonomia de Hospedagem** | O detalhamento de custos é tratado **pessoalmente na DRI mediante agendamento** (sem tabelas fixas de custo de vida no portal); e **a DRI não indica locais de hospedagem**, cabendo exclusivamente ao aluno escolher residência universitária (onde houver) ou aluguel particular. |
| **RN-05** | **Linhas Gerais de Aproveitamento de Disciplinas** | O portal apresenta apenas **linhas gerais** de aproveitamento, explicitando que a análise obedece a **critérios de carga horária e percentual de conteúdo programático**, que variam conforme cada universidade parceira. |
| **RN-06** | **Elegibilidade para Dupla Titulação** | Os 15 programas de Dupla Titulação devem explicitar os cursos elegíveis, a matriz curricular e o pré-requisito mínimo de conclusão do **5º semestre na Unifor** (ou ciclo básico para Engenharias). |
| **RN-07** | **Proteção Estrita de Dados Pessoais e Sensíveis (LGPD)** | **Dados pessoais e sensíveis de alunos (nomes, idades, nacionalidades etc.) NÃO podem, por motivo algum, ser divulgados publicamente por força de lei (Lei nº 13.709/2018 — LGPD)**, além de exigir consentimento nos formulários internos de agendamento. |
| **RN-08** | **Roteamento de Agendamentos e Solicitações à DRI** | Todo agendamento presencial (para orientação de custos ou mobilidade) deve ser classificado por **Perfil** e **Tema**, gerando protocolo único (`DRI-AAAA-NNNN`). |
| **RN-09** | **Acesso Restrito à Comunidade Interna da Unifor** | O portal **não é aberto ao público externo**, sendo restrito a **alunos, professores, funcionários e gestores da Unifor** mediante autenticação institucional (`Unifor Online`). |
