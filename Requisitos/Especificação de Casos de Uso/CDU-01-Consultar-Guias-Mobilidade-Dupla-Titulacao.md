# Especificação de Requisitos Funcionais — Caso de Uso (CDU-01)

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 29/10/2026 | 1.0 | Especificação inicial do Caso de Uso CDU-01 | Ana Luíza Dos Santos Souza (Grupo 9) |
| 23/11/2026 | 1.1 | Atualização pós-entrevista com Marcelo Ponte (DRI Unifor): precondição de login institucional restrito, idiomas PT-BR e EN, linhas gerais de aproveitamento (carga horária e % de conteúdo), orientação de custos via agendamento presencial e não indicação de locais de hospedagem | Ana Luíza Dos Santos Souza (Grupo 9) |

---

## 1. Nome do Caso de Uso

**CDU-01 — Consultar Programas de Mobilidade, Dupla Titulação e Guias Práticos de Internacionalização**

## 2. Objetivo

Permitir que alunos, professores, funcionários e gestores autenticados da Unifor consultem, em ambiente restrito e organizado por abas, os programas de intercâmbio acadêmico (+170 IES), acordos de dupla titulação (15 programas), checklists de vistos, linhas gerais de aproveitamento de disciplinas, diretrizes sobre hospedagem e agendamento presencial na DRI para orientação de custos, nos idiomas Português (`PT-BR`) ou Inglês (`EN`).

## 3. Tipo de Caso de Uso

Concreto.

## 4. Atores

### 4.1. Primário
- `AT-01` — Estudante Unifor (*Outgoing*)
- `AT-02` — Docente / Pesquisador / Funcionário
- `AT-03` — Estudante Internacional Vinculado (*Incoming*)
- `AT-05` — Coordenador de Curso

### 4.2. Secundário
- `AT-06` — Sistema de Autenticação Institucional (Unifor Online)

### 4.3. Diagrama do Caso de Uso (CDU-01)

![Diagrama de Caso de Uso — CDU-01](../../diagrams/cdu-01-diagrama.svg)

## 5. Precondições

- **Autenticação Obrigatória (`RN-09`):** O ator deve estar autenticado com sua credencial institucional ativa no `Unifor Online` (`AT-06`), visto que o portal é restrito a alunos, professores, funcionários e gestores da Unifor.
- Existem convênios e guias previamente aprovados pela Diretora da DRI e revisados/publicados pelo Departamento de Marketing da Unifor (`RN-01`).

## 6. Fluxo Principal

### P1. Autenticar e acessar a Aba Inicial do Portal de Internacionalização
O ator autenticado acessa o Portal de Internacionalização. O sistema valida a sessão institucional junto ao `AT-06`, exibe a barra de acessibilidade, o seletor bilíngue (`PT` | `EN`), a barra de busca rápida e a pílula de navegação da DRI com a **Aba 1 (`Início & Perfis`)** ativa, mantendo as demais abas ocultas (`RNF-18`).

### P2. Selecionar Perfil ou Aba de Navegação na Pílula da DRI
O ator seleciona na pílula da DRI a aba desejada (**`Início & Perfis`**, **`Convênios & Dupla Titulação`**, **`Guias Práticos`**, **`Apoio Docente`** ou **`Equipe & Orientação`**) ou digita um termo na busca rápida (`RF-02`).

### P3. Filtrar e consultar Convênios e Dupla Titulação (quando selecionada a Aba 2)
O sistema oculta a aba anterior e exibe exclusivamente a aba **`Convênios & Dupla Titulação`**. O ator aplica filtros por Modalidade, Centro/Curso, País ou Idioma exigido e seleciona uma instituição parceira para visualizar sua ficha técnica (cursos elegíveis, pré-requisitos `RN-06` e isenção de taxas acadêmicas no destino), sem exibição de quaisquer dados pessoais de alunos (`RN-07`).

### P4. Consultar os Guias Práticos por Sub-abas (quando selecionada a Aba 3)
Ao selecionar a aba **`Guias Práticos`**, o sistema apresenta 4 botões de sub-abas (exibindo apenas 1 guia aberto por vez e ocultando os outros 3):
- **P4.1. Vistos e Documentação (`RF-03`):** o ator consulta e marca o checklist interativo de documentos pré-embarque (passaporte, carta de aceite, plano de estudos, seguro-saúde e visto consular — `RN-04`);
- **P4.2. Aproveitamento de Estudos (`RF-04`, `RN-05`):** o sistema apresenta as **linhas gerais** do fluxo de equivalência, explicitando que a análise obedece aos critérios de **carga horária e percentual de conteúdo programático**, que variam de acordo com cada universidade parceira;
- **P4.3. Custos e Taxas (`RF-05`, `RN-04`):** o sistema informa as taxas gerais na Unifor (inscrição e trancamento) e esclarece que **as informações detalhadas de custos são tratadas pessoalmente com o aluno na DRI mediante agendamento**, exibindo botão direto para agendar atendimento presencial;
- **P4.4. Hospedagem (`RF-05`, `RN-04`):** o sistema informa que **a DRI não indica locais específicos de hospedagem**, cabendo ao estudante escolher entre residência universitária (onde houver na instituição parceira) ou aluguel particular de casa/apartamento.

## 7. Fluxos Alternativos

### A1. Alternar idioma entre Português e Inglês (em qualquer passo)
- **A1.1.** O ator seleciona o botão **`PT`** ou **`EN`** na pílula de navegação da DRI (`RF-09`, `RN-03`).
- **A1.2.** O sistema atualiza imediatamente os títulos e textos da interface para o idioma escolhido (Português ou Inglês).
- **A1.3.** O fluxo retorna ao passo em que o ator se encontrava.

### A2. Nenhum convênio encontrado para os filtros aplicados (no passo P3)
- **A2.1.** O sistema identifica que nenhum convênio atende simultaneamente aos filtros selecionados.
- **A2.2.** O sistema exibe o contador `0 convênio(s)` e permite redefinir os filtros para `"Todos"`.
- **A2.3.** O fluxo retorna ao passo **P3**.

### A3. Consultar Apoio Docente (quando selecionada a Aba 4)
- **A3.1.** O ator docente ou coordenador clica na aba **`Apoio Docente`** (`RF-06`).
- **A3.2.** O sistema exibe os 3 botões dos pilares de apoio docente (**`1. IDENTIFICA`**, **`2. ESTIMULA`** e **`3. ACOMPANHA & AFASTAMENTO`**), mostrando o detalhamento do pilar clicado e o fluxo de solicitação de afastamento junto à Diretoria/Coordenação com envio à DRI.

## 8. Fluxos de Exceção

### E1. Usuário não autenticado tenta acessar o portal (no passo P1)
- **E1.1.** Caso o usuário não possua sessão ativa no login institucional (`Unifor Online`), o sistema bloqueia o acesso às informações do portal (`RN-09`, `RNF-12`) e exibe a tela de **Autenticação Institucional Obrigatória (Acesso Restrito a Alunos e Funcionários da Unifor)**.

## 9. Pós-condições

- O ator autenticado visualiza as informações oficiais da DRI e, caso deseje orientação detalhada sobre custos, segue para o agendamento presencial na Aba 5.

## 10. Requisitos Não Funcionais Específicos

- **RNF-12 / RNF-14:** Acesso restrito via Login Institucional Unifor Online.
- **RNF-16:** Proibição absoluta de divulgação de dados pessoais/sensíveis de alunos (LGPD).
- **RNF-18 / RNF-20 / RNF-21:** Navegação limpa por abas ocultas, suporte bilíngue (`PT-BR` e `EN`) e acessibilidade `WCAG 2.1 AA`.

## 11. Ponto de Extensão

### PE1. Agendar Atendimento Presencial na DRI (`RF-08` — Aba 5)
- A partir do Guia de Custos (**P4.3**) ou clicando na Aba 5 (**`Equipe & Orientação`**), o ator pode registrar o agendamento de atendimento presencial na DRI para orientação financeira personalizada (`RN-04`, `RN-08`).

## 12. Frequência de Utilização

Alta.

## 13. Interface Visual

### IV1. Portal de Internacionalização DRI por Abas ([index.html](../../index.html))
- **Elementos implementados:** Modal/Barra de sessão autenticada Unifor Online; barra de acessibilidade WCAG; banner Hero com foto de bandeiras internacionais; pílula da DRI em linha única com as 5 abas e seletor `PT | EN`; painéis que ocultam seções não utilizadas.

## 14. Observações

- Caso de uso integralmente alinhado às respostas de **Marcelo Ponte (Supervisor de Apoio Docente — DRI Unifor)** em 23/11/2026.

## 15. Referências

- [Visão da Demanda v1.1](../Elicitacao/VisaoDemanda.md)
- [Roteiro e Registro de Entrevistas v1.1](../Elicitacao/RoteiroEntrevistas.md)
- [Requisitos Funcionais v1.1](../Elicitacao/RequisitosFuncionais.md)
- [Regras de Negócio v1.1](../Especifica%C3%A7%C3%A3o%20de%20Regra%20de%20Negocio/RegrasDeNegocio.md) — `RN-01` a `RN-09`

---

## 16. Checklist de Validação do Artefato (CDU)

### 16.1. Estrutura mínima
- [x] Nome do caso de uso iniciado com verbo no infinitivo.
- [x] Objetivo claro e alinhado à entrevista da DRI.
- [x] Tipo do caso de uso informado (concreto).
- [x] Atores primários e secundário (`AT-06`) identificados.
- [x] Precondição de autenticação institucional obrigatória registrada (`RN-09`).
- [x] Fluxo principal completo e coerente com o comportamento por abas.
- [x] Fluxos alternativos e de exceção (bloqueio sem login) definidos.
- [x] Pós-condições e RNF registrados.

### 16.2. Qualidade, consistência e revisão
- [x] Linguagem simples, objetiva e verbos no presente do indicativo.
- [x] Regras validadas com Marcelo Ponte (`RN-03`, `RN-04`, `RN-05`, `RN-07`, `RN-09`) referenciadas.
- [x] Artefato pronto e sincronizado com o protótipo navegável.
