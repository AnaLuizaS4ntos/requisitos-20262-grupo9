# Roteiro e Registro de Entrevistas — Portal de Internacionalização

> Artefato referente às Issues **`[US] Elaborar roteiro de entrevistas`** e **`[US] Realizar entrevistas`** (Milestone M1/M2 — Elicitação e Validação).

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 29/10/2026 | 1.0 | Elaboração dos roteiros de entrevista por perfil de stakeholder e estrutura de consolidação | Ana Luíza Dos Santos Souza (Grupo 9) |
| 23/11/2026 | 1.1 | Registro oficial da entrevista realizada com Marcelo Ponte (Supervisor da DRI Unifor) e consolidação das decisões de negócio | Ana Luíza Dos Santos Souza (Grupo 9) |

---

## 1. Objetivo da Elicitação por Entrevistas

Investigar como estudantes, docentes e a equipe da Diretoria de Relações Internacionais (DRI) buscam, disponibilizam e atualizam informações e serviços de internacionalização, validando as questões centrais levantadas na Proposta 4:
1. **Acesso e Organização da Informação** (restrição de acesso à comunidade interna e arquitetura de conteúdos);
2. **Acessibilidade e Idiomas** (idiomas necessários e conformidade com acessibilidade);
3. **Governança de Conteúdo** (papel da Diretoria da DRI e do Departamento de Marketing da Unifor);
4. **Regras de Negócio de Aproveitamento, Custos, Hospedagem e LGPD**.

---

## 2. Roteiro Aplicado e Respostas Oficiais da Entrevista (DRI Unifor)

### Entrevistado: **Marcelo Ponte**
- **Cargo / Função:** Supervisor de Apoio Docente — Diretoria de Relações Internacionais (DRI) da Universidade de Fortaleza (Unifor)
- **Contato Institucional:** `+55 85 3477-3405` · `marceloponte@unifor.br`
- **Data do Retorno:** 23/11/2026
- **Meio de Coleta:** Entrevista estruturada por e-mail / documento escrito

---

### Perguntas e Respostas Registradas na Entrevista

#### 1. Organização e Acesso ao Portal (`PQ-05`)
- **Pergunta:** *A consulta aos guias (intercâmbio, dupla titulação, vistos, aproveitamento de disciplinas, custos e hospedagem) será 100% pública ou haverá áreas restritas que exigem login institucional (Unifor Online)?*
- **Resposta do Entrevistado (Marcelo Ponte — DRI):**
  > *"Na prática, o departamento de marketing da Unifor é que concentra todas as informações de tudo o que acontece na Universidade. Porém, mesmo que o Portal viesse a ser criado, as informações deveriam ficar restritas aos alunos e funcionários, tendo em vista que o programa de intercâmbio acadêmico, bolsas de estudos, informações sobre vistos, custos etc., somente dizem respeito aos alunos, professores e gestores da instituição, não havendo necessidade de ficar aberto ao público."*
- **Decisão de Requisito Derivada:** O portal **exige autenticação institucional (Login Unifor Online)**, restringindo o acesso exclusivamente a alunos, professores, funcionários e gestores da Unifor (`RF-01`, `RNF-12`, `RNF-14`, `RN-09`).

#### 2. Aproveitamento de Disciplinas (`PQ-04`)
- **Pergunta:** *No guia de aproveitamento de estudos, o portal deve apresentar apenas o fluxo e as regras gerais da Unifor ou também deve exibir uma tabela de equivalência prévia de disciplinas por curso?*
- **Resposta do Entrevistado (Marcelo Ponte — DRI):**
  > *"Deve apresentar linhas gerais, até mesmo porque a análise do aproveitamento deverá obedecer critérios de carga horária e percentual de conteúdo, que varia de acordo com cada universidade parceira."*
- **Decisão de Requisito Derivada:** O guia de aproveitamento de estudos (`RF-04`, `RN-05`) apresentará **as linhas gerais do processo e os critérios institucionais de análise (compatibilidade de carga horária e percentual de conteúdo programático)**, sem tabela fixa prévia, pois a equivalência varia conforme cada universidade parceira.

#### 3. Suporte Multilíngue (`PQ-01`)
- **Pergunta:** *Além de Português e Inglês, o idioma Espanhol é necessário para o portal ou há definição específica de idiomas para a DRI?*
- **Resposta do Entrevistado (Marcelo Ponte — DRI):**
  > *"Bastaria que o portal fosse em Português e Inglês."*
- **Decisão de Requisito Derivada:** O portal será **bilíngue**, suportando **Português (`PT-BR`) e Inglês (`EN`)** (`RF-09`, `RNF-20`, `RN-03`).

#### 4. Governança e Atualização de Conteúdo (`PQ-02`)
- **Pergunta:** *Como deve funcionar o fluxo de publicação e atualização das informações pela equipe da DRI?*
- **Resposta do Entrevistado (Marcelo Ponte — DRI):**
  > *"Caso tivesse o Portal, teria que passar pelo crivo da diretora da DRI. Contudo, ressalto que o marketing concentra, corrige e é responsável por toda a comunicação da Unifor. Tecnicamente é arriscado qualquer setor publicar algo nos canais da Unifor sem passar pelo Marketing."*
- **Decisão de Requisito Derivada:** O fluxo de governança editorial no sistema (`RF-10`, `RN-01`, `CDU-02`) deve contemplar **dupla validação antes da publicação**:
  1. Submissão pela equipe técnica da DRI e aprovação pelo **crivo da Diretora da DRI (Profa. Gina Pompeu)**;
  2. Revisão editorial e liberação final pelo **Departamento de Marketing da Unifor**.

#### 5. Orientação sobre Custos e Hospedagem (`PQ-03`)
- **Pergunta:** *Como a DRI trata a divulgação de estimativas de custos de vida e a indicação de opções de hospedagem?*
- **Resposta do Entrevistado (Marcelo Ponte — DRI):**
  > *"As informações de custos são faladas pessoalmente para os alunos quando vêm à DRI, mediante agendamento. Não falamos locais de hospedagem. Fica a critério do aluno escolher residência universitária, onde houver, ou alugar um local (casa ou apartamento)."*
- **Decisão de Requisito Derivada:**
  - **Custos (`RF-05`, `RF-08`, `RN-04`):** O portal **não exibe tabelas de valores financeiros de custo de vida**; informa as regras gerais de taxas acadêmicas e disponibiliza a funcionalidade de **Agendamento de Atendimento Presencial na DRI** para orientação detalhada de custos.
  - **Hospedagem (`RF-05`, `RN-04`):** O portal **não indica nem recomenda locais específicos de hospedagem**, informando apenas as modalidades existentes (residência universitária na instituição parceira, onde houver, ou aluguel particular de casa/apartamento a critério exclusivo do estudante).

#### 6. Conformidade com a LGPD e Proteção de Dados Sensíveis
- **Destaque Crítico do Entrevistado (Marcelo Ponte — DRI):**
  > *"IMPORTANTE: DADOS SENSÍVEIS COMO NOMES DE ALUNOS, IDADES, NACIONALIDADES ETC. NÃO PODEM, POR MOTIVO ALGUM, SEREM DIVULGADOS PUBLICAMENTE POR FORÇA DE LEI! (LGPD)"*
- **Decisão de Requisito Derivada:** Proibição absoluta de exibição ou divulgação pública de quaisquer dados pessoais ou sensíveis de estudantes (nomes, idades, nacionalidades, contatos ou histórico de intercambistas) em qualquer tela do portal (`RN-07`, `RNF-16`, `RNF-17`).

---

## 3. Síntese das Necessidades Confirmadas Pós-Entrevista

| ID | Problema / Necessidade Confirmada | Fonte de Validação | Impacto no Sistema (Rastreabilidade) |
| --- | --- | --- | --- |
| **DOR-01** | Informações de internacionalização devem ser restritas à comunidade acadêmica interna (alunos, docentes, funcionários e gestores) | Entrevista com Marcelo Ponte (DRI) | Autenticação institucional obrigatória (`RN-09`, `RNF-12`, `RNF-14`, `CDU-01`) |
| **DOR-02** | Necessidade de orientar alunos sobre convênios, dupla titulação e checklists de vistos em ambiente unificado | Proposta 4 + Entrevista DRI | Catálogo de convênios e guia de vistos (`NEC-01`, `NEC-02` → `RF-01`, `RF-02`, `RF-03`) |
| **DOR-03** | Dúvidas sobre aproveitamento de estudos, que depende de carga horária e percentual de conteúdo de cada universidade parceira | Entrevista com Marcelo Ponte (DRI) | Guia de linhas gerais de equivalência curricular (`NEC-03` → `RF-04`, `RN-05`) |
| **DOR-04** | Orientações de custos exigem atendimento presencial agendado na DRI, e a escolha de hospedagem é de autonomia do aluno | Entrevista com Marcelo Ponte (DRI) | Módulo de Agendamento Presencial na DRI e aviso sobre autonomia de moradia (`NEC-04`, `NEC-05` → `RF-05`, `RF-08`, `RN-04`) |
| **DOR-05** | Necessidade de navegação bilíngue sem complexidade excessiva de idiomas não prioritários | Entrevista com Marcelo Ponte (DRI) | Suporte bilíngue Português (`PT-BR`) e Inglês (`EN`) (`NEC-06` → `RF-09`, `RN-03`, `RNF-20`) |
| **DOR-06** | Risco institucional caso conteúdos sejam publicados sem o crivo da Diretora da DRI e sem a revisão do Marketing da Unifor | Entrevista com Marcelo Ponte (DRI) | Fluxo de governança com aprovação da Diretoria DRI + revisão do Marketing (`NEC-07` → `RF-10`, `RN-01`, `CDU-02`) |
| **DOR-07** | Obrigatoriedade legal de proteger dados pessoais e sensíveis de alunos (nomes, idades, nacionalidades) contra divulgação | Entrevista com Marcelo Ponte (DRI) | Bloqueio de exposição de dados pessoais de alunos e conformidade estrita com a LGPD (`RN-07`, `RNF-16`, `RNF-17`) |

---

## 4. Histórico de Coletas Realizadas

| Nº | Data | Entrevistado / Fonte | Cargo / Papel | Status |
| --- | --- | --- | --- | --- |
| 01 | 29/10/2026 | Documento Base — Proposta 4 (Eixo I — Internacionalização) | Disciplina de Engenharia de Requisitos (2026.2) | Concluído |
| 02 | 19/11/2026 | Levantamento Visual e Arquitetural (`unifor.br/dri/inicial`) | Análise da página institucional atual da DRI Unifor | Concluído |
| 03 | 23/11/2026 | **Marcelo Ponte** | **Supervisor de Apoio Docente — DRI Unifor** | **Concluído e Validado** |
