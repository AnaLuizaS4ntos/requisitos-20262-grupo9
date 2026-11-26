# Identificação e Análise de Stakeholders — Portal de Internacionalização

> Artefato referente à Issue **`[US] Identificar stakeholders`** (Milestone M1/M2 — Elicitação e Validação).

## Histórico de Versões


| Data       | Versão | Descrição                                                                                                                                                        | Autor                                 |
| ------------ | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| 29/10/2026 | 1.0     | Identificação de stakeholders, papéis, matriz de influência e personas iniciais                                                                                | Ana Luíza Dos Santos Souza (Grupo 9) |
| 23/11/2026 | 1.1     | Atualização após entrevista com Marcelo Ponte (DRI): inclusão do Departamento de Marketing da Unifor na governança e registro dos representantes reais da DRI | Ana Luíza Dos Santos Souza (Grupo 9) |

---

## 1. Catálogo de Stakeholders


| ID         | Stakeholder                                                 | Representante Identificado                                                                                               | Categoria                                        | Papel no Sistema                                                                                                                                                    | Principais Interesses e Necessidades                                                                                                                                       | Nível de Influência | Nível de Interesse |
| ------------ | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | --------------------- |
| **STK-01** | **Diretoria e Equipe da DRI (Relações Internacionais)**   | **Profa. Gina Pompeu** (Diretora), **Marcelo Ponte** (Supervisor — *Entrevistado*) e **Cremilda Moreira** (Supervisora) | Solicitante / Gestor do Domínio                 | Submeter conteúdos técnicos, aprovar informações sob o crivo da Diretora da DRI e realizar o atendimento presencial agendado sobre custos e mobilidade          | Garantir que informações fiquem restritas à comunidade interna, que custos sejam tratados presencialmente mediante agendamento e que a LGPD seja rigorosamente cumprida | **Alto**              | **Alto**            |
| **STK-02** | **Departamento de Marketing da Unifor**                     | Equipe de Comunicação e Marketing Institucional                                                                        | Guardião da Comunicação / Aprovador Editorial | Concentrar, revisar, corrigir e publicar oficialmente todo conteúdo aprovado pela Diretora da DRI nos canais da Unifor                                             | Garantir padronização visual, correção editorial e segurança institucional em toda comunicação publicada na Universidade                                            | **Alto**              | **Alto**            |
| **STK-03** | **Estudantes da Unifor (Graduação e Pós — *Outgoing*)** | Comunidade Discente Autenticada                                                                                          | Usuário Primário                               | Acessar mediante login institucional para consultar convênios, dupla titulação, vistos, linhas gerais de aproveitamento e agendar atendimento presencial na DRI  | Encontrar orientações claras sobre intercâmbio e agendar horário presencial na DRI para planejamento de custos                                                         | **Médio**            | **Alto**            |
| **STK-04** | **Estudantes Internacionais Vinculados (*Incoming*)**       | Intercambistas Estrangeiros na Unifor                                                                                    | Usuário Primário                               | Acessar o portal em Inglês (`EN`) para consultar orientações de chegada, visto brasileiro, *Buddy Program* e contatos da DRI                                     | Ter acesso em Inglês (`EN`) às diretrizes institucionais da Unifor                                                                                                       | **Baixo**             | **Alto**            |
| **STK-05** | **Docentes, Pesquisadores e Funcionários (Staff)**         | Corpo Docente e Colaboradores Unifor                                                                                     | Usuário Primário                               | Consultar apoio docente (*Identifica, Estimula, Acompanha*), fluxo de afastamento internacional e ações de internacionalização em casa (DRI + DRH)              | Localizar oportunidades de atuação internacional e procedimentos formais de afastamento                                                                                  | **Médio**            | **Médio**          |
| **STK-06** | **Coordenadores de Curso (Unifor)**                         | Coordenações de Curso                                                                                                  | Parte Interessada Acadêmica                     | Analisar solicitações de aproveitamento de disciplinas obedecendo aos critérios de carga horária e percentual de conteúdo de cada universidade parceira        | Garantir que os alunos compreendam as linhas gerais de equivalência curricular antes da mobilidade                                                                        | **Alto**              | **Médio**          |
| **STK-07** | **Equipe de TI e Conformidade Legal (LGPD)**                | TI Unifor / DPO                                                                                                          | Parte Interessada Técnica e Legal               | Prover autenticação institucional (`Unifor Online`) e assegurar que nenhum dado pessoal/sensível de aluno (nome, idade, nacionalidade) seja exposto publicamente | Conformidade estrita com a Lei nº 13.709/2018 (LGPD) e controle de acesso restrito                                                                                        | **Alto**              | **Médio**          |
| **STK-08** | **Professor da Disciplina**                                 | **Prof. Marcelo Bezerra de Alcântara**                                                                                  | Avaliador / Sponsor Acadêmico                   | Avaliar a aderência metodológica da elicitação, entrevista real, requisitos, diagramas UML, SRS e protótipo                                                    | Rastreabilidade entre a entrevista realizada com a DRI e os artefatos de engenharia de requisitos                                                                          | **Alto**              | **Alto**            |

---

## 2. Matriz de Poder (Influência) x Interesse

```mermaid
flowchart TB
    subgraph Q1["Quadrante 1: Gerenciar de Perto (Alta Influência e Alto Interesse)"]
        direction LR
        S1["STK-01: Diretoria e Equipe DRI (Gina Pompeu, Marcelo Ponte, Cremilda)"]
        S2["STK-02: Departamento de Marketing da Unifor"]
        S8["STK-08: Prof. Marcelo Bezerra de Alcântara"]
    end

    subgraph Q2["Quadrante 2: Manter Satisfeito (Alta Influência e Médio Interesse)"]
        direction LR
        S6["STK-06: Coordenadores de Curso"]
        S7["STK-07: Equipe de TI e Conformidade LGPD"]
    end

    subgraph Q4["Quadrante 3: Manter Informado (Média/Baixa Influência e Alto Interesse)"]
        direction LR
        S3["STK-03: Estudantes da Unifor (Outgoing)"]
        S4["STK-04: Estudantes Internacionais (Incoming)"]
    end

    subgraph Q3["Quadrante 4: Monitorar e Apoiar (Média Influência e Médio Interesse)"]
        direction LR
        S5["STK-05: Docentes, Pesquisadores e Funcionários (Staff)"]
    end

    Q1 --> Q2
    Q2 --> Q4
    Q4 --> Q3
```

| Quadrante da Matriz | Nível de Influência x Interesse | Stakeholders Alocados | Estratégia de Engajamento |
| --- | --- | --- | --- |
| **1. Gerenciar de Perto** | **Alta Influência / Alto Interesse** | `STK-01` (Diretoria DRI — Profa. Gina Pompeu, Marcelo Ponte, Cremilda Moreira), `STK-02` (Depto. de Marketing Unifor) e `STK-08` (Prof. Marcelo Bezerra) | Validação direta das regras de negócio, entrevistas e aprovação de escopo e governança editorial (`RN-01` a `RN-09`). |
| **2. Manter Satisfeito** | **Alta Influência / Médio Interesse** | `STK-06` (Coordenadores de Curso) e `STK-07` (TI Unifor / Conformidade LGPD) | Garantir conformidade com a autenticação Unifor Online (`RN-09`), bloqueio estrito LGPD (`RN-07`) e critérios gerais de aproveitamento (`RN-05`). |
| **3. Manter Informado** | **Baixa-Média Influência / Alto Interesse** | `STK-03` (Estudantes Unifor *Outgoing*) e `STK-04` (Estudantes Internacionais *Incoming*) | Oferecer interface intuitiva por abas ocultas (`RNF-18`), suporte bilíngue `PT-BR / EN` (`RN-03`) e agendamento presencial na DRI (`RN-04`). |
| **4. Monitorar / Apoiar** | **Média Influência / Médio Interesse** | `STK-05` (Docentes, Pesquisadores e Corpo Técnico-Administrativo) | Disponibilizar aba dedicada de Apoio Docente (*Identifica, Estimula, Acompanha*) e fluxo claro de afastamento (`RF-06`). |

---

## 3. Personas Fictícias de Modelagem (Apoio aos Casos de Uso e Protótipo)

> **Nota de Conformidade LGPD (`RN-07`):** Em cumprimento rigoroso à determinação da DRI na entrevista (*"dados sensíveis como nomes de alunos, idades, nacionalidades etc. não podem por motivo algum ser divulgados publicamente por força da LGPD"*), as personas abaixo são **personagens estritamente fictícios de modelagem de engenharia de requisitos**, utilizados apenas nos diagramas UML para representar os papéis dos atores humanos. O portal real jamais exibe listas ou dados pessoais de estudantes.

### Persona 1 — Mariana Alves (Personagem Fictício · Ator `AT-01`: Estudante Unifor *Outgoing*)

- **Papel representado:** Aluna regularmente matriculada na Unifor que acessa o portal com seu login do Unifor Online.
- **Objetivo no Portal:** Consultar convênios e acordos de Dupla Titulação do seu curso, verificar o checklist de visto, ler as linhas gerais de aproveitamento de disciplinas (carga horária e percentual de conteúdo) e **agendar atendimento presencial na DRI** para receber orientações sobre custos.

### Persona 2 — Lukas Meyer (Personagem Fictício · Ator `AT-03`: Estudante Internacional *Incoming*)

- **Papel representado:** Estudante estrangeiro vinculado a uma instituição parceira aceito para mobilidade na Unifor.
- **Objetivo no Portal:** Acessar o portal em **Inglês (`EN`)** mediante credencial institucional para consultar o guia de chegada, visto de estudante brasileiro (VITEM IV), *Buddy Program* e informações gerais de moradia (ciente de que a escolha entre residência ou aluguel particular fica a seu critério).

### Persona 3 — Carlos Eduardo (Personagem Fictício · Ator `AT-04`: Analista Técnico da DRI)

- **Papel representado:** Colaborador da DRI que organiza rascunhos de convênios e atende alunos agendados.
- **Objetivo no Portal:** Atualizar informações técnicas no painel de governança, encaminhá-las ao **crivo da Diretora da DRI** e à **revisão do Departamento de Marketing da Unifor** (`RN-01`), além de gerenciar os agendamentos presenciais solicitados pelos estudantes.
