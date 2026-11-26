# Especificação de Requisitos Funcionais — Caso de Uso (CDU-02)

## Histórico de Versões

| Data | Versão | Descrição | Autor |
| --- | --- | --- | --- |
| 29/10/2026 | 1.0 | Especificação inicial do Caso de Uso CDU-02 | Ana Luíza Dos Santos Souza (Grupo 9) |
| 23/11/2026 | 1.1 | Atualização pós-entrevista com Marcelo Ponte (DRI Unifor): inclusão do fluxo de dupla aprovação (crivo da Diretora da DRI + revisão e publicação pelo Departamento de Marketing da Unifor), escopo bilíngue PT/EN e bloqueio de exposição de dados pessoais de alunos (LGPD) | Ana Luíza Dos Santos Souza (Grupo 9) |

---

## 1. Nome do Caso de Uso

**CDU-02 — Gerenciar, Aprovar e Publicar Conteúdos do Portal (Governança DRI e Marketing Unifor)**

## 2. Objetivo

Permitir que a equipe da Diretoria de Relações Internacionais (DRI) elabore e atualize conteúdos técnicos em Português (`PT-BR`) e Inglês (`EN`), submetendo-os obrigatoriamente ao **crivo da Diretora da DRI** e à **revisão, correção e publicação final pelo Departamento de Marketing da Unifor** (`RN-01`), garantindo também que nenhum dado pessoal ou sensível de aluno seja divulgado (`RN-07`).

## 3. Tipo de Caso de Uso

Concreto.

## 4. Atores

### 4.1. Primário
- `AT-04` — Equipe e Diretoria da DRI (Elaborador Técnico / Diretora da DRI — Profa. Gina Pompeu)
- `AT-07` — Revisor do Departamento de Marketing da Unifor

### 4.2. Secundário
- `AT-06` — Sistema de Autenticação Institucional (Unifor Online)

### 4.3. Diagrama do Caso de Uso (CDU-02)

![Diagrama de Caso de Uso — CDU-02](../../diagrams/cdu-02-diagrama.svg)

## 5. Precondições

- Os atores `AT-04` e `AT-07` devem estar autenticados no sistema institucional (`AT-06`) com seus respectivos perfis de permissão (`RNF-12`, `RNF-14`).

## 6. Fluxo Principal

### P1. Acessar o Painel de Governança Editorial
O gestor da DRI (`AT-04`) ou revisor do Marketing (`AT-07`) acessa o **Painel de Governança Editorial (CDU-02)**. O sistema exibe a lista de conteúdos do portal com seus status no fluxo institucional:
- **Em Rascunho (Equipe DRI)**;
- **Aguardando Crivo da Diretora da DRI**;
- **Aprovado pela Diretora DRI — Aguardando Revisão do Marketing**;
- **Revisado e Publicado pelo Marketing Unifor**;
- **Revisão Semestral Pendente (> 180 dias — `RN-02`)**.

### P2. Elaborar ou atualizar conteúdo técnico (Equipe DRI)
O membro da equipe da DRI seleciona um conteúdo ou cria um novo registro, preenchendo as informações em **Português (`PT-BR`) e Inglês (`EN`)** (`RN-03`) e verificando a conformidade com a LGPD (ausência de nomes, idades ou nacionalidades de alunos — `RN-07`), e encaminha o registro para o **Crivo da Diretora da DRI**.

### P3. Aprovar conteúdo sob o crivo da Diretora da DRI
A Diretora da DRI (`AT-04`) revisa a exatidão técnica e acadêmica do conteúdo (regras de convênio, dupla titulação, linhas gerais de aproveitamento ou orientações de visto) e aciona **"Aprovar pela Diretoria DRI e Enviar ao Marketing"** (`RN-01`).

### P4. Revisar, corrigir e publicar conteúdo pelo Departamento de Marketing
O Revisor do Departamento de Marketing da Unifor (`AT-07`) recebe o conteúdo aprovado pela Diretora da DRI, realiza a revisão textual, correção de comunicação e validação da identidade visual da Unifor e aciona **"Homologar e Publicar no Portal"** (`RN-01`).

### P5. Publicar conteúdo com registro de auditoria
O sistema altera o status do conteúdo para **Publicado**, atualiza a data da última revisão (`RN-02`), grava o log de auditoria com os identificadores da aprovação da Diretoria da DRI e do Marketing (`RNF-13`) e disponibiliza o conteúdo para os usuários autenticados do portal.

## 7. Fluxos Alternativos

### A1. Diretora da DRI ou Marketing solicita ajustes antes da publicação (nos passos P3 ou P4)
- **A1.1.** Caso a Diretora da DRI ou o Departamento de Marketing identifique necessidade de correção textual ou técnica, aciona **"Solicitar Ajuste"** registrando o parecer.
- **A1.2.** O sistema retorna o status do documento para **Em Rascunho (Ajuste Solicitado)**, mantendo a versão anterior publicada até que a correção seja concluída.

### A2. Gerenciar solicitações de agendamento presencial para orientação de custos (no passo P1)
- **A2.1.** O membro da equipe da DRI (`AT-04`) seleciona a visualização de **Agendamentos Presenciais Recebidos (`RF-08`, `RF-12`)**.
- **A2.2.** O sistema lista as solicitações enviadas pelos estudantes autenticados (para tratativa presencial de custos ou dúvidas de mobilidade) e permite confirmar o atendimento (`RN-04`, `RN-08`).

## 8. Fluxos de Exceção

### E1. Tentativa de publicação com dados pessoais/sensíveis ou sem aprovação das duas instâncias (nos passos P2 a P5)
- **E1.1.** O sistema bloqueia qualquer tentativa de publicação direta que não tenha passado pelo crivo da Diretora da DRI **e** pela liberação do Departamento de Marketing (`RN-01`), bem como exibe alerta impeditivo de conformidade caso o operador tente inserir listagens públicas com dados pessoais/sensíveis de estudantes (`RN-07`, `RNF-16`).

## 9. Pós-condições

- O conteúdo revisado pelo Marketing e aprovado pela Diretora da DRI fica disponível apenas para a comunidade autenticada da Unifor, com log de auditoria registrado.

## 10. Requisitos Não Funcionais Específicos

- **RNF-12 / RNF-13:** Controle de acesso baseado em papéis (Equipe DRI, Diretora DRI e Marketing Unifor) e log de auditoria da dupla aprovação.
- **RNF-16:** Proteção rigorosa da LGPD contra exposição de dados de alunos.

## 11. Ponto de Extensão

Não se aplica.

## 12. Frequência de Utilização

Média (atualizações de convênios/guias e acompanhamento diário de agendamentos presenciais).

## 13. Interface Visual

### IV2. Painel de Governança Editorial DRI + Marketing ([index.html](../../index.html))
- **Elementos implementados:** Tabela de controle editorial exibindo o fluxo de aprovação (`Crivo Diretora DRI` + `Revisão Marketing Unifor`), idiomas `PT-BR · EN`, alerta de revisão semestral (`> 180 dias`) e aviso de bloqueio LGPD.

## 14. Observações

- Reflete fielmente a governança real relatada por **Marcelo Ponte (Supervisor da DRI Unifor)**: *"Caso tivesse o Portal, teria que passar pelo crivo da diretora da DRI. Contudo, ressalto que o marketing concentra, corrige e é responsável por toda a comunicação da Unifor."*

## 15. Referências

- [Visão da Demanda v1.1](../Elicitacao/VisaoDemanda.md) — Funcionalidades `F-09`, `F-10`
- [Roteiro e Registro de Entrevistas v1.1](../Elicitacao/RoteiroEntrevistas.md)
- [Regras de Negócio v1.1](../Especifica%C3%A7%C3%A3o%20de%20Regra%20de%20Negocio/RegrasDeNegocio.md) — `RN-01`, `RN-02`, `RN-03`, `RN-07`, `RN-08`

---

## 16. Checklist de Validação do Artefato (CDU)

### 16.1. Estrutura mínima e qualidade
- [x] Nome iniciado com verbo no infinitivo e objetivo alinhado à entrevista.
- [x] Atores `AT-04` (DRI), `AT-07` (Marketing Unifor) e `AT-06` (Autenticação) identificados.
- [x] Fluxo principal contempla o crivo da Diretora da DRI e a revisão/publicação do Marketing (`RN-01`).
- [x] Proteção de dados sensíveis de alunos (LGPD — `RN-07`) e gestão de agendamentos presenciais (`RN-04`) contempladas.
