# Especificação de Requisitos Não Funcionais — Portal de Internacionalização

> Documento elaborado conforme o template oficial para registrar os Requisitos Não Funcionais (RNF) do **Portal de Internacionalização da Unifor (`requisitos-20262-grupo9`)**, atualizado após entrevista oficial com **Marcelo Ponte (Supervisor de Apoio Docente — DRI Unifor)**.

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 29/10/2026 | 1.0 | Especificação inicial dos Requisitos Não Funcionais | Ana Luíza Dos Santos Souza (Grupo 9) |
| 23/11/2026 | 1.1 | Atualização pós-entrevista com Marcelo Ponte (DRI): restrição de acesso por login institucional, suporte bilíngue (Português e Inglês), proteção rigorosa da LGPD contra exposição de dados de alunos e governança DRI + Marketing | Ana Luíza Dos Santos Souza (Grupo 9) |

---

## 1. Requisitos de Produto

### 1.1. Eficiência de Desempenho

#### 1.1.1. Comportamento temporal
- **RNF-01 — Tempo de carregamento de abas e guias:** As abas do portal (Perfis, Convênios, Guias Práticos, Apoio Docente e Atendimento) devem carregar seu conteúdo principal em no máximo **2,5 segundos** após a autenticação institucional.
- **RNF-02 — Tempo de resposta de busca e filtros:** A busca rápida e a filtragem do catálogo de universidades parceiras (`RF-01`, `RF-02`) devem retornar os resultados em até **1,5 segundo** para 95% das consultas.

#### 1.1.2. Capacidade
- **RNF-03 — Usuários simultâneos autenticados:** O portal deve suportar pelo menos **500 usuários autenticados simultâneos** (alunos, docentes e colaboradores da Unifor) em períodos de abertura de editais sem degradação superior a 20% no tempo de resposta.

#### 1.1.3. Uso de recursos
- **RNF-04 — Otimização de ativos visuais:** Imagens institucionais e documentos anexos devem ser comprimidos para que o carregamento inicial da aplicação não ultrapasse **2 MB**.

---

### 1.2. Flexibilidade (Portabilidade)

#### 1.2.1. Escalabilidade
- **RNF-05 — Expansão de convênios:** A estrutura de dados deve permitir a inclusão de novas universidades parceiras e acordos de dupla titulação sem alteração de código-fonte.

#### 1.2.2. Adaptabilidade (Responsividade)
- **RNF-06 — Layout responsivo multiplataforma:** Todas as abas do portal devem adaptar-se automaticamente a telas mobile (`360px+`), tablets (`768px+`) e desktops (`1280px+`).

#### 1.2.3. Instalabilidade
- Não se aplica ao usuário final (aplicação web institucional acessível via navegador).

#### 1.2.4. Substituibilidade
- Não se aplica nesta fase do projeto.

---

### 1.3. Confiabilidade

#### 1.3.1. Maturidade
- **RNF-07 — Tratamento amigável de exceções:** O sistema não deve exibir mensagens técnicas de erro ou detalhes de banco de dados ao usuário final.

#### 1.3.2. Disponibilidade
- **RNF-08 — Disponibilidade contínua (24/7):** O portal deve manter disponibilidade mínima de **99,5%** ao mês para atender alunos e docentes em trânsito internacional.

#### 1.3.3. Tolerância a falhas
- **RNF-09 — Fallback de idioma (PT-BR / EN):** Caso um conteúdo específico ainda não possua tradução homologada em Inglês (`EN`), o sistema deve exibir o texto em Português (`PT-BR`) com aviso informativo (`RN-03`).

#### 1.3.4. Recuperabilidade
- **RNF-10 — Backup e versionamento editorial:** O banco de dados de conteúdos homologados pela DRI e pelo Marketing deve possuir backup diário automatizado com tempo de recuperação (*RTO*) de até **4 horas**.

---

### 1.4. Segurança

#### 1.4.1. Confidencialidade e Restrição de Acesso
- **RNF-11 — Comunicação criptografada:** Todo o tráfego de autenticação e navegação no portal deve ocorrer exclusivamente sob protocolo **HTTPS (TLS 1.2 ou superior)**.
- **RNF-12 — Acesso restrito à comunidade interna e controle RBAC:** Em conformidade com a definição da DRI (`RN-09`), o portal **não deve permitir acesso público anônimo**. O sistema deve validar os seguintes perfis de acesso:
  1. **Comunidade Acadêmica Autenticada (`AT-01`, `AT-02`, `AT-03`, `AT-05`):** alunos, professores, funcionários e coordenadores autenticados via `Unifor Online` possuem acesso de leitura aos guias e permissão para agendar atendimento presencial;
  2. **Equipe e Diretoria da DRI (`AT-04`):** permissão para redigir conteúdos, aprovar sob o crivo da Diretora da DRI e gerenciar agendamentos;
  3. **Departamento de Marketing (`AT-07`):** permissão para revisar, corrigir e autorizar a publicação oficial dos conteúdos aprovados pela Diretora da DRI (`RN-01`).

#### 1.4.2. Integridade e Não Repúdio
- **RNF-13 — Log de auditoria da dupla aprovação (DRI + Marketing):** Toda submissão, aprovação pela Diretora da DRI e publicação pelo Departamento de Marketing deve registrar log de auditoria imutável contendo matrícula do responsável, data/hora e versão publicada.

#### 1.4.3. Autenticidade (Autenticação Institucional)
- **RNF-14 — Integração com Login Institucional (Unifor Online):** O portal deve autenticar os usuários por meio do serviço de identidade institucional da Unifor (`AT-06`), encerrando sessões inativas após **30 minutos**.

#### 1.4.4. Resistência
- **RNF-15 — Proteção contra injeção e ataques web:** Todos os campos de busca e formulários de agendamento devem sanitizar entradas contra *XSS*, *CSRF* e *SQL Injection*.

---

### 1.5. Privacidade (Conformidade Estrita com a LGPD)

#### 1.5.1. Licitude e Proibição de Exposição de Dados Sensíveis
- **RNF-16 — Bloqueio absoluto de divulgação pública de dados de alunos (LGPD):** Por força da **Lei nº 13.709/2018 (LGPD)** e determinação expressa da DRI (`RN-07`), o sistema **jamais deve exibir ou divulgar publicamente dados pessoais ou sensíveis de estudantes (tais como nomes de alunos, idades, nacionalidades, documentos ou contatos)** em nenhuma página, listagem ou relatório público.

#### 1.5.2. Finalidade, Necessidade e Tratamento
- **RNF-17 — Minimização de dados no agendamento presencial:** No formulário de agendamento presencial ou solicitação de orientação à DRI (`RF-08`), o sistema deve utilizar os dados básicos do usuário autenticado estritamente para fins de atendimento institucional pela DRI, mediante aceite expresso do termo de privacidade.

---

### 1.6. Capacidade de Interação (UX, Organização em Abas, Acessibilidade e Bilíngue)

#### 1.6.1. Organização da Informação por Abas Ocultas
- **RNF-18 — Navegação limpa por abas independentes:** Para evitar sobrecarga visual e rolagem excessiva, o portal deve exibir na tela **apenas o conteúdo da aba e do botão atualmente selecionados pelo usuário**, mantendo as demais abas e sub-painéis ocultos até serem acionados.

#### 1.6.2. Facilidade de aprendizado e Operabilidade
- **RNF-19 — Regra dos 3 cliques:** Qualquer convênio, guia prático ou formulário de agendamento presencial na DRI deve ser alcançado em no máximo **3 cliques** após o login.

#### 1.6.3. Suporte Bilíngue (Português e Inglês)
- **RNF-20 — Interface bilíngue (`PT-BR` e `EN`):** Conforme validado na entrevista com a DRI (`PQ-01`), o portal deve suportar **Português (`pt-BR`) e Inglês (`en`)**, permitindo alternância imediata na barra de navegação da DRI.

#### 1.6.4. Inclusividade e Acessibilidade Digital
- **RNF-21 — Conformidade com WCAG 2.1 Nível AA:** O portal deve cumprir os critérios **WCAG 2.1 Nível AA**, oferecendo controles de tamanho de fonte (`A-`, `A`, `A+`), modo de **Alto Contraste**, navegação via teclado e rótulos semânticos compatíveis com leitores de tela.

---

### 1.7. Manutenibilidade

- **RNF-22 — Gestão editorial via painel de governança:** A atualização de textos, convênios e linhas gerais deve ser realizada via painel administrativo (fluxo DRI + Marketing) sem necessidade de alteração no código-fonte.

---

### 1.8. Compatibilidade

- **RNF-23 — Compatibilidade entre navegadores (*Cross-Browser*):** O portal deve operar nas duas últimas versões estáveis dos navegadores **Google Chrome, Mozilla Firefox, Microsoft Edge e Apple Safari**.

---

### 1.9. Segurança Operacional (*Safety*)

- Não se aplica.

---

### 1.10. Adequação Funcional

- **RNF-24 — Rastreabilidade de aprovação DRI + Marketing:** Todo guia publicado deve exibir a data da última revisão e a chancela de governança institucional (`RN-01`, `RN-02`).

---

## 2. Requisitos Externos

### 2.1. Ético
- **RNF-25 — Imparcialidade quanto à hospedagem:** Em conformidade com a entrevista da DRI (`RN-04`), o sistema não deve veicular anúncios comerciais nem recomendar locais específicos de hospedagem privada.

### 2.2. Regulatório e Legislativo
- **RNF-26 — Conformidade com a LGPD e normas acadêmicas da Unifor:** O sistema deve operar em estrita observância à Lei nº 13.709/2018 (LGPD) e aos critérios acadêmicos da Unifor sobre equivalência por carga horária e percentual de conteúdo.

---

## 3. Requisitos Organizacionais

### 3.1. Ambientais e Operacionais
- **RNF-27 — Identidade visual oficial da Unifor e governança do Marketing:** O portal deve seguir rigorosamente a identidade visual oficial da Universidade de Fortaleza (paleta azul institucional `#0044FF` / `#1539BF`, tipografia limpa e barra-cápsula da DRI), sob supervisão do Departamento de Marketing da Unifor.

### 3.2. Desenvolvimento
- **RNF-28 — Padronização e versionamento no GitHub:** Toda a documentação de requisitos, modelos UML e protótipos deve ser mantida versionada no repositório `requisitos-20262-grupo9`.

---

## 4. Checklist de Validação do Artefato (RNF)

### 4.1. Estrutura e escopo
- [x] O documento possui histórico de versões atualizado pós-entrevista.
- [x] O escopo restrito por login e bilíngue (`PT/EN`) está claro no documento.
- [x] Há requisitos registrados nas seções aplicáveis (produto, externos e organizacionais).
- [x] Requisitos não aplicáveis estão explicitamente marcados como "Não se aplica".

### 4.2. Qualidade dos requisitos
- [x] Cada requisito está escrito de forma objetiva e verificável.
- [x] Cada requisito possui critério mensurável ou evidência verificável.
- [x] Não há requisito ambíguo.
- [x] Requisitos duplicados ou conflitantes foram eliminados.

### 4.3. Conformidade e rastreabilidade
- [x] A proibição estrita de divulgação de dados pessoais/sensíveis de alunos (LGPD) foi registrada (`RNF-16`).
- [x] A restrição de acesso por autenticação institucional e o papel do Marketing foram contemplados (`RNF-12`, `RNF-13`, `RNF-27`).
- [x] Os requisitos estão alinhados com a Visão da Demanda v1.1, Glossário, Regras de Negócio e Casos de Uso.

### 4.4. Prontidão para uso
- [x] Os requisitos estão refletidos no protótipo navegável ([index.html](../../index.html)).
- [x] Documento pronto para entrega final.
