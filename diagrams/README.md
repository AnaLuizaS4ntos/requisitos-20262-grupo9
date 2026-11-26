# Modelagem UML — Portal de Internacionalização (`requisitos-20262-grupo9`)

Esta pasta reúne todos os diagramas UML do **Projeto 4 — Portal de Internacionalização**, atualizados para a **versão 1.1** após validação em entrevista com **Marcelo Ponte** (*Supervisor de Apoio Docente da DRI Unifor*), cobrindo tanto os entregáveis da **Atividade 1 (P1)** quanto todas as issues de modelagem da **Milestone M1 (`[US] Criar diagrama de casos de uso`, `[US] Criar diagrama de classes`, `[US] Criar diagrama de sequência`, Componentes e Implantação)**.

---

## 1. Diagramas de Casos de Uso (Estilo UML Clássico Preto e Branco)

> Diagramas UML no padrão clássico monocromático (linhas pretas em fundo branco, sem sombras), com atores em formato de bonecos de palito (*stick figures*), fronteira do sistema retangular, elipses empilhadas verticalmente e relações `<<include>>` e `<<extend>>`.
> - **Diagrama Geral de Casos de Uso (SVG):** [diagrama-casos-de-uso.svg](diagrama-casos-de-uso.svg)
> - **Diagrama do Caso de Uso CDU-01 (SVG):** [cdu-01-diagrama.svg](cdu-01-diagrama.svg)
> - **Diagrama do Caso de Uso CDU-02 (SVG):** [cdu-02-diagrama.svg](cdu-02-diagrama.svg)
> - **Código-fonte PlantUML:** [diagrama-casos-de-uso.puml](diagrama-casos-de-uso.puml)

### 1.1. Visão Geral — Portal de Internacionalização Unifor

![Diagrama de Casos de Uso — Portal de Internacionalização](diagrama-casos-de-uso.svg)

### 1.2. Diagrama de Caso de Uso — CDU-01 (Consulta de Programas, Guias e Agendamento DRI)

![Diagrama CDU-01 — Consulta de Programas e Guias](cdu-01-diagrama.svg)

### 1.3. Diagrama de Caso de Uso — CDU-02 (Governança Editorial DRI e Marketing Unifor)

![Diagrama CDU-02 — Governança Editorial DRI e Marketing](cdu-02-diagrama.svg)

---

## 2. Diagrama de Classes de Domínio

> Arquivo fonte: [diagrama-classes.mmd](diagrama-classes.mmd)

```mermaid
classDiagram
    class InstituicaoParceira {
        +UUID id
        +String nome
        +String pais
        +String cidade
        +String siteOficial
        +Boolean convenioAtivo
        +Boolean possuiResidenciaUniversitaria
    }

    class ProgramaMobilidade {
        +UUID id
        +String titulo
        +TipoMobilidade modalidade
        +NivelIdioma idiomaExigido
        +String duracaoSemestres
        +String preRequisitos
        +StatusPublicacao status
        +Date dataUltimaRevisao
    }

    class CursoUnifor {
        +UUID id
        +String codigoCurso
        +String nomeCurso
        +String centroAcademico
    }

    class GuiaInformativo {
        +UUID id
        +String slug
        +CategoriaGuia categoria
        +PerfilPublico publicoAlvo
        +Boolean exigeDisclaimerLegal
        +Boolean aprovadoDiretoriaDRI
        +Boolean revisadoMarketingUnifor
        +StatusPublicacao status
        +Date dataUltimaRevisao
        +Int versao
    }

    class ConteudoTraduzido {
        +UUID id
        +CodigoIdioma idioma
        +String tituloTraduzido
        +String resumo
        +String corpoMarkdown
        +Date dataTraducao
    }

    class ItemChecklistDocumento {
        +UUID id
        +String nomeDocumento
        +String descricaoOrientativa
        +Boolean obrigatorio
        +Int ordemExibicao
    }

    class OrientacaoCustosHospedagem {
        +UUID id
        +String taxasGeraisUnifor
        +String orientacaoAutonomiaMoradia
        +Boolean exigeAgendamentoPresencialDRI
        +Date dataUltimaRevisao
    }

    class SolicitacaoOrientacao {
        +UUID id
        +String protocolo
        +String matriculaOuIdFuncional
        +String nomeSolicitante
        +String emailInstitucional
        +PerfilPublico perfilSolicitante
        +CategoriaGuia temaAtendimento
        +Boolean agendamentoPresencialCustos
        +String mensagem
        +Boolean consentimentoLGPD
        +StatusAtendimento status
        +DateTime dataCriacao
    }

    class GestorDRI {
        +UUID id
        +String matricula
        +String nome
        +String emailInstitucional
        +String cargo
    }

    class RevisorMarketing {
        +UUID id
        +String matricula
        +String nome
        +String emailInstitucional
    }

    class LogGovernanca {
        +UUID id
        +String acaoRealizada
        +String etapaFluxoEditorial
        +Boolean verificacaoBloqueioLGPD
        +DateTime dataHora
        +String observacaoRevisao
    }

    InstituicaoParceira "1" --> "0..*" ProgramaMobilidade : oferece
    InstituicaoParceira "1" --> "0..1" OrientacaoCustosHospedagem : possui orientacao geral
    ProgramaMobilidade "0..*" -- "1..*" CursoUnifor : elegivel para
    GuiaInformativo "1" *-- "1..2" ConteudoTraduzido : traduzido em PT-BR e EN
    ProgramaMobilidade "1" *-- "1..2" ConteudoTraduzido : traduzido em PT-BR e EN
    GuiaInformativo "1" *-- "0..*" ItemChecklistDocumento : contem checklist
    GestorDRI "1" --> "0..*" GuiaInformativo : submete e aprova na DRI
    RevisorMarketing "1" --> "0..*" GuiaInformativo : revisa e publica no Marketing
    GestorDRI "1" --> "0..*" ProgramaMobilidade : gerencia
    GestorDRI "1" --> "0..*" SolicitacaoOrientacao : atende presencialmente
    GestorDRI "1" --> "0..*" LogGovernanca : gera auditoria
    RevisorMarketing "1" --> "0..*" LogGovernanca : registra publicacao
```

---

## 3. Diagrama de Sequência — Fluxo Principal (CDU-01: Consulta Autenticada de Programas e Guias)

> Arquivo fonte: [diagrama-sequencia.mmd](diagrama-sequencia.mmd)

```mermaid
sequenceDiagram
    autonumber
    actor Usuario as AT-01 / AT-02 / AT-03 (Aluno, Docente ou Gestor Unifor)
    participant SSO as AT-06 (Autenticação Unifor Online)
    participant UI as Interface Web (Portal DRI Restrito)
    participant API as API de Catálogo e Conteúdo
    participant I18N as Serviço Bilíngue (PT-BR / EN)
    participant DB as Banco de Dados (Portal DRI)

    Usuario->>UI: Acessa o Portal de Internacionalização
    UI->>SSO: Verifica sessão institucional autenticada (RN-09)
    SSO-->>UI: Token válido (Comunidade Interna Unifor)
    Usuario->>UI: Seleciona idioma (PT-BR ou EN) e filtra programas
    UI->>API: GET /api/v1/programas?curso=ENG&modalidade=DUPLA_TITULACAO&lang=pt-BR
    API->>DB: Consulta programas publicados (aprovadoDiretoriaDRI + revisadoMarketing)
    DB-->>API: Retorna lista de acordos e instituições parceiras
    API->>I18N: Verifica disponibilidade de tradução em PT-BR ou EN (RN-03)
    I18N-->>API: Retorna textos no idioma ou aplica fallback PT-BR com alerta
    API-->>UI: JSON com lista de programas, requisitos e metadados
    UI-->>Usuario: Exibe catálogo filtrado na aba ativa

    Usuario->>UI: Clica nos Guias Práticos (Vistos, Aproveitamento, Custos e Hospedagem)
    UI->>API: GET /api/v1/programas/{id}/guias-vinculados?lang=pt-BR
    API->>DB: Busca checklist de vistos, linhas gerais de aproveitamento e regras de custos/moradia
    DB-->>API: Retorna dados detalhados + dataUltimaRevisao (RN-02)
    API-->>UI: Payload completo + diretrizes oficiais (RN-04, RN-05)
    UI-->>Usuario: Exibe linhas gerais (carga horária e % conteúdo), autonomia de moradia e botão de Agendamento Presencial na DRI para custos
```

---

## 4. Diagrama de Componentes

> Arquivo fonte: [diagrama-componentes.mmd](diagrama-componentes.mmd)

```mermaid
flowchart TB
    subgraph CamadaApresentacao["Camada de Apresentação (Frontend Web Responsivo & Acessível)"]
        UI_Restrita["Portal Institucional Restrito (Guias em Abas, Catálogo, Busca, Agendamento DRI)"]
        UI_Admin["Painel de Governança DRI + Marketing Unifor (CMS Editorial)"]
        Mod_A11y["Módulo de Acessibilidade (WCAG 2.1 AA) & Seletor Bilíngue (PT-BR / EN)"]
    end

    subgraph CamadaAplicacao["Camada de Aplicação e Negócio (API Backend)"]
        Comp_Catalogo["Componente de Catálogo (Intercâmbio & Dupla Titulação)"]
        Comp_Guias["Componente de Guias (Vistos, Linhas Gerais de Aproveitamento, Custos e Moradia)"]
        Comp_Governanca["Componente de Governança (Crivo Diretora DRI + Revisão Marketing Unifor & LGPD)"]
        Comp_Atendimento["Componente de Agendamento Presencial DRI & Solicitações de Orientação"]
        Comp_Busca["Motor de Busca Unificada e Filtros"]
    end

    subgraph CamadaDados["Camada de Persistência"]
        DB_Relacional[("Banco de Dados Relacional (PostgreSQL)")]
        Storage_Anexos[("Repositório de Arquivos / PDFs (Modelos e Editais)")]
    end

    subgraph ServicosExternos["Sistemas Externos"]
        Auth_Unifor["Autenticação Institucional (SSO / Unifor Online — RN-09)"]
        Smtp_Email["Serviço de Notificação por E-mail"]
    end

    UI_Restrita --> Auth_Unifor
    UI_Restrita --> Mod_A11y
    UI_Restrita --> Comp_Catalogo
    UI_Restrita --> Comp_Guias
    UI_Restrita --> Comp_Atendimento
    UI_Restrita --> Comp_Busca

    UI_Admin --> Auth_Unifor
    UI_Admin --> Comp_Governanca
    UI_Admin --> Comp_Atendimento

    Comp_Governanca --> Auth_Unifor
    Comp_Atendimento --> Smtp_Email

    Comp_Catalogo --> DB_Relacional
    Comp_Guias --> DB_Relacional
    Comp_Guias --> Storage_Anexos
    Comp_Governanca --> DB_Relacional
    Comp_Atendimento --> DB_Relacional
    Comp_Busca --> DB_Relacional
```

---

## 5. Diagrama de Implantação

> Arquivo fonte: [diagrama-implantacao.mmd](diagrama-implantacao.mmd)

```mermaid
flowchart LR
    subgraph Cliente["Dispositivo do Usuário Autenticado (Estudante, Docente, Funcionário ou Gestor Unifor)"]
        Browser["Navegador Web (Desktop / Mobile) - HTTPS (TLS 1.2+)"]
    end

    subgraph InfraUnifor["Ambiente em Nuvem / Infraestrutura Institucional Unifor"]
        CDN["CDN / Reverse Proxy (WAF & Cache Estático)"]

        subgraph AppServer["Servidor de Aplicação (Container Docker)"]
            FrontendNode["Frontend Web Server (SPA / SSR)"]
            BackendAPI["API Backend Portal DRI"]
        end

        subgraph DataTier["Camada de Dados e Armazenamento"]
            PostgresDB[("Servidor de Banco de Dados PostgreSQL (Dados + Auditoria)")]
            ObjectStorage[("Object Storage (Documentos PDF e Imagens)")]
        end
    end

    subgraph Externos["Serviços Institucionais Externos"]
        SSOServer["Servidor de Autenticação Unifor Online (RN-09)"]
        MailServer["Gateway de E-mail Institucional"]
    end

    Browser -->|"HTTPS (443)"| CDN
    CDN --> FrontendNode
    CDN --> BackendAPI
    BackendAPI -->|"TCP/SSL (5432)"| PostgresDB
    BackendAPI -->|"HTTPS API"| ObjectStorage
    BackendAPI -->|"OAuth2 / OIDC"| SSOServer
    BackendAPI -->|"SMTP / TLS"| MailServer
```
