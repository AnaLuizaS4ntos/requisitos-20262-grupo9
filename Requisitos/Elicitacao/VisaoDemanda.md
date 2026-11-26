# Visão da Demanda (VD) — Portal de Internacionalização Unifor

> **Documento elaborado e validado conforme o Template LAPIS v2.1.** Base documental: Proposta 4 do Eixo I (Internacionalização) do documento *Propostas de Projetos de Sistemas — Internacionalização e ENADE (Semestre 2026.2)* e **Entrevista de Elicitação e Validação realizada em 23/11/2026 com Marcelo Ponte (Supervisor de Apoio Docente da DRI — Unifor)**.

## Identificação e Histórico

| Campo | Informação |
| --- | --- |
| Nome e identificador da demanda | Portal de Internacionalização Unifor — `PROJ-04` (`requisitos-20262-grupo9`) |
| Tipo | Novo sistema (Portal Web Institucional de Acesso Restrito) |
| Sistema ou produto relacionado | Ecossistema Digital Unifor / Serviços da Diretoria de Relações Internacionais (DRI) |
| Área solicitante | Diretoria de Relações Internacionais (DRI) — Universidade de Fortaleza (Unifor) |
| Responsável pela elaboração | Ana Luíza Dos Santos Souza — Grupo 9 (Engenharia de Requisitos 2026.2) |
| Responsável pela validação | **Marcelo Ponte** (Supervisor de Apoio Docente da DRI) / Prof. Marcelo Bezerra de Alcântara |
| Situação do documento | **Validada pelas partes interessadas** |
| Versão e data | 1.1 — 23/11/2026 |

| Data | Versão | Descrição da alteração | Autor |
| --- | --- | --- | --- |
| 29/10/2026 | 1.0 | Elaboração inicial da Visão da Demanda para o Projeto 4 — Portal de Internacionalização | Ana Luíza Dos Santos Souza (Grupo 9) |
| 23/11/2026 | 1.1 | Validação do escopo e resolução das questões `PQ-01` a `PQ-05` após entrevista oficial com Marcelo Ponte (DRI Unifor): acesso restrito via login institucional, idiomas PT/EN, governança Diretoria DRI + Marketing, linhas gerais de aproveitamento, custos via agendamento presencial, autonomia de hospedagem e proteção rigorosa da LGPD | Ana Luíza Dos Santos Souza (Grupo 9) |

---

## 1. Objetivo

Melhorar a experiência de **estudantes, docentes, funcionários e gestores da Universidade de Fortaleza (Unifor)** na busca por informações, orientações e serviços de internacionalização, disponibilizando um **portal institucional de acesso autenticado, acessível e bilíngue (Português e Inglês)** com informações estruturadas sobre intercâmbio acadêmico, dupla titulação, vistos, documentação, linhas gerais de aproveitamento de disciplinas, orientações sobre modalidades de hospedagem, contatos e **agendamento de atendimento presencial na DRI** para orientação de custos.

---

## 2. Contexto, Problema e Descrição Sumária da Demanda

- **Situação atual (Confirmada):** Atualmente, toda a comunicação institucional da Universidade de Fortaleza é concentrada e revisada pelo **Departamento de Marketing da Unifor**, e a página da DRI no site institucional (`unifor.br/dri/inicial`) apresenta informações gerais em formato estático. Orientações detalhadas sobre custos de intercâmbio são repassadas pessoalmente aos estudantes mediante agendamento na DRI, e a análise de aproveitamento de disciplinas depende da avaliação de carga horária e percentual de conteúdo de cada universidade parceira.
- **Problema ou oportunidade:** Estudantes e docentes necessitam de um ambiente estruturado e exclusivo para a comunidade interna da Unifor que organize as oportunidades de mobilidade (+170 instituições parceiras e 15 programas de dupla titulação), requisitos de vistos, linhas gerais de aproveitamento curricular e o agendamento de atendimento presencial junto à DRI, garantindo ao mesmo tempo que nenhuma publicação ocorra sem o crivo da Diretora da DRI e a revisão do Marketing, e que nenhum dado pessoal de estudante seja exposto (LGPD).
- **Públicos afetados e impactos:**
  - **Estudantes da Unifor (Graduação e Pós-Graduação):** acesso autenticado a convênios por curso, checklists de vistos, linhas gerais de aproveitamento de estudos e agendamento presencial na DRI para orientação de custos.
  - **Estudantes Internacionais Vinculados (*Incoming*):** acesso em Inglês (`EN`) às orientações de chegada, visto, *Buddy Program* e contatos da DRI.
  - **Docentes, Funcionários e Gestores:** consulta a serviços de apoio docente (*Identifica, Estimula e Acompanha*), fluxo de afastamento internacional e mobilidade de staff.
  - **Diretoria da DRI e Departamento de Marketing:** governança estruturada para garantir que todo conteúdo passe pelo crivo da Diretora da DRI e pela revisão oficial do Marketing antes da publicação.
- **Evidências disponíveis:**
  1. Documento *Propostas de Projetos de Sistemas — Internacionalização e ENADE (2026.2)*, item *4. Portal de Internacionalização*;
  2. Levantamento da página atual da DRI (`unifor.br/dri/inicial`);
  3. **Entrevista formal com Marcelo Ponte (Supervisor de Apoio Docente da DRI Unifor)** registrada em [RoteiroEntrevistas.md](RoteiroEntrevistas.md).
- **Descrição sumária da demanda:** Portal web responsivo, acessível (WCAG 2.1 AA) e bilíngue (`PT-BR` e `EN`), de **acesso restrito a usuários autenticados da Unifor**, estruturado em abas para consulta de perfis de mobilidade, catálogo de convênios e dupla titulação, guias práticos (vistos/documentação, linhas gerais de aproveitamento curricular, esclarecimento sobre autonomia de hospedagem e agendamento presencial para custos), apoio docente, contatos da equipe DRI e painel de governança editorial com aprovação em duas etapas (Diretora da DRI + Departamento de Marketing).

---

## 3. Proposta de Valor e Sucesso da Demanda

| Benefício esperado | Indicador ou evidência | Resultado desejado | Como e quando avaliar |
| --- | --- | --- | --- |
| Centralizar e organizar a busca por informações para a comunidade interna | Navegação estruturada por abas (ocultando seções não utilizadas) e busca rápida de convênios | Estudante ou docente autenticado localiza convênios, guias ou agendamento em até 3 cliques | Validação no protótipo navegável ([index.html](../../index.html) e Figma) |
| Garantir segurança institucional e governança da comunicação | Fluxo de aprovação exigindo crivo da Diretora da DRI e revisão do Departamento de Marketing | 100% dos conteúdos publicados passam pelo fluxo `Rascunho DRI → Aprovação Diretora DRI → Publicação Marketing` | Verificação das regras `RN-01` e especificação do `CDU-02` |
| Direcionar corretamente o atendimento presencial sobre custos | Disponibilidade de formulário de orientação e agendamento presencial com a DRI | Alunos agendam atendimento presencial na DRI para orientação financeira personalizada | Validação funcional do módulo de atendimento/agendamento (`RF-08`) |
| Assegurar conformidade legal estrita com a LGPD | Ausência total de divulgação pública de dados pessoais/sensíveis de estudantes e acesso restrito por login | Zero exposição de nomes, idades ou nacionalidades de alunos e autenticação obrigatória | Auditoria dos requisitos `RN-07`, `RN-09`, `RNF-12` e `RNF-16` |

---

## 4. Partes Interessadas

| Parte interessada | Papel e interesse | Responsabilidade | Representante |
| --- | --- | --- | --- |
| **Diretoria de Relações Internacionais (DRI)** | Solicitante e gestora do domínio de internacionalização | Elaborar conteúdos técnicos, aprovar informações sob o crivo da Diretora da DRI e realizar o atendimento presencial agendado sobre custos | **Profa. Gina Pompeu** (Diretora), **Marcelo Ponte** (Supervisor de Apoio Docente — *Entrevistado*) e **Cremilda Moreira** (Supervisora) |
| **Departamento de Marketing da Unifor** | Guardião da comunicação e identidade visual institucional | Concentrar, corrigir, revisar e autorizar a publicação final de qualquer conteúdo nos canais da Unifor | Equipe de Marketing Unifor |
| **Estudantes da Unifor (Graduação e Pós)** | Usuários principais autenticados | Consultar convênios, dupla titulação, checklists de vistos, linhas gerais de aproveitamento e agendar atendimento presencial na DRI | Comunidade Discente Unifor |
| **Docentes, Coordenadores e Funcionários** | Usuários autenticados e orientadores acadêmicos | Consultar apoio docente, fluxo de afastamento e analisar equivalência de disciplinas conforme carga horária e percentual de conteúdo | Corpo Docente e Coordenações de Curso |
| **Equipe de Projeto (Grupo 9)** | Equipe de Engenharia de Requisitos | Elicitar, validar, especificar (SRS/UML) e prototipar a solução | **Ana Luíza Dos Santos Souza** |
| **Professor da Disciplina** | Avaliador e orientador metodológico | Avaliar a rastreabilidade, qualidade dos requisitos, UML e protótipo | **Prof. Marcelo Bezerra de Alcântara** |

---

## 5. Usuários e Atores Externos

| ID | Usuário, sistema ou dispositivo | Objetivo ou papel na interação | Contexto de uso relevante |
| --- | --- | --- | --- |
| **AT-01** | **Estudante Unifor (*Outgoing*)** | Acessar o portal mediante login institucional para consultar convênios, dupla titulação, vistos, linhas gerais de aproveitamento e agendar orientação presencial de custos na DRI | Acesso autenticado web (desktop ou mobile) em `PT-BR` ou `EN` |
| **AT-02** | **Docente / Pesquisador / Funcionário** | Acessar o portal mediante login institucional para consultar serviços de apoio docente, fluxo de afastamento e oportunidades para staff | Acesso autenticado web |
| **AT-03** | **Estudante Internacional Vinculado (*Incoming*)** | Acessar em Inglês (`EN`) as orientações de recepção, visto brasileiro (VITEM IV), *Buddy Program* e contatos da DRI | Acesso autenticado com credencial institucional |
| **AT-04** | **Equipe e Diretoria da DRI** | Cadastrar/atualizar conteúdos técnicos, submeter ao crivo da Diretora da DRI e gerenciar agendamentos e solicitações de orientação | Acesso administrativo autenticado no painel de governança |
| **AT-05** | **Coordenador de Curso** | Consultar linhas gerais de mobilidade e analisar aproveitamento de disciplinas (carga horária e percentual de conteúdo) | Acesso autenticado web |
| **AT-06** | **Sistema de Autenticação Institucional (Unifor Online)** | Autenticar alunos, professores, funcionários e gestores da Unifor para liberar o acesso ao portal | Ator externo obrigatório (`RN-09`) |
| **AT-07** | **Revisor do Departamento de Marketing Unifor** | Revisar, corrigir e aprovar a publicação final dos conteúdos previamente validados pela Diretora da DRI | Acesso administrativo no fluxo de governança (`RN-01`, `CDU-02`) |

---

## 6. Escopo e Entregas Previstas

### 6.1. Incluído na demanda (Validado na Entrevista)

- **Controle de Acesso Restrito (Login Institucional):** acesso exclusivo para alunos, professores, funcionários e gestores da Unifor (`RN-09`).
- **Catálogo de Programas, Convênios (+170 IES) e Dupla Titulação (15 programas):** consulta filtrável por modalidade, centro/curso, país e idioma exigido, além de informações sobre I-MAT Erasmus, Consórcio GU8, *Buddy Program*, EducationUSA e Top Espanha.
- **Guia e Checklist de Vistos e Documentação:** passo a passo orientativo de documentos acadêmicos e consulares.
- **Guia de Linhas Gerais de Aproveitamento de Disciplinas:** orientação institucional explicando que a equivalência obedece aos critérios de **carga horária e percentual de conteúdo programático**, que variam conforme cada universidade parceira.
- **Orientações sobre Custos (via Agendamento Presencial) e Autonomia de Hospedagem:** esclarecimento sobre taxas na Unifor (inscrição e trancamento), agendamento de atendimento presencial na DRI para tratar de custos e informação de que a escolha de hospedagem (residência universitária, onde houver, ou aluguel de casa/apartamento) fica a critério do aluno, sem indicação de locais específicos pela DRI.
- **Catálogo de Serviços de Apoio Docente, Staff e Contatos da DRI:** pilares *Identifica, Estimula e Acompanha*, fluxo de afastamento docente e contatos dos setores da DRI.
- **Interface Bilíngue (`PT-BR` e `EN`) e Acessível (`WCAG 2.1 AA`):** alternância entre Português e Inglês e controles de acessibilidade.
- **Painel de Governança Editorial (DRI + Marketing):** fluxo de publicação com aprovação da Diretora da DRI e revisão final do Departamento de Marketing da Unifor, garantindo também conformidade total com a LGPD (proibição de divulgar dados pessoais/sensíveis de alunos).

### 6.2. Fora do escopo (Validado na Entrevista)

- Acesso público aberto a pessoas sem vínculo com a Unifor (validado por Marcelo Ponte: o portal deve ser restrito a alunos e funcionários).
- Divulgação pública de nomes, idades, nacionalidades ou quaisquer dados pessoais/sensíveis de estudantes intercambistas (estritamente proibido por força da LGPD).
- Indicação ou recomendação de locais específicos de hospedagem, imobiliárias ou anúncios de moradia (a escolha é de critério exclusivo do aluno).
- Divulgação de valores fechados de custo de vida sem atendimento (as informações de custos são tratadas pessoalmente na DRI mediante agendamento).
- Tabelas fixas pré-aprovadas de equivalência de disciplinas (pois a análise varia conforme carga horária e percentual de conteúdo de cada universidade parceira).
- Idiomas adicionais além de Português e Inglês.

### 6.3. Evoluções futuras — opcional

- Integração direta da agenda de atendimento presencial da DRI com o calendário institucional do Unifor Online.
- Submissão digital de documentos de *Learning Agreement* integrada ao protocolo da Secretaria Acadêmica / DAE.

### 6.4. Entregas e marcos

| Entrega ou marco | Resultado previsto | Data ou condição | Natureza do prazo |
| --- | --- | --- | --- |
| **M1 — Elicitação e UML (P1)** | Visão da Demanda, Glossário, Stakeholders, Entrevistas, RF, RNF, RN, Backlog e UML | Concluído | Obrigatório |
| **M2 — Especificação e Protótipo (P2)** | Entrevista validada com a DRI, atualização de artefatos/SRS e Protótipo navegável (Figma + HTML) | 23/11/2026 | Obrigatório |
| **M3 — Pitch Final (P3)** | Apresentação final (Pitch), demonstração do protótipo e evolução das sprints | 29/11/2026 a 01/12/2026 | Obrigatório |

---

## 7. Necessidades e Catálogo de Funcionalidades

### 7.1. Necessidades Identificadas e Validadas

| ID | Necessidade | Fonte ou evidência | Públicos ou atores relacionados |
| --- | --- | --- | --- |
| **NEC-01** | Consultar em ambiente autenticado os programas de intercâmbio (+170 IES) e acordos de dupla titulação (15) elegíveis para cada curso | Proposta 4 + Entrevista Marcelo Ponte (DRI) | AT-01, AT-02, AT-05, AT-06 |
| **NEC-02** | Compreender a documentação exigida e os procedimentos para obtenção de visto estudantil e seguro-saúde | Proposta 4 + Entrevista Marcelo Ponte (DRI) | AT-01, AT-03 |
| **NEC-03** | Compreender as linhas gerais de aproveitamento de disciplinas e os critérios de carga horária e percentual de conteúdo exigidos | Entrevista Marcelo Ponte (DRI) | AT-01, AT-05 |
| **NEC-04** | Agendar atendimento presencial na DRI para receber informações de custos e consultar as regras gerais de autonomia sobre hospedagem | Entrevista Marcelo Ponte (DRI) | AT-01, AT-03, AT-04 |
| **NEC-05** | Localizar os setores da DRI, contatos institucionais e agendar orientação presencial ou enviar dúvidas | Proposta 4 + Entrevista Marcelo Ponte (DRI) | AT-01, AT-02, AT-03, AT-04 |
| **NEC-06** | Acessar o portal nos idiomas Português (`PT-BR`) e Inglês (`EN`) com organização em abas e acessibilidade digital | Proposta 4 + Entrevista Marcelo Ponte (DRI) | AT-01, AT-02, AT-03 |
| **NEC-07** | Garantir que toda atualização de conteúdo passe pelo crivo da Diretora da DRI e pela revisão oficial do Departamento de Marketing da Unifor | Entrevista Marcelo Ponte (DRI) | AT-04, AT-07 |
| **NEC-08** | Consultar orientações sobre serviços de apoio docente (*Identifica, Estimula, Acompanha*), fluxo de afastamento e mobilidade de staff | Proposta 4 + Levantamento DRI + Entrevista | AT-02, AT-04 |

### 7.2. Catálogo de Funcionalidades

| ID | Funcionalidade e resultado esperado | Necessidade | Atores (IDs) | Prioridade | Valor | Frequência | Escopo ou entrega | Especificação |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **F-01** | **Autenticar e Consultar Programas de Intercâmbio e Dupla Titulação:** acessar com login institucional o catálogo de universidades conveniadas e dupla titulação com filtros por curso, país, idioma e modalidade | NEC-01 | AT-01, AT-02, AT-05, AT-06 | Essencial | Alto | Alta | Entrega (MVP) | [CDU-01](../Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-01-Consultar-Guias-Mobilidade-Dupla-Titulacao.md) |
| **F-02** | **Consultar Guias e Checklists de Vistos e Documentação:** acessar checklist interativo de passaporte, carta de aceite, seguro-saúde e requisitos consulares | NEC-02 | AT-01, AT-03 | Essencial | Alto | Alta | Entrega (MVP) | [CDU-01](../Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-01-Consultar-Guias-Mobilidade-Dupla-Titulacao.md) |
| **F-03** | **Consultar Linhas Gerais de Aproveitamento de Disciplinas:** visualizar os critérios institucionais de equivalência baseados em carga horária e percentual de conteúdo programático | NEC-03 | AT-01, AT-05 | Essencial | Alto | Média | Entrega (MVP) | [CDU-01](../Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-01-Consultar-Guias-Mobilidade-Dupla-Titulacao.md) |
| **F-04** | **Consultar Orientações sobre Taxas, Agendamento de Custos e Hospedagem:** visualizar regra de taxas na Unifor, esclarecimento sobre autonomia de moradia (residência universitária ou aluguel) e acionar agendamento presencial para custos | NEC-04 | AT-01, AT-03, AT-04 | Essencial | Alto | Média | Entrega (MVP) | [CDU-01](../Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-01-Consultar-Guias-Mobilidade-Dupla-Titulacao.md) |
| **F-05** | **Consultar Serviços da DRI por Perfil (Aluno, Docente e Staff):** navegar pelas abas de jornada por perfil e pelos pilares de apoio docente (*Identifica, Estimula e Acompanha*) | NEC-05, NEC-08 | AT-01, AT-02, AT-03 | Essencial | Alto | Alta | Entrega (MVP) | [CDU-01](../Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-01-Consultar-Guias-Mobilidade-Dupla-Titulacao.md) |
| **F-06** | **Agendar Atendimento Presencial / Solicitar Orientação à DRI:** agendar atendimento presencial na DRI (especialmente para informações de custos) ou enviar dúvida categorizada, gerando protocolo | NEC-04, NEC-05 | AT-01, AT-02, AT-03, AT-04 | Essencial | Alto | Média | Entrega (MVP) | `CDU-06` |
| **F-07** | **Buscar Conteúdos e Convênios de Forma Unificada:** pesquisar rapidamente por curso, país, universidade ou programa | NEC-01, NEC-06 | AT-01, AT-02, AT-03 | Essencial | Alto | Alta | Entrega (MVP) | [CDU-01](../Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-01-Consultar-Guias-Mobilidade-Dupla-Titulacao.md) |
| **F-08** | **Alternar Idioma (Português / Inglês) e Recursos de Acessibilidade:** alternar exibição entre `PT-BR` e `EN` e ajustar contraste e tamanho de fonte | NEC-06 | AT-01, AT-02, AT-03 | Essencial | Alto | Alta | Entrega (MVP) | [RNF](../Requisitos%20N%C3%A3o%20Funcionais/RequisitosNaoFuncionais.md) |
| **F-09** | **Gerenciar, Aprovar (Diretoria DRI) e Publicar Conteúdos (Marketing):** submeter conteúdos da DRI ao crivo da Diretora da DRI e à revisão/publicação final pelo Departamento de Marketing da Unifor | NEC-07 | AT-04, AT-06, AT-07 | Essencial | Alto | Média | Entrega (MVP) | [CDU-02](../Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-02-Gerenciar-Conteudos-Portal-DRI.md) |
| **F-10** | **Gerenciar Agendamentos e Solicitações de Orientação na DRI:** acompanhar pedidos de agendamento presencial (custos/mobilidade) e dúvidas enviadas pelos usuários autenticados | NEC-04, NEC-05 | AT-04 | Importante | Médio | Média | Entrega (MVP) | [CDU-02](../Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-02-Gerenciar-Conteudos-Portal-DRI.md) |

---

## 8. Visão Geral da Solução e Impactos

- **Responsabilidades da solução:** Autenticar membros da comunidade acadêmica da Unifor; apresentar informações estruturadas por abas sobre internacionalização (mantendo ocultas as seções não utilizadas para clareza visual); disponibilizar versões em Português e Inglês; permitir o agendamento de atendimento presencial na DRI para detalhamento de custos; impedir qualquer divulgação de dados pessoais/sensíveis de alunos (LGPD); e assegurar o fluxo de governança entre Diretoria da DRI e Departamento de Marketing.
- **Sistemas ou dispositivos externos:** Navegadores web (desktop e mobile) e Sistema de Autenticação Institucional (`Unifor Online` — `AT-06`).

### 8.1. Sistemas e processos impactados

| Sistema ou processo | Impacto esperado | Responsável ou dependência | Situação |
| --- | --- | --- | --- |
| Atendimento presencial da DRI (orientação de custos e mobilidade) | Organização prévia por meio de agendamento digital autenticado pelo aluno | Equipe da DRI | Confirmado na entrevista |
| Fluxo de comunicação e publicação institucional | Alinhamento entre o crivo da Diretora da DRI e a revisão/publicação pelo Departamento de Marketing da Unifor | Diretoria DRI + Marketing Unifor | Confirmado na entrevista |
| Autenticação Institucional (Unifor Online) | Restrição de acesso ao portal apenas para alunos, professores, funcionários e gestores | TI Unifor | Confirmado na entrevista |

---

## 9. Condições Gerais da Demanda

| Tipo | Condição e impacto na demanda | Responsável ou fonte | Referência, se houver |
| --- | --- | --- | --- |
| **Restrição Legal Crítica (LGPD)** | **Dados pessoais e sensíveis de alunos (nomes, idades, nacionalidades etc.) NÃO podem, por motivo algum, ser divulgados publicamente no portal, por força da Lei nº 13.709/2018 (LGPD).** | Marcelo Ponte (DRI Unifor) | [Regras de Negócio (`RN-07`)](../Especifica%C3%A7%C3%A3o%20de%20Regra%20de%20Negocio/RegrasDeNegocio.md) e [RNF (`RNF-16`)](../Requisitos%20N%C3%A3o%20Funcionais/RequisitosNaoFuncionais.md) |
| **Regra de Acesso (`RN-09`)** | O acesso às informações do portal deve ser restrito a alunos, professores, funcionários e gestores autenticados da Unifor. | Marcelo Ponte (DRI Unifor) | [Regras de Negócio (`RN-09`)](../Especifica%C3%A7%C3%A3o%20de%20Regra%20de%20Negocio/RegrasDeNegocio.md) |
| **Regra de Governança (`RN-01`)** | Toda publicação ou atualização no portal deve passar pelo crivo da Diretora da DRI e pela revisão/concentração do Departamento de Marketing da Unifor. | Marcelo Ponte (DRI Unifor) | [Regras de Negócio (`RN-01`)](../Especifica%C3%A7%C3%A3o%20de%20Regra%20de%20Negocio/RegrasDeNegocio.md) |
| **Regra de Negócio (Custos e Hospedagem — `RN-04`)** | Informações de custos são tratadas pessoalmente na DRI mediante agendamento; o portal não indica locais de hospedagem, cabendo ao aluno optar por residência universitária (onde houver) ou aluguel particular. | Marcelo Ponte (DRI Unifor) | [Regras de Negócio (`RN-04`)](../Especifica%C3%A7%C3%A3o%20de%20Regra%20de%20Negocio/RegrasDeNegocio.md) |
| **Regra de Negócio (Aproveitamento — `RN-05`)** | O portal apresenta linhas gerais de aproveitamento, cuja análise obedece a critérios de carga horária e percentual de conteúdo de cada universidade parceira. | Marcelo Ponte (DRI Unifor) | [Regras de Negócio (`RN-05`)](../Especifica%C3%A7%C3%A3o%20de%20Regra%20de%20Negocio/RegrasDeNegocio.md) |
| **Qualidade (Bilíngue e Acessibilidade)** | O portal deve operar em Português (`PT-BR`) e Inglês (`EN`) e atender às diretrizes WCAG 2.1 AA. | Marcelo Ponte (DRI Unifor) / Proposta 4 | [Requisitos Não Funcionais](../Requisitos%20N%C3%A3o%20Funcionais/RequisitosNaoFuncionais.md) |

---

## 10. Riscos e Questões Resolvidas na Entrevista

| ID | Tipo | Questão investigada | Decisão / Resolução obtida com a DRI (Marcelo Ponte) | Responsável e data | Situação |
| --- | --- | --- | --- | --- | --- |
| **PQ-01** | Decisão de escopo | Quais idiomas são necessários para o portal? | **Resolvido:** Basta que o portal seja em **Português (`PT-BR`) e Inglês (`EN`)**. | Marcelo Ponte (DRI) — 23/11/2026 | **Resolvido** |
| **PQ-02** | Decisão de governança | Quem aprova e publica as informações no portal? | **Resolvido:** Passa pelo **crivo da Diretora da DRI** e pela revisão/publicação do **Departamento de Marketing da Unifor**. | Marcelo Ponte (DRI) — 23/11/2026 | **Resolvido** |
| **PQ-03** | Regra de negócio | Como tratar informações de custos e dicas de hospedagem? | **Resolvido:** Custos são informados **pessoalmente na DRI mediante agendamento**. A DRI **não indica locais de hospedagem** (aluno escolhe residência universitária, onde houver, ou aluguel). | Marcelo Ponte (DRI) — 23/11/2026 | **Resolvido** |
| **PQ-04** | Regra de negócio | O guia de aproveitamento terá linhas gerais ou tabela prévia por curso? | **Resolvido:** Deve apresentar **linhas gerais**, pois a análise obedece a critérios de **carga horária e percentual de conteúdo** que variam conforme cada universidade parceira. | Marcelo Ponte (DRI) — 23/11/2026 | **Resolvido** |
| **PQ-05** | Regra de acesso | O portal será público ou restrito com login? | **Resolvido:** Deve ser **restrito a alunos, professores, funcionários e gestores da Unifor** mediante autenticação institucional. | Marcelo Ponte (DRI) — 23/11/2026 | **Resolvido** |

---

## 11. Documentos Relacionados

| Documento | Conteúdo sob sua responsabilidade | Referência e situação |
| --- | --- | --- |
| **Glossário do Projeto** | Termos, siglas e definições do domínio de internacionalização acadêmica | [Glossario.md](Glossario.md) — Atualizado (v1.1) |
| **Mapeamento de Stakeholders** | Identificação, papéis (incluindo Marketing e DRI), matriz de influência e personas | [Stakeholders.md](Stakeholders.md) — Atualizado (v1.1) |
| **Roteiro e Registro de Entrevistas** | Entrevista completa com Marcelo Ponte (Supervisor DRI) e decisões derivadas | [RoteiroEntrevistas.md](RoteiroEntrevistas.md) — Validado (v1.1) |
| **Requisitos Funcionais (RF)** | Catálogo detalhado de Requisitos Funcionais (`RF-01` a `RF-12`) e rastreabilidade | [RequisitosFuncionais.md](RequisitosFuncionais.md) — Atualizado (v1.1) |
| **Backlog Priorizado** | User Stories (`US-01` a `US-12`) priorizadas com critérios de aceitação | [BacklogPriorizado.md](BacklogPriorizado.md) — Atualizado (v1.1) |
| **Requisitos Não Funcionais (RNF)** | Requisitos de segurança, login restrito, LGPD, bilíngue (PT/EN) e acessibilidade | [RequisitosNaoFuncionais.md](../Requisitos%20N%C3%A3o%20Funcionais/RequisitosNaoFuncionais.md) — Atualizado (v1.1) |
| **Regras de Negócio (RN)** | Políticas de acesso restrito, governança DRI+Marketing, custos por agendamento e LGPD | [RegrasDeNegocio.md](../Especifica%C3%A7%C3%A3o%20de%20Regra%20de%20Negocio/RegrasDeNegocio.md) — Atualizado (v1.1) |
| **Diagramas UML** | Diagramas de Casos de Uso, Classes, Sequência, Componentes e Implantação | [diagrams/README.md](../../diagrams/README.md) — Atualizado (v1.1) |

---

## 12. Validação da Visão

### 12.1. Checklist

- [x] Objetivo, contexto e problema estão claros e validados com a DRI.
- [x] Benefícios e condições de sucesso estão descritos.
- [x] Responsáveis por decisões e validação estão identificados (**Marcelo Ponte — DRI Unifor**).
- [x] Usuários e atores externos relevantes estão representados (`AT-01` a `AT-07`).
- [x] Escopo, exclusões e evoluções estão diferenciados conforme entrevista.
- [x] Necessidades têm identificadores (`NEC-01` a `NEC-08`) e fontes confirmadas.
- [x] Funcionalidades têm identificadores (`F-01` a `F-10`), prioridades, atores por ID e vínculo com necessidades.
- [x] Valor e frequência são tratados separadamente.
- [x] Cada funcionalidade tem referência à especificação.
- [x] A visão geral da solução esclarece seus limites, interações externas e impactos.
- [x] Diagramas e protótipos estão alinhados às regras validadas.
- [x] Restrições críticas de LGPD, acesso restrito e governança com Marketing estão registradas.
- [x] Informações detalhadas estão nos documentos apropriados, com referências consistentes.
- [x] O conteúdo foi revisado e validado com base na entrevista oficial da DRI.

### 12.2. Critérios de conclusão e encaminhamento

- **Condição atual:** **Validada pelas partes interessadas** — Todas as questões de escopo, acesso, idiomas, aproveitamento, custos, hospedagem, governança e LGPD (`PQ-01` a `PQ-05`) foram respondidas e confirmadas por **Marcelo Ponte (Supervisor de Apoio Docente da DRI Unifor)**.

### 12.3. Registro da validação

| Versão | Responsável e papel | Data | Condição da VD | Resultado e ressalvas |
| --- | --- | --- | --- | --- |
| 1.0 | Ana Luíza Dos Santos Souza (Grupo 9) | 29/10/2026 | Apta para iniciar a especificação | Estrutura inicial baseada na Proposta 4 aguardando entrevista com a DRI. |
| 1.1 | **Marcelo Ponte** (Supervisor de Apoio Docente — DRI Unifor) / Ana Luíza Dos Santos Souza | 23/11/2026 | **Validada pelas partes interessadas** | Escopo validado com 6 diretrizes mandatórias: acesso restrito via login institucional, idiomas PT/EN, linhas gerais de aproveitamento (carga horária e % de conteúdo), custos via agendamento presencial na DRI, não indicação de locais de hospedagem, governança Diretora DRI + Marketing e proteção rigorosa da LGPD. |
