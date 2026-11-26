# Requisitos Funcionais e Backlog Priorizado — Portal de Internacionalização

> Artefato referente às Issues **`[US] Levantar requisitos funcionais`** e **`[US] Criar backlog inicial priorizado`** (Milestone M1/M2), atualizado após entrevista com **Marcelo Ponte (Supervisor de Apoio Docente — DRI Unifor)**.

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 29/10/2026 | 1.0 | Levantamento dos Requisitos Funcionais e criação do Product Backlog priorizado | Ana Luíza Dos Santos Souza (Grupo 9) |
| 23/11/2026 | 1.1 | Refinamento das User Stories e critérios de aceitação conforme entrevista com Marcelo Ponte (DRI): login restrito, PT/EN, linhas gerais de aproveitamento, agendamento presencial de custos, não indicação de locais de hospedagem, governança DRI + Marketing e proteção LGPD | Ana Luíza Dos Santos Souza (Grupo 9) |

---

## 1. Resumo dos Requisitos Funcionais (RF)

> A especificação completa e a matriz de rastreabilidade encontram-se em [RequisitosFuncionais.md](RequisitosFuncionais.md).

| ID | Requisito Funcional | Prioridade |
| --- | --- | --- |
| **RF-01** | Autenticar usuário (Unifor Online) e consultar catálogo de intercâmbio (+170 IES) e dupla titulação (15) | Essencial |
| **RF-02** | Navegar por abas independentes e filtrar programas por curso, país, modalidade e idioma | Essencial |
| **RF-03** | Exibir guias e checklists interativos de documentação e vistos | Essencial |
| **RF-04** | Apresentar linhas gerais de aproveitamento de disciplinas (carga horária e percentual de conteúdo) | Essencial |
| **RF-05** | Informar regras de taxas, autonomia de hospedagem e direcionar custos para agendamento presencial na DRI | Essencial |
| **RF-06** | Exibir catálogo de serviços da DRI por perfil (Estudante Outgoing, Incoming, Docente e Staff) | Essencial |
| **RF-07** | Disponibilizar setores e contatos oficiais da equipe DRI | Essencial |
| **RF-08** | Agendar atendimento presencial na DRI (para custos e mobilidade) e registrar solicitação de orientação | Essencial |
| **RF-09** | Alternar idioma de exibição entre Português (`PT-BR`) e Inglês (`EN`) e controles de acessibilidade | Essencial |
| **RF-10** | Submeter conteúdos ao crivo da Diretora da DRI e à revisão/publicação do Departamento de Marketing | Essencial |
| **RF-11** | Exibir metadados de governança e bloquear qualquer divulgação de dados pessoais/sensíveis de alunos (LGPD) | Importante |
| **RF-12** | Gerenciar agendamentos presenciais e solicitações de orientação no painel da DRI | Importante |

---

## 2. Backlog do Produto Priorizado (User Stories Validadas)

| ID | User Story | Critérios de Aceitação Validados na Entrevista | RF Vinculado | Prioridade (MoSCoW) | Valor | Entrega / Escopo |
| --- | --- | --- | --- | --- | --- | --- |
| **US-01** | **Como** estudante ou docente da Unifor, **quero** acessar o portal mediante meu login institucional e filtrar as universidades parceiras de intercâmbio e dupla titulação pelo meu curso, **para** consultar oportunidades restritas à comunidade interna. | 1. Exige login institucional (`RN-09`) — bloqueado ao público externo.<br>2. Permite filtrar por modalidade (Intercâmbio / Dupla Titulação), país, idioma e centro/curso.<br>3. Não exibe nomes, idades ou nacionalidades de alunos (LGPD — `RN-07`). | RF-01, RF-02 | **Must Have (Alta)** | Alto | MVP |
| **US-02** | **Como** usuário autenticado, **quero** navegar por abas que ocultam as seções não utilizadas e pesquisar convênios na barra de busca rápida, **para** localizar informações sem poluição visual. | 1. Apenas a aba selecionada fica visível na tela.<br>2. Digitar na busca rápida abre e filtra automaticamente o catálogo de convênios. | RF-02 | **Must Have (Alta)** | Alto | MVP |
| **US-03** | **Como** estudante selecionado para mobilidade, **quero** consultar o guia e checklist de documentação e visto, **para** preparar meus documentos consulares e acadêmicos. | 1. Apresenta lista de documentos (passaporte, carta de aceite, plano de estudos, seguro-saúde, visto).<br>2. Permite marcar itens concluídos no checklist.<br>3. Exibe aviso de competência consular (`RN-04`). | RF-03 | **Must Have (Alta)** | Alto | MVP |
| **US-04** | **Como** estudante da Unifor, **quero** consultar as linhas gerais de aproveitamento de disciplinas, **para** compreender como minhas disciplinas serão avaliadas. | 1. Apresenta as linhas gerais do fluxo (antes do embarque, durante e retorno).<br>2. Explicita que a análise obedece a **critérios de carga horária e percentual de conteúdo**, que variam conforme cada universidade parceira (`RN-05`). | RF-04 | **Must Have (Alta)** | Alto | MVP |
| **US-05** | **Como** estudante, docente ou colaborador, **quero** acessar os serviços e setores da DRI segmentados pelo meu perfil, **para** entender o apoio oferecido pela Diretoria. | 1. Possui botões de perfil para Estudante *Outgoing*, *Incoming*, Docente (*Identifica, Estimula, Acompanha*) e Técnico-Administrativo (Staff).<br>2. Exibe os 3 setores e contatos oficiais da DRI. | RF-06, RF-07 | **Must Have (Alta)** | Alto | MVP |
| **US-06** | **Como** usuário do portal, **quero** alternar o idioma do portal entre Português (`PT-BR`) e Inglês (`EN`), **para** consultar as informações nos dois idiomas definidos pela DRI. | 1. Seletor bilíngue (`PT` e `EN`) visível na barra da DRI.<br>2. Traduz títulos e orientações entre Português e Inglês (`RN-03`). | RF-09 | **Must Have (Alta)** | Alto | MVP |
| **US-07** | **Como** gestor da DRI e revisor do Marketing, **quero** que toda atualização de conteúdo passe pelo crivo da Diretora da DRI e pela revisão do Departamento de Marketing da Unifor, **para** garantir segurança institucional na comunicação. | 1. Fluxo contempla status: *Rascunho DRI*, *Aprovado Diretora DRI* e *Revisado/Publicado pelo Marketing* (`RN-01`).<br>2. Bloqueia divulgação de dados sensíveis de alunos (LGPD — `RN-07`). | RF-10, RF-11 | **Must Have (Alta)** | Alto | MVP |
| **US-08** | **Como** estudante planejando intercâmbio, **quero** consultar as regras de taxas, entender a autonomia sobre hospedagem e agendar atendimento presencial na DRI sobre custos, **para** me planejar financeiramente com orientação oficial. | 1. Esclarece que informações detalhadas de custos são tratadas **pessoalmente na DRI mediante agendamento**.<br>2. Informa que **a DRI não indica locais de hospedagem** (aluno escolhe residência universitária, onde houver, ou aluguel de casa/apartamento — `RN-04`). | RF-05, RF-08 | **Must Have (Alta)** | Alto | MVP |
| **US-09** | **Como** usuário com necessidades de acessibilidade, **quero** ajustar o contraste de cores e o tamanho da fonte no portal, **para** consumir o conteúdo com autonomia. | 1. Barra superior com controles `A-`, `A`, `A+` e `Alto Contraste`.<br>2. Conformidade com `WCAG 2.1 AA`. | RF-09 / RNF | **Should Have (Média)** | Alto | MVP |
| **US-10** | **Como** estudante ou docente autenticado, **quero** agendar atendimento presencial na DRI (para tratar de custos ou mobilidade) pelo formulário do portal, **para** ser atendido pessoalmente pela equipe. | 1. Permite selecionar modalidade (Agendamento Presencial de Custos / Orientação Acadêmica), data/turno preferencial e mensagem.<br>2. Exige ciência da LGPD (`RN-07`) e gera protocolo (`RN-08`). | RF-08 | **Must Have (Alta)** | Alto | MVP |
| **US-11** | **Como** colaborador da DRI, **quero** visualizar os agendamentos presenciais e solicitações de orientação no painel gestor, **para** organizar o atendimento dos alunos. | 1. Lista agendamentos com status e categoria.<br>2. Acesso restrito à equipe da DRI (`RNF-12`). | RF-12 | **Should Have (Média)** | Médio | Release 2 |
