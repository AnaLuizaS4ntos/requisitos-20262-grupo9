# Revisão de Consistência — Alinhamento entre UML e Requisitos

> Artefato obrigatório da **Entrega P2 / Milestone M2** (*"2. Revisão de consistência: Alinhamento entre UML e requisitos"*), comprovando a rastreabilidade bidirecional e a ausência de contradições entre o [Documento SRS (IEEE 830)](SRS-IEEE-830.md), os Requisitos Funcionais (`RF-01` a `RF-12`), Regras de Negócio (`RN-01` a `RN-09`), Casos de Uso (`CDU-01` e `CDU-02`) e os **5 Diagramas UML** ([diagrams/README.md](../diagrams/README.md)).

---

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 23/11/2026 | 1.0 | Criação da Matriz de Rastreabilidade e Revisão de Consistência entre Requisitos e Diagramas UML após validação da entrevista com Marcelo Ponte (DRI Unifor) | Ana Luíza Dos Santos Souza (Grupo 9) |

---

## 1. Metodologia de Revisão de Consistência

A revisão de consistência foi conduzida em quatro dimensões complementares:
1. **Consistência Funcional (Requisitos × Casos de Uso):** Verificação de que todo Requisito Funcional (`RF-01` a `RF-12`) e toda User Story (`US-01` a `US-11`) possuem cobertura nos fluxos principais ou alternativos dos Casos de Uso e representação no **Diagrama de Casos de Uso** ([diagrama-casos-de-uso.svg](../diagrams/diagrama-casos-de-uso.svg));
2. **Consistência Estrutural (Requisitos e Regras × Diagrama de Classes):** Verificação de que todas as entidades, atributos, cardinalidades e estados exigidos pelas Regras de Negócio (`RN-01` a `RN-09`) estão modelados no **Diagrama de Classes de Domínio** ([diagrama-classes.mmd](../diagrams/diagrama-classes.mmd));
3. **Consistência Comportamental (Fluxo CDU-01 × Diagrama de Sequência):** Verificação de que as mensagens trocadas entre Atores, Front-end, Serviço de Autenticação (`AT-06`), API de Conteúdo, Serviço Bilíngue (`i18n`) e Banco de Dados no **Diagrama de Sequência** ([diagrama-sequencia.mmd](../diagrams/diagrama-sequencia.mmd)) correspondem passo a passo ao fluxo principal do [CDU-01](Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-01-Consultar-Guias-Mobilidade-Dupla-Titulacao.md);
4. **Consistência Arquitetural (RNFs × Diagramas de Componentes e Implantação):** Verificação de que os Requisitos Não Funcionais de segurança (`Unifor Online`, `HTTPS/TLS`, `RBAC`, `LGPD`), desempenho e usabilidade estão suportados pelos módulos dos **Diagramas de Componentes e Implantação** ([diagrama-componentes.mmd](../diagrams/diagrama-componentes.mmd) e [diagrama-implantacao.mmd](../diagrams/diagrama-implantacao.mmd)).

---

## 2. Matriz de Rastreabilidade e Alinhamento (Requisitos ↔ Regras ↔ UML)

| RF | User Story | Regras de Negócio | RNFs Associados | Caso de Uso (UML) | Classes de Domínio (UML) | Mensagens no Diagrama de Sequência | Componente Arquitetural (UML) | Status de Consistência |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **RF-01** (Catálogo de Intercâmbio e Dupla Titulação) | `US-01` | `RN-01`, `RN-02`, `RN-06`, `RN-07`, `RN-09` | `RNF-01`, `RNF-12`, `RNF-16` | `CDU-01` (*Consultar programas e dupla titulação*) | `InstituicaoParceira`, `ProgramaMobilidade`, `CursoUnifor` | Passos `4` a `11` (`GET /api/v1/programas`) | `Comp_Catalogo`, `DB_Relacional` | **Consistente (Validado v1.1)** |
| **RF-02** (Busca Global e Filtros Combinados) | `US-02` | `RN-06` | `RNF-02`, `RNF-19` | `CDU-01`, `CDU-08` | `ProgramaMobilidade`, `CursoUnifor`, `InstituicaoParceira` | Passo `5` (`?curso=ENG&modalidade=DUPLA_TITULACAO`) | `Comp_Busca`, `Comp_Catalogo` | **Consistente (Validado v1.1)** |
| **RF-03** (Guias e Checklist de Vistos) | `US-03` | `RN-02`, `RN-04` | `RNF-19` | `CDU-01`, `CDU-03` (*Consultar guias*) | `GuiaInformativo`, `ItemChecklistDocumento` | Passos `12` a `17` (`GET /guias-vinculados`) | `Comp_Guias`, `Storage_Anexos` | **Consistente (Validado v1.1)** |
| **RF-04** (Linhas Gerais de Aproveitamento de Disciplinas) | `US-04` | `RN-05` | `RNF-18`, `RNF-19` | `CDU-01`, `CDU-05` (*Consultar guias*) | `GuiaInformativo` (`exigeDisclaimerLegal`) | Passos `13` a `17` (retorno de linhas gerais: carga horária e % conteúdo) | `Comp_Guias` | **Consistente (Validado v1.1)** |
| **RF-05** (Custos via Agendamento Presencial e Autonomia de Moradia) | `US-05` | `RN-02`, `RN-04` | `RNF-18` | `CDU-01`, `CDU-04`, `CDU-06` (`<<extend>>`) | `OrientacaoCustosHospedagem` (`taxasGeraisUnifor`, `orientacaoAutonomiaMoradia`, `exigeAgendamentoPresencialDRI`), `InstituicaoParceira` (`possuiResidenciaUniversitaria`) | Passos `14` a `17` (orientação geral + botão de Agendamento Presencial DRI) | `Comp_Guias`, `Comp_Atendimento` | **Consistente (Validado v1.1)** |
| **RF-06** (Serviços da DRI, Equipe e Apoio Docente) | `US-06` | `RN-01` | `RNF-19` | `CDU-01`, `CDU-05` | `GuiaInformativo`, `GestorDRI` | Passos `12` a `17` | `Comp_Guias` | **Consistente (Validado v1.1)** |
| **RF-07** (Trilhas por Perfil em Abas Ocultas) | `US-07` | `RN-09` | `RNF-18`, `RNF-19` | `CDU-01` (*Realizar login Unifor Online*) | `GuiaInformativo` (`publicoAlvo: PerfilPublico`) | Passos `1` a `4` e `17` | `UI_Restrita`, `Auth_Unifor` | **Consistente (Validado v1.1)** |
| **RF-08** (Agendamento Presencial DRI e Solicitação com Protocolo) | `US-08` | `RN-04`, `RN-07`, `RN-08` | `RNF-15`, `RNF-16`, `RNF-17` | `CDU-06` (`<<extend>>` de `CDU-04`/`CDU-05`), `CDU-07` | `SolicitacaoOrientacao` (`protocolo`, `agendamentoPresencialCustos`, `consentimentoLGPD`), `GestorDRI` | Passo `17` (acionamento de agendamento presencial) | `Comp_Atendimento`, `Smtp_Email` | **Consistente (Validado v1.1)** |
| **RF-09** (Alternância Bilíngue `PT-BR` e `EN`) | `US-09` | `RN-03` | `RNF-03`, `RNF-08`, `RNF-20` | `CDU-08` (*Alternar idioma PT / EN*) | `ConteudoTraduzido` (`1..2` traduções por `GuiaInformativo` e `ProgramaMobilidade`) | Passos `4`, `8`, `9` (`Serviço Bilíngue PT-BR / EN`) | `Mod_A11y`, `Comp_Catalogo`, `Comp_Guias` | **Consistente (Validado v1.1)** |
| **RF-10** (Governança Editorial: Diretora DRI + Marketing Unifor) | `US-10` | `RN-01`, `RN-02`, `RN-03`, `RN-07` | `RNF-12`, `RNF-13`, `RNF-16`, `RNF-23`, `RNF-24` | `CDU-02` (*Gerenciar, aprovar DRI e publicar conteúdos*) | `GestorDRI`, `RevisorMarketing`, `GuiaInformativo` (`aprovadoDiretoriaDRI`, `revisadoMarketingUnifor`), `LogGovernanca` (`verificacaoBloqueioLGPD`) | Passo `6` (`aprovadoDiretoriaDRI + revisadoMarketing`) | `UI_Admin`, `Comp_Governanca`, `Auth_Unifor` | **Consistente (Validado v1.1)** |
| **RF-11** (Acessibilidade Visual WCAG 2.1 AA) | `US-11` | — | `RNF-21`, `RNF-22` | `CDU-08` (*Alternar idioma e acessibilidade*) | — (Camada de Apresentação) | Passo `1` (`Interface Web`) | `Mod_A11y`, `UI_Restrita` | **Consistente (Validado v1.1)** |
| **RF-12** (Perguntas Frequentes — FAQ) | `US-06` | `RN-01`, `RN-02` | `RNF-18`, `RNF-19` | `CDU-05`, `CDU-01` | `GuiaInformativo` (`categoria: FAQ`) | Passos `12` a `17` | `Comp_Atendimento`, `Comp_Guias` | **Consistente (Validado v1.1)** |

---

## 3. Auditoria de Alinhamento por Diagrama UML (Pós-Entrevista DRI)

### 3.1. Diagramas de Casos de Uso (`diagrama-casos-de-uso.svg`, `cdu-01-diagrama.svg`, `cdu-02-diagrama.svg`)
- **Alinhamento de Atores:** Todos os atores identificados no [Documento de Visão da Demanda](Elicitacao/VisaoDemanda.md) e no [Catálogo de Stakeholders](Elicitacao/Stakeholders.md) estão representados nos diagramas de casos de uso:
  - Atores primários de consulta à esquerda: `Estudante Unifor (Outgoing)`, `Estudante Internacional (Incoming)` e `Docente / Coordenador`;
  - Atores de governança e serviços externos à direita: `<<service>> Autenticação Unifor Online` (`AT-06`), `Equipe e Diretora da DRI` (`AT-04`), `Departamento de Marketing` (`AT-07`) e `<<service>> Notificação por E-mail`.
- **Alinhamento de Relações UML:**
  - A consulta de guias vinculados (`Consultar guias`) relaciona-se via `<<include>>` com a consulta de programas (`CDU-01`);
  - O caso de uso `Agendar atendimento presencial (custos DRI)` relaciona-se via `<<extend>>` com a consulta de guias, refletindo fielmente o Ponto de Extensão `PE1` do [CDU-01](Especifica%C3%A7%C3%A3o%20de%20Casos%20de%20Uso/CDU-01-Consultar-Guias-Mobilidade-Dupla-Titulacao.md) e a regra `RN-04` validada por Marcelo Ponte;
  - A gestão e publicação de conteúdos (`CDU-02`) exige `<<include>>` com `Realizar login (Unifor Online)` e envolve tanto a `Diretora da DRI` quanto o `Departamento de Marketing` (`RN-01`).

### 3.2. Diagrama de Classes de Domínio (`diagrama-classes.mmd`)
- **Substituição de Tabelas de Custo por Orientação e Agendamento Presencial (`RN-04`):** A antiga classe `EstimativaCustoDestino` (que continha valores em moeda estrangeira) foi substituída na versão `1.1` pela classe `OrientacaoCustosHospedagem` (`taxasGeraisUnifor`, `orientacaoAutonomiaMoradia`, `exigeAgendamentoPresencialDRI`), e a classe `SolicitacaoOrientacao` recebeu o atributo booleano `agendamentoPresencialCustos`, alinhando o modelo de domínio à resposta de Marcelo Ponte (`PQ-03`).
- **Cardinalidade Bilíngue (`RN-03`):** A composição entre `GuiaInformativo` / `ProgramaMobilidade` e `ConteudoTraduzido` foi atualizada de `1..3 (PT/EN/ES)` para **`1..2 (PT-BR e EN)`**, em total conformidade com `RF-09`, `RNF-20` e `RN-03`.
- **Dupla Validação Editorial e Bloqueio LGPD (`RN-01` e `RN-07`):** Foi adicionada a classe `RevisorMarketing` (`AT-07`), os atributos `aprovadoDiretoriaDRI: Boolean` e `revisadoMarketingUnifor: Boolean` em `GuiaInformativo`, e o atributo `verificacaoBloqueioLGPD: Boolean` em `LogGovernanca`.

### 3.3. Diagrama de Sequência (`diagrama-sequencia.mmd`)
- **Verificação de Sessão Autenticada (`RN-09`):** Os passos `2` e `3` do diagrama de sequência modelam explicitamente a validação do token institucional junto ao participante `SSO (AT-06: Autenticação Unifor Online)` antes de exibir os dados do portal.
- **Filtro de Governança (`RN-01`):** O passo `6` consulta apenas registros com `aprovadoDiretoriaDRI + revisadoMarketing`.
- **Serviço Bilíngue (`RN-03`) e Diretrizes de Aproveitamento/Custos (`RN-04`, `RN-05`):** Os passos `8` e `9` verificam a tradução em `PT-BR` ou `EN`, e o passo `17` retorna ao usuário as linhas gerais de aproveitamento (carga horária e percentual de conteúdo), a autonomia de moradia e o acionamento do agendamento presencial na DRI.

### 3.4. Diagramas de Componentes e Implantação (`diagrama-componentes.mmd` e `diagrama-implantacao.mmd`)
- **Alinhamento com `RN-09` e `RNF-12`:** Ambos os componentiadores (`UI_Restrita` e `UI_Admin`) conectam-se ao sistema externo `Auth_Unifor (Autenticação Institucional SSO / Unifor Online — RN-09)` via protocolo `OAuth2 / OIDC`.
- **Alinhamento com `RNF-15` e `RNF-18`:** Toda a comunicação externa ocorre sob `HTTPS (TLS 1.2+)` na porta `443`, passando por `CDN / WAF`, e a camada de apresentação separa o módulo de portal restrito em abas (`UI_Restrita`), o módulo de acessibilidade e seletor bilíngue (`Mod_A11y`) e o painel de governança DRI + Marketing (`UI_Admin`).

---

## 4. Checklist de Verificação de Consistência (P2)

- [x] Todos os 12 Requisitos Funcionais (`RF-01` a `RF-12`) estão mapeados em Casos de Uso, Classes de Domínio e Componentes.
- [x] Todas as 9 Regras de Negócio (`RN-01` a `RN-09`) possuem representação explícita nos fluxos dos Casos de Uso e nos atributos/relacionamentos do Diagrama de Classes.
- [x] As 6 decisões validadas na entrevista com **Marcelo Ponte (Supervisor da DRI Unifor)** foram propagadas sem divergências para o SRS, Backlog, Casos de Uso, Diagramas UML e Protótipo.
- [x] Não existem classes órfãs, atores sem caso de uso associado ou requisitos sem critério de aceitação verificável.
