# Modelagem do Banco de Dados — Dose Certa (TP1)

> **Instituição:** Universidade Federal do Cariri (UFCA) — Centro de Ciência e Tecnologia (CCT)  
> **Curso:** Bacharelado em Engenharia de Software | **Disciplina:** Banco de Dados  
> **Tema (nº 7 — Saúde – Uso de Medicamentos):** *"Como um sistema poderia reduzir problemas relacionados ao uso inadequado de medicamentos?"*  
> **Integrantes:** Caio Oliveira, Davi Henrique, Wanderson Francisco

---

## Sumário

1. [Especificação dos Requisitos e Modelo Conceitual](#1-especificação-dos-requisitos-e-modelo-conceitual)
   - [Minimundo](#minimundo)
   - [Requisitos Funcionais (RF) e Não Funcionais (RNF)](#requisitos-funcionais-rf-e-não-funcionais-rnf)
   - [Regras de Negócio (RN)](#regras-de-negócio-rn)
2. [Modelo Entidade-Relacionamento (MER)](#2-modelo-entidade-relacionamento-mer)
   - [Entidades, Atributos e Chaves](#entidades-atributos-e-chaves)
   - [Relacionamentos e Cardinalidades](#relacionamentos-e-cardinalidades)
   - [Restrições de Integridade e Regras de Domínio](#restrições-de-integridade-e-regras-de-domínio)
3. [Diagrama Entidade-Relacionamento (DER)](#3-diagrama-entidade-relacionamento-der)
4. [Esquema Relacional](#4-esquema-relacional)
   - [Tabelas, Colunas, Chaves e Restrições](#tabelas-colunas-chaves-e-restrições)
   - [Observações e Decisões de Mapeamento](#observações-e-decisões-de-mapeamento)
5. [Normalização](#5-normalização)
   - [Demonstração das Formas Normais (0FN → 1FN → 2FN → 3FN)](#demonstração-das-formas-normais-0fn--1fn--2fn--3fn)
   - [Dependências Funcionais (DFs)](#dependências-funcionais-dfs)
6. [Amostra Mínima de Dados](#6-amostra-mínima-de-dados)
7. [Consultas em Linguagem Natural](#7-consultas-em-linguagem-natural)

---

## 1. Especificação dos Requisitos e Modelo Conceitual

### Minimundo

O Dose Certa tem como objetivo auxiliar pacientes na organização e no acompanhamento de tratamentos medicamentosos, contribuindo para a prevenção de esquecimentos e do uso inadequado de medicamentos.

Cada paciente pode possuir vários tratamentos, compostos por uma ou mais prescrições. Uma prescrição pode conter diversos medicamentos, assim como um medicamento pode estar presente em diferentes prescrições. Para cada medicamento prescrito, são registradas informações sobre sua dosagem, frequência, horários e período de utilização.

O paciente pode acompanhar suas doses programadas, receber lembretes e registrar a utilização dos medicamentos, mantendo um histórico das administrações realizadas e das doses esquecidas. As alterações nas orientações recebidas devem preservar o histórico do tratamento.

Os usuários podem atuar como pacientes, cuidadores ou ambos. Um paciente pode autorizar diferentes cuidadores a acompanharem seus tratamentos, assim como um cuidador pode acompanhar vários pacientes, auxiliando na organização e no registro da utilização dos medicamentos.

O sistema possui caráter organizacional e informativo, não realizando diagnósticos, recomendações de medicamentos ou alterações nas orientações dos profissionais de saúde.

### Requisitos Funcionais (RF) e Não Funcionais (RNF)

#### Requisitos Funcionais (RF)

##### Gerenciamento de usuários e pacientes

| ID | Descrição |
| --- | --- |
| RF01 | Permitir o cadastro de usuários no sistema e o cadastro de pacientes com ou sem conta própria (com vínculo posterior de conta). |
| RF02 | Permitir que um usuário atue como paciente, cuidador ou ambos. |
| RF03 | Permitir que pacientes concedam e revoguem autorizações de acompanhamento aos cuidadores. |
| RF04 | Permitir que pacientes e cuidadores autorizados consultem os respectivos tratamentos, prescrições e orientações prescritas. |

##### Gerenciamento de medicamentos

| ID | Descrição |
| --- | --- |
| RF05 | Permitir o cadastro e a consulta de medicamentos em um catálogo compartilhado. |

##### Gerenciamento de tratamentos e prescrições

| ID | Descrição |
| --- | --- |
| RF06 | Permitir o registro de tratamentos de duração determinada ou indeterminada associados a um paciente. |
| RF07 | Permitir que pacientes e cuidadores autorizados registrem prescrições associadas aos tratamentos. |
| RF08 | Permitir a associação de múltiplos medicamentos a uma prescrição por meio de itens prescritos. |
| RF09 | Permitir o registro da dosagem, frequência, horários e período de utilização de cada medicamento prescrito. |
| RF10 | Permitir o registro de alterações nas orientações prescritas, preservando seu histórico e identificando o usuário responsável. |
| RF11 | Permitir o registro da interrupção e da conclusão dos tratamentos. |

##### Gerenciamento de doses

| ID | Descrição |
| --- | --- |
| RF12 | Gerar doses programadas com base nas orientações prescritas. |
| RF13 | Permitir a consulta às doses programadas. |
| RF14 | Permitir que pacientes e cuidadores autorizados registrem a administração das doses, incluindo administrações atrasadas, identificando a data, o horário real e o usuário responsável pelo registro. |
| RF15 | Identificar as doses esquecidas conforme o período de tolerância estabelecido pelo sistema. |
| RF16 | Atualizar ou cancelar doses futuras em decorrência de alterações nas orientações, interrupção ou conclusão dos tratamentos, preservando o histórico. |
| RF17 | Permitir a consulta ao histórico de doses administradas e esquecidas. |

##### Gerenciamento de lembretes

| ID | Descrição |
| --- | --- |
| RF18 | Emitir lembretes aos pacientes e cuidadores autorizados referentes às doses programadas. |

#### Requisitos Não Funcionais (RNF)

| ID | Categoria | Descrição |
| --- | --- | --- |
| RNF01 | Segurança | Proteger os dados contra acessos e modificações não autorizados. |
| RNF02 | Privacidade | Restringir o acesso às informações dos pacientes aos usuários devidamente autorizados. |
| RNF03 | Integridade | Garantir a integridade referencial e a consistência das informações armazenadas. |
| RNF04 | Confiabilidade | Garantir que as operações de alteração dos dados não comprometam os registros existentes. |
| RNF05 | Rastreabilidade | Possibilitar a identificação dos responsáveis pelos registros cuja autoria deve ser preservada. |
| RNF06 | Manutenibilidade | Possuir uma estrutura de dados documentada e compreensível, facilitando sua manutenção e evolução. |

### Regras de Negócio (RN)

| ID | Categoria | Regra de Negócio |
| :--- | :--- | :--- |
| **RN01** | Usuários e Pacientes | Um usuário cadastrado no sistema pode atuar como paciente, como cuidador ou em ambos os papéis. Um paciente pode ser cadastrado sem conta própria de usuário (dependente), sendo inicialmente acompanhado pelo usuário que o cadastrou; caso o paciente crie uma conta posteriormente, o vínculo é associado ao seu cadastro existente sem duplicar seu histórico. |
| **RN02** | Usuários e Pacientes | Um paciente pode autorizar múltiplos cuidadores, assim como um cuidador pode acompanhar múltiplos pacientes, sendo vedado ao usuário atuar como cuidador de si mesmo. |
| **RN03** | Autorizações | Só pode existir uma autorização ativa simultaneamente para o mesmo par de paciente e cuidador. A autorização vigente abrange todos os tratamentos do respectivo paciente. |
| **RN04** | Autorizações | Somente o próprio paciente (quando possuir conta) ou um cuidador com autorização ativa pode consultar ou registrar dados clínicos do paciente. A revogação da autorização bloqueia novos acessos e operações, preservando integralmente os registros realizados anteriormente. |
| **RN05** | Medicamentos | O catálogo de medicamentos é compartilhado entre os usuários, sendo cada medicamento identificado de forma única pela combinação de nome, concentração e forma farmacêutica. Informações de posologia, horários e período de uso não pertencem ao catálogo. |
| **RN06** | Tratamentos | Um paciente pode possuir zero ou mais tratamentos, e cada tratamento pertence obrigatoriamente a exatamente um paciente. |
| **RN07** | Tratamentos | Um tratamento pode ter duração determinada (com data de término prevista igual ou posterior à data de início) ou indeterminada. |
| **RN08** | Tratamentos | Um tratamento deve assumir um dos seguintes estados: *planejado*, *em andamento*, *interrompido* ou *concluído*. |
| **RN09** | Prescrições | Um tratamento *planejado* pode possuir zero prescrições, mas exige pelo menos uma prescrição registrada para passar ao estado *em andamento*. Cada prescrição pertence a exatamente um tratamento e deve conter pelo menos um item prescrito. |
| **RN10** | Prescrições | Cada item prescrito está associado a exatamente um medicamento do catálogo. Um mesmo medicamento pode constar em diferentes prescrições ou mais de uma vez na mesma prescrição, desde que possua orientações distintas. |
| **RN11** | Orientações | Cada item prescrito deve possuir pelo menos uma orientação contendo dosagem, frequência, período de utilização e ao menos um horário previsto. |
| **RN12** | Orientações | O período de utilização de uma orientação deve ter data de término igual ou posterior à sua data de início, respeitar os limites temporais do tratamento associado e somente poderá ser indeterminado se o tratamento também o for. |
| **RN13** | Orientações | Toda alteração nas orientações gera uma nova versão vigente (a mais recente), preservando as versões anteriores e registrando o usuário responsável, a data/hora do registro e o início de vigência (igual ou posterior ao momento do registro). |
| **RN14** | Encerramento | A interrupção de um tratamento exige o registro da data, do motivo e do usuário responsável. A conclusão pode ocorrer manualmente ou automaticamente ao atingir a data de término prevista. Ambos os encerramentos cancelam as doses futuras ainda pendentes, preservando as doses passadas e os registros existentes. |
| **RN15** | Histórico | O sistema não realiza exclusão física de registros clínicos (tratamentos, prescrições, orientações, doses, eventos ou autorizações), utilizando mudanças de estado ou revogação para manter a rastreabilidade histórica. |
| **RN16** | Doses | Cada dose programada está vinculada à versão específica da orientação que a originou, com geração controlada por janela antecipada de 7 dias. Alterações na orientação atualizam ou cancelam apenas as doses futuras afetadas, mantendo intactas as doses passadas e as administrações já registradas. |
| **RN17** | Doses | Uma dose programada deve possuir um dos seguintes estados: *programada*, *tomada*, *tomada com atraso*, *esquecida*, *adiada* ou *cancelada*. |
| **RN18** | Doses | Uma dose não cancelada pode receber múltiplos registros de adiamento (com definição de novo horário previsto), mas no máximo um registro efetivo de administração, realizado exclusivamente pelo paciente ou por cuidador autorizado. |
| **RN19** | Doses | O registro de administração deve armazenar a data e o horário reais da tomada e o usuário responsável. Independentemente do momento em que o registro for lançado no sistema, a dose é classificada como *tomada com atraso* sempre que o horário real for posterior ao horário programado vigente. |
| **RN20** | Doses | Uma dose que permanecer sem registro de administração por mais de 24 horas após seu horário programado passa a ser classificada como *esquecida*, podendo ainda receber um registro posterior de administração com seu horário real. |
| **RN21** | Lembretes | Cada lembrete está associado a exatamente uma dose programada e é destinado ao paciente (se possuir conta própria) ou a um cuidador com autorização ativa. Lembretes não devem ser emitidos para doses já administradas ou canceladas, mas envios já realizados permanecem registrados. |

---

## 2. Modelo Entidade-Relacionamento (MER)

**PK** = chave primária (identificador); **UK** = chave única; **chave parcial** = atributo discriminador de entidade fraca; *(fraca)* = entidade fraca cuja identificação depende de outra entidade proprietária.

### Entidades, Atributos e Chaves

| # | Entidade | Identificador conceitual | Atributos | Observações |
|---|---|---|---|---|
| 1 | **USUARIO** | Identificação do usuário | **PK** id_usuario; nome; email (UK); senha_hash; telefone; data_cadastro | Conta de acesso de uma pessoa que pode atuar como paciente, cuidador ou ambos. |
| 2 | **PACIENTE** | Identificação do paciente | **PK** id_paciente; nome; data_nascimento; cpf (opcional, UK); sexo (opcional); recebe_lembretes; id_usuario (opcional, UK); id_usuario_cadastrador | Pessoa que recebe o tratamento, com ou sem conta própria. `id_usuario` nulo = paciente sem conta. O vínculo posterior é um UPDATE desse campo. O usuário que cadastrou o paciente permanece identificável. |
| 3 | **AUTORIZACAO** | Identificação da autorização | **PK** id_autorizacao; id_paciente; id_usuario_cuidador; data_concessao; data_revogacao (nula = ativa); recebe_lembretes | Permissão para um usuário acompanhar um paciente como cuidador. Entidade associativa N:M entre Paciente e Usuário. |
| 4 | **MEDICAMENTO** | Identificação do medicamento | **PK** id_medicamento; nome; principio_ativo; forma_farmaceutica; concentracao; id_usuario_cadastro | Catálogo compartilhado de medicamentos. A combinação de nome, forma farmacêutica e concentração identifica conceitualmente uma apresentação do medicamento. |
| 5 | **TRATAMENTO** | Identificação do tratamento | **PK** id_tratamento; id_paciente; nome; descricao; data_inicio; data_fim_prevista (nula = indeterminado); status; data_interrupcao; motivo_interrupcao; id_usuario_interrupcao | Acompanhamento medicamentoso de um paciente. Pode ser interrompido, informando data, motivo e responsável. Status: planejado, em_andamento, interrompido ou concluido. |
| 6 | **PRESCRICAO** | Identificação da prescrição | **PK** id_prescricao; id_tratamento; data_prescricao; nome_profissional (opcional); registro_profissional (opcional); observacoes; id_usuario_registro | Conjunto de orientações recebidas para um tratamento, com identificação do profissional e do usuário responsável pelo registro. |
| 7 | **ITEM_PRESCRICAO** | Identificação do item | **PK** id_item; id_prescricao; id_medicamento; doses_geradas_ate | Entidade associativa N:M entre Prescrição e Medicamento. Representa uma ocorrência individual de um medicamento numa prescrição, permitindo que o mesmo medicamento apareça mais de uma vez com orientações distintas. `doses_geradas_ate` controla a janela de 7 dias. |
| 8 | **ORIENTACAO** *(fraca)* | Número da versão (identificador parcial no item) | id_item; **chave parcial** numero_versao; quantidade_dose; unidade; intervalo_dias; data_inicio_uso; data_fim_uso; data_hora_registro; motivo_alteracao; id_usuario_registro | Representa uma versão das instruções de uso de um item. Sua identificação depende do ITEM_PRESCRICAO ao qual pertence, juntamente com o número da versão. Chave composta: (`id_item`, `numero_versao`). |
| 9 | **HORARIO_ORIENTACAO** *(fraca)* | Hora (identificador parcial na orientação) | id_item; numero_versao; **chave parcial** hora | Representa um dos horários previstos para uma versão da orientação. Sua identificação depende da ORIENTACAO à qual pertence, juntamente com a hora. Chave composta: (`id_item`, `numero_versao`, `hora`). |
| 10 | **DOSE** | Identificação da dose | **PK** id_dose; (id_item, numero_versao); data_hora_prevista; status | Ocorrência programada segundo uma versão específica da orientação. Status: programada, tomada, tomada_com_atraso, adiada, esquecida ou cancelada. |
| 11 | **REGISTRO_DOSE** | Identificação do registro | **PK** id_registro; id_dose; tipo (tomada, esquecida, adiada); data_hora_evento; data_hora_administracao (nula); novo_horario (nulo); id_usuario (nulo = sistema) | Evento registrado para uma dose, como tomada, esquecimento ou adiamento. Mantém o histórico de eventos e identifica o usuário responsável pelo registro. |
| 12 | **LEMBRETE** | Identificação do lembrete | **PK** id_lembrete; id_dose; id_usuario_destinatario; data_hora_envio; canal; status_envio | Aviso referente a uma dose e destinado a um usuário. Entidade associativa entre Dose e Usuário. |

**Identificação dependente:** a ORIENTACAO é distinguida pelo ITEM_PRESCRICAO ao qual pertence mais seu número da versão. O HORARIO_ORIENTACAO é distinguido pela ORIENTACAO à qual pertence mais a hora. Esses vínculos fazem parte da identificação das entidades no modelo conceitual e são representados por chaves estrangeiras na estrutura relacional.

### Relacionamentos e Cardinalidades

Na tabela, **A por B** informa quantas ocorrências de A podem se relacionar com uma ocorrência de B. **B por A** informa quantas ocorrências de B podem se relacionar com uma ocorrência de A.

`0..1` e `0..N` representam participações opcionais; `1` e `1..N` representam participações obrigatórias.

| A | Relacionamento | B | A por B | B por A | Interpretação |
|---|---|---|---|---|---|
| USUARIO | é titular de | PACIENTE | 0..1 | 0..1 | Um paciente pode não ter conta; uma conta pode ser titular de, no máximo, um paciente. |
| USUARIO | cadastra | PACIENTE | 1 | 0..N | Cada paciente tem exatamente um cadastrador; um usuário pode cadastrar vários pacientes. |
| PACIENTE | concede | AUTORIZACAO | 1 | 0..N | Cada autorização pertence a um paciente; um paciente pode conceder várias autorizações. |
| USUARIO (cuidador) | participa de | AUTORIZACAO | 1 | 0..N | Cada autorização identifica exatamente um cuidador; um usuário pode acompanhar vários pacientes. |
| USUARIO | registra interrupção de | TRATAMENTO | 0..1 | 0..N | Um tratamento pode não ter responsável pela interrupção se não foi interrompido; um usuário pode registrar várias interrupções. |
| USUARIO | registra | PRESCRICAO | 1 | 0..N | Toda prescrição tem um responsável pelo cadastro; um usuário pode registrar várias prescrições. |
| USUARIO | cadastra | MEDICAMENTO | 1 | 0..N | Cada medicamento cadastrado identifica um usuário responsável; um usuário pode cadastrar vários medicamentos. |
| USUARIO | registra | ORIENTACAO | 1 | 0..N | Cada versão identifica o usuário que a registrou; um usuário pode registrar várias versões. |
| USUARIO | realiza | REGISTRO_DOSE | 0..1 | 0..N | Cada evento identifica um usuário responsável ou o sistema; um usuário pode registrar vários eventos. |
| USUARIO | recebe | LEMBRETE | 1 | 0..N | Cada lembrete possui exatamente um destinatário; um usuário pode receber vários lembretes. |
| PACIENTE | possui | TRATAMENTO | 1 | 0..N | Todo tratamento pertence a um paciente; um paciente pode ainda não possuir tratamentos. |
| TRATAMENTO | reúne | PRESCRICAO | 1 | 0..N | Cada prescrição pertence a um tratamento; um tratamento planejado pode ainda não ter prescrições. |
| PRESCRICAO | contém | ITEM_PRESCRICAO | 1 | 1..N | Cada item pertence a uma prescrição; toda prescrição registrada contém pelo menos um item. |
| MEDICAMENTO | é indicado em | ITEM_PRESCRICAO | 1 | 0..N | Cada item se refere a um medicamento; um medicamento pode aparecer em vários itens. |
| ITEM_PRESCRICAO | possui | ORIENTACAO | 1 | 1..N | Cada orientação pertence a um item; todo item possui pelo menos uma orientação e pode ter versões posteriores. |
| ORIENTACAO | define | HORARIO_ORIENTACAO | 1 | 1..N | Cada horário pertence a uma orientação; toda orientação define pelo menos um horário. |
| ORIENTACAO | origina | DOSE | 1 | 0..N | Cada dose nasce de uma versão específica da orientação; uma versão pode ainda não ter gerado doses. |
| DOSE | recebe | REGISTRO_DOSE | 1 | 0..N | Cada registro pertence a uma dose; uma dose pode não ter registros ou receber vários eventos. |
| DOSE | gera | LEMBRETE | 1 | 0..N | Cada lembrete se refere a uma dose; uma dose pode gerar nenhum ou vários lembretes. |

#### Relacionamentos N:M

1. **PACIENTE ↔ USUARIO no papel de cuidador:** um paciente com conta pode autorizar vários cuidadores, e um cuidador pode acompanhar vários pacientes. A entidade AUTORIZACAO representa cada associação, armazenando a data de concessão, a eventual revogação e a preferência por lembretes.
2. **PRESCRICAO ↔ MEDICAMENTO:** uma prescrição pode indicar vários medicamentos, e um medicamento pode aparecer em várias prescrições. ITEM_PRESCRICAO individualiza cada ocorrência, inclusive quando o mesmo medicamento aparece mais de uma vez na mesma prescrição com orientações distintas.
3. **DOSE ↔ USUARIO (destinatário):** uma dose pode originar lembretes destinados a diferentes usuários, e um usuário pode receber lembretes referentes a várias doses. A entidade LEMBRETE representa cada envio, identificando a dose, o destinatário, o canal e o estado do envio.

### Restrições de Integridade e Regras de Domínio

| ID | Entidade(s) Envolvida(s) | Regra de Integridade / Domínio |
| :--- | :--- | :--- |
| **RI01** | `PACIENTE`, `USUARIO` | `PACIENTE.id_usuario` é opcional (`0..1`) e único (`UK`): um paciente pode existir sem conta própria, e cada usuário pode ser titular de no máximo um paciente. O vínculo posterior de conta realiza apenas a atualização desse atributo, mantendo intacto `id_usuario_cadastrador`. |
| **RI02** | `AUTORIZACAO` | Unicidade condicional: só pode existir uma ocorrência ativa (`data_revogacao IS NULL`) por par `(id_paciente, id_usuario_cuidador)`. Autorizações revogadas (`data_revogacao IS NOT NULL`) são preservadas para histórico. |
| **RI03** | `AUTORIZACAO`, `PACIENTE` | Autoautorização proibida: `AUTORIZACAO.id_usuario_cuidador` deve ser obrigatoriamente diferente de `PACIENTE.id_usuario` do respectivo paciente. |
| **RI04** | `MEDICAMENTO` | Chave candidata composta (`UK`): a combinação `(nome, forma_farmaceutica, concentracao)` deve ser única no catálogo para impedir apresentações duplicadas. |
| **RI05** | `TRATAMENTO` | Coerência de datas e estados: `status` aceita apenas `{planejado, em_andamento, interrompido, concluido}`. Se `data_fim_prevista` não for nula, deve ser maior ou igual a `data_inicio`. Se `status = interrompido`, `data_interrupcao`, `motivo_interrupcao` e `id_usuario_interrupcao` tornam-se obrigatórios. |
| **RI06** | `TRATAMENTO`, `PRESCRICAO` | Integridade de transição: um `TRATAMENTO` com `status = planejado` pode possuir `0` ocorrências em `PRESCRICAO`, mas a transição para `em_andamento` exige `1..N` prescrições associadas. |
| **RI07** | `ITEM_PRESCRICAO`, `ORIENTACAO` | Dependência de identificação e limites temporais: `ORIENTACAO` é entidade fraca identificada por `(id_item, numero_versao)`, sendo a versão vigente a de maior `numero_versao`. `data_fim_uso` deve ser maior ou igual a `data_inicio_uso`, respeitar o intervalo `[data_inicio, data_fim_prevista]` do tratamento e só pode ser nula se `TRATAMENTO.data_fim_prevista` também for nula. |
| **RI08** | `ORIENTACAO`, `HORARIO_ORIENTACAO` | Dependência total: `HORARIO_ORIENTACAO` é entidade fraca identificada por `(id_item, numero_versao, hora)` e exige participação obrigatória (`1..N`) para cada versão de `ORIENTACAO`. |
| **RI09** | `DOSE`, `ORIENTACAO` | Rastreabilidade de versão: `DOSE` referencia a chave composta `(id_item, numero_versao)`, vinculando cada ocorrência programada exatamente à versão da orientação que a originou. |
| **RI10** | `DOSE`, `REGISTRO_DOSE` | Restrição de eventos e cardinalidade: `DOSE.status` aceita `{programada, tomada, tomada_com_atraso, adiada, esquecida, cancelada}`. Em `REGISTRO_DOSE`, `tipo = tomada` exige `data_hora_administracao` preenchida e permite no máximo **1** ocorrência por `id_dose`; `tipo = adiada` exige `novo_horario` preenchido e admite `0..N` ocorrências por `id_dose`. |
| **RI11** | `LEMBRETE`, `DOSE`, `USUARIO` | Validade de envio: `LEMBRETE` não pode ser gerado para `DOSE` com `status` em `{tomada, tomada_com_atraso, cancelada}`. `id_usuario_destinatario` deve corresponder ao titular do paciente (`PACIENTE.id_usuario`) ou a um cuidador com `AUTORIZACAO` ativa. |
| **RI12** | Todas as entidades clínicas | Integridade histórica (vedação de exclusão física): registros de `TRATAMENTO`, `PRESCRICAO`, `ORIENTACAO`, `DOSE`, `REGISTRO_DOSE`, `AUTORIZACAO` e `LEMBRETE` não sofrem `DELETE` físico, utilizando atributos de `status` ou `data_revogacao` para inativação. |

---

## 3. Diagrama Entidade-Relacionamento (DER)

![Diagrama Entidade-Relacionamento — Dose Certa](../docs/der.drawio.png)

---

## 4. Esquema Relacional

**Legenda:** `PK` = Chave Primária; `FK` = Chave Estrangeira; `UK` = Chave Única (`UNIQUE`); `NULL` = valor opcional.

### Tabelas, Colunas, Chaves e Restrições

#### 1. `USUARIO`
| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_usuario` | `PK` | — | Identificador único do usuário. |
| `nome` | — | — | — |
| `email` | `UK` | — | Restrição `UNIQUE`. |
| `senha_hash` | — | — | — |
| `telefone` | — | — | — |
| `data_cadastro` | — | — | — |

#### 2. `PACIENTE`
| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_paciente` | `PK` | — | Identificador único do paciente. |
| `nome` | — | — | — |
| `data_nascimento` | — | — | — |
| `cpf` | `UK` | — | `NULL` (opcional) e `UNIQUE`. |
| `sexo` | — | — | `NULL` (opcional). |
| `recebe_lembretes` | — | — | — |
| `id_usuario` | `FK`, `UK` | `USUARIO(id_usuario)` | `NULL` (opcional) e `UNIQUE`. |
| `id_usuario_cadastrador` | `FK` | `USUARIO(id_usuario)` | Usuário responsável pelo cadastro do paciente. |

#### 3. `AUTORIZACAO`
> **Regra da tabela:** Deve existir apenas uma autorização ativa (`data_revogacao IS NULL`) por par `(id_paciente, id_usuario_cuidador)`.

| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_autorizacao` | `PK` | — | Identificador único da autorização. |
| `id_paciente` | `FK` | `PACIENTE(id_paciente)` | — |
| `id_usuario_cuidador` | `FK` | `USUARIO(id_usuario)` | — |
| `data_concessao` | — | — | — |
| `data_revogacao` | — | — | `NULL` indica autorização ativa. |
| `recebe_lembretes` | — | — | — |

#### 4. `MEDICAMENTO`
> **Regra da tabela:** Catálogo compartilhado com restrição composta `UNIQUE (nome, forma_farmaceutica, concentracao)`.

| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_medicamento` | `PK` | — | Identificador único do medicamento. |
| `nome` | `UK` | — | Compõe a chave única composta. |
| `principio_ativo` | — | — | — |
| `forma_farmaceutica` | `UK` | — | Compõe a chave única composta. |
| `concentracao` | `UK` | — | Compõe a chave única composta. |
| `id_usuario_cadastro` | `FK` | `USUARIO(id_usuario)` | — |

#### 5. `TRATAMENTO`
| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_tratamento` | `PK` | — | Identificador único do tratamento. |
| `id_paciente` | `FK` | `PACIENTE(id_paciente)` | — |
| `nome` | — | — | — |
| `descricao` | — | — | — |
| `data_inicio` | — | — | — |
| `data_fim_prevista` | — | — | `NULL` (opcional, para duração indeterminada). |
| `status` | — | — | — |
| `data_interrupcao` | — | — | `NULL` (opcional). |
| `motivo_interrupcao` | — | — | `NULL` (opcional). |
| `id_usuario_interrupcao` | `FK` | `USUARIO(id_usuario)` | `NULL` (opcional). |

#### 6. `PRESCRICAO`
> **Regra da tabela:** Cada prescrição deve conter pelo menos um item em `ITEM_PRESCRICAO`.

| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_prescricao` | `PK` | — | Identificador único da prescrição. |
| `id_tratamento` | `FK` | `TRATAMENTO(id_tratamento)` | — |
| `data_prescricao` | — | — | — |
| `nome_profissional` | — | — | `NULL` (opcional). |
| `registro_profissional` | — | — | `NULL` (opcional). |
| `observacoes` | — | — | — |
| `id_usuario_registro` | `FK` | `USUARIO(id_usuario)` | — |

#### 7. `ITEM_PRESCRICAO`
> **Observação:** Tabela derivada da entidade associativa entre `PRESCRICAO` e `MEDICAMENTO`.

| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_item` | `PK` | — | Identificador único do item prescrito. |
| `id_prescricao` | `FK` | `PRESCRICAO(id_prescricao)` | — |
| `id_medicamento` | `FK` | `MEDICAMENTO(id_medicamento)` | — |
| `doses_geradas_ate` | — | — | — |

#### 8. `ORIENTACAO`
> **Observação:** Tabela derivada de entidade fraca. Chave primária composta `(id_item, numero_versao)`.

| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_item` | `PK`, `FK` | `ITEM_PRESCRICAO(id_item)` | Compõe a chave primária composta. |
| `numero_versao` | `PK` | — | Identificador parcial; compõe a chave primária composta. |
| `quantidade_dose` | — | — | — |
| `unidade` | — | — | — |
| `intervalo_dias` | — | — | — |
| `data_inicio_uso` | — | — | — |
| `data_fim_uso` | — | — | `NULL` (opcional, quando indeterminado). |
| `data_hora_registro` | — | — | — |
| `motivo_alteracao` | — | — | — |
| `id_usuario_registro` | `FK` | `USUARIO(id_usuario)` | — |

#### 9. `HORARIO_ORIENTACAO`
> **Observação:** Tabela derivada de entidade fraca. Chave primária composta `(id_item, numero_versao, hora)` e chave estrangeira composta `(id_item, numero_versao) → ORIENTACAO(id_item, numero_versao)`.

| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_item` | `PK`, `FK` | `ORIENTACAO(id_item, numero_versao)` | Compõe a PK e a FK composta. |
| `numero_versao` | `PK`, `FK` | `ORIENTACAO(id_item, numero_versao)` | Compõe a PK e a FK composta. |
| `hora` | `PK` | — | Identificador parcial; compõe a PK composta. |

#### 10. `DOSE`
> **Observação:** A FK composta `(id_item, numero_versao) → ORIENTACAO(id_item, numero_versao)` identifica a versão exata da orientação que originou a dose.

| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_dose` | `PK` | — | Identificador único da dose. |
| `id_item` | `FK` | `ORIENTACAO(id_item, numero_versao)` | Compõe a FK composta. |
| `numero_versao` | `FK` | `ORIENTACAO(id_item, numero_versao)` | Compõe a FK composta. |
| `data_hora_prevista` | — | — | — |
| `status` | — | — | — |

#### 11. `REGISTRO_DOSE`
| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_registro` | `PK` | — | Identificador único do evento da dose. |
| `id_dose` | `FK` | `DOSE(id_dose)` | — |
| `tipo` | — | — | Define a obrigatoriedade dos horários adicionais. |
| `data_hora_evento` | — | — | — |
| `data_hora_administracao` | — | — | `NULL` (obrigatório quando `tipo = tomada`). |
| `novo_horario` | — | — | `NULL` (obrigatório quando `tipo = adiada`). |
| `id_usuario` | `FK` | `USUARIO(id_usuario)` | `NULL` quando o evento é registrado pelo sistema. |

#### 12. `LEMBRETE`
> **Observação:** Representa o envio de um lembrete referente a uma dose para um usuário.

| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_lembrete` | `PK` | — | Identificador único do lembrete. |
| `id_dose` | `FK` | `DOSE(id_dose)` | — |
| `id_usuario_destinatario` | `FK` | `USUARIO(id_usuario)` | — |
| `data_hora_envio` | — | — | `NULL` enquanto não houver envio. |
| `canal` | — | — | — |
| `status_envio` | — | — | — |

### Observações e Decisões de Mapeamento

- Todas as tabelas possuem suas respectivas chaves primárias (`PK`).
- As chaves estrangeiras (`FK`) garantem a integridade referencial entre as tabelas.
- `ORIENTACAO` possui chave primária composta por `(id_item, numero_versao)`.
- `HORARIO_ORIENTACAO` possui chave primária composta por `(id_item, numero_versao, hora)`.
- `DOSE` utiliza uma chave estrangeira composta para referenciar a versão específica de `ORIENTACAO`.
- Os atributos opcionais permitem valores `NULL`, conforme indicado nas observações.
- As restrições `UNIQUE` e as regras de integridade complementares devem ser implementadas no banco de dados.

---

## 5. Normalização
### Demonstração das Formas Normais (0FN → 1FN → 2FN → 3FN)

#### Formas Normais e os problemas resolvidos

| Forma Normal | Critério Principal | Problema Resolvido |
| :--- | :--- | :--- |
| **0FN** | Estrutura bruta, sem restrições de atomicidade. | Presença de grupos repetitivos aninhados (cuidadores, itens da prescrição, versões de orientação, horários, registros de dose e lembretes) e mistura de entidades distintas na mesma ficha. |
| **1FN** | Atributos atômicos; eliminação de grupos repetitivos e atributos multivalorados. | Cada ocorrência de grupo repetitivo passa a ocupar uma tupla própria em relação separada, eliminando listas internas como `{horarios}` e `{cuidadores}`. |
| **2FN** | Estar na 1FN + eliminar **dependências funcionais parciais** (atributos não-chave dependendo de apenas parte de uma chave primária composta). | Separação de atributos que dependiam apenas de `id_item`, `id_prescricao` ou `id_medicamento` em chaves compostas como `(id_item, numero_versao)` e `(id_prescricao, id_item)`. |
| **3FN** | Estar na 2FN + eliminar **dependências funcionais transitivas** (atributos não-chave determinando outros atributos não-chave). | Separação de `USUARIO`, `TRATAMENTO`, `PRESCRICAO`, `MEDICAMENTO` e `DOSE` para eliminar redundância de dados de cadastro (nome, e-mail, princípio ativo, dados do tratamento) repetidos em múltiplas linhas. |

### Modelagem Inicial Não Normalizada (`0FN`)

##### 1. `CADASTRO_PACIENTE`
> Agrupa dados do paciente, do usuário titular (se houver), do usuário cadastrador e o grupo repetitivo `{cuidadores_autorizados}`.

| `id_paciente` | `nome_paciente` | `data_nascimento` | `cpf` | `sexo` | `recebe_lembretes_paciente` | `id_usuario_titular` | `nome_titular` | `email_titular` | `senha_hash_titular` | `telefone_titular` | `data_cadastro_titular` | `id_usuario_cadastrador` | `nome_cadastrador` | `email_cadastrador` | `senha_hash_cadastrador` | `telefone_cadastrador` | `data_cadastro_cadastrador` | `id_autorizacao` | `id_usuario_cuidador` | `nome_cuidador` | `email_cuidador` | `senha_hash_cuidador` | `telefone_cuidador` | `data_cadastro_cuidador` | `data_concessao` | `data_revogacao` | `recebe_lembretes_cuidador` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

##### 2. `PLANO_PRESCRICAO`
> Agrupa dados do tratamento, da prescrição e a árvore aninhada de `{itens_prescricao}`, `{orientacoes}` e `{horarios}`.

| `id_tratamento` | `id_paciente` | `nome_tratamento` | `descricao_tratamento` | `data_inicio` | `data_fim_prevista` | `status_tratamento` | `data_interrupcao` | `motivo_interrupcao` | `id_usuario_interrupcao` | `id_prescricao` | `data_prescricao` | `nome_profissional` | `registro_profissional` | `observacoes` | `id_usuario_registro_prescricao` | `id_item` | `id_medicamento` | `nome_medicamento` | `principio_ativo` | `forma_farmaceutica` | `concentracao` | `id_usuario_cadastro_med` | `doses_geradas_ate` | `numero_versao` | `quantidade_dose` | `unidade` | `intervalo_dias` | `data_inicio_uso` | `data_fim_uso` | `data_hora_registro` | `motivo_alteracao` | `id_usuario_registro_orientacao` | `hora` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

##### 3. `ACOMPANHAMENTO_DOSE`
> Agrupa cada dose programada com os grupos repetitivos `{registros_dose}` *(eventos)* e `{lembretes}` *(notificações)*.

| `id_dose` | `id_item` | `numero_versao` | `data_hora_prevista` | `status_dose` | `id_registro` | `tipo` | `data_hora_evento` | `data_hora_administracao` | `novo_horario` | `id_usuario_registro_dose` | `nome_usuario_registro_dose` | `email_usuario_registro_dose` | `id_lembrete` | `id_usuario_destinatario` | `nome_destinatario` | `email_destinatario` | `data_hora_envio` | `canal` | `status_envio` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

### Passagem `0FN → 1FN` (Atomicidade e Remoção de Grupos Repetitivos)

**Por que a transição é necessária?**  
As estruturas em `0FN` violam a **1FN** porque armazenam coleções de valores dentro de uma única célula/tupla (`{cuidadores_autorizados}`, `{itens_prescricao}`, `{orientacoes}`, `{horarios}`, `{registros_dose}`, `{lembretes}`). Isso impede a indexação individual, dificulta consultas relacionais (como verificar se um horário específico já passou ou se uma autorização está ativa) e gera registros de tamanho variável.

**Como foi feita a decomposição:**  
Cada grupo repetitivo foi extraído para uma tabela própria, levando consigo a chave do elemento pai para preservar o vínculo. Todos os atributos passam a ser **atômicos**.

1. **`PACIENTE`** — PK: `id_paciente`.

| `id_paciente` **(PK)** | `nome_paciente` | `data_nascimento` | `cpf` | `sexo` | `recebe_lembretes_paciente` | `id_usuario_titular` | `nome_titular` | `email_titular` | `senha_hash_titular` | `telefone_titular` | `data_cadastro_titular` | `id_usuario_cadastrador` | `nome_cadastrador` | `email_cadastrador` | `senha_hash_cadastrador` | `telefone_cadastrador` | `data_cadastro_cadastrador` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

2. **`AUTORIZACAO`** — PK composta: `(id_paciente, id_autorizacao)`.

| `id_paciente` **(PK)** | `id_autorizacao` **(PK)** | `id_usuario_cuidador` | `nome_cuidador` | `email_cuidador` | `senha_hash_cuidador` | `telefone_cuidador` | `data_cadastro_cuidador` | `data_concessao` | `data_revogacao` | `recebe_lembretes_cuidador` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

3. **`TRATAMENTO_PRESCRICAO`** — PK: `id_prescricao`.

| `id_prescricao` **(PK)** | `id_tratamento` | `id_paciente` | `nome_tratamento` | `descricao_tratamento` | `data_inicio` | `data_fim_prevista` | `status_tratamento` | `data_interrupcao` | `motivo_interrupcao` | `id_usuario_interrupcao` | `data_prescricao` | `nome_profissional` | `registro_profissional` | `observacoes` | `id_usuario_registro_prescricao` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

4. **`ITEM_MEDICAMENTO`** — PK composta: `(id_prescricao, id_item)`.

| `id_prescricao` **(PK)** | `id_item` **(PK)** | `id_medicamento` | `nome_medicamento` | `principio_ativo` | `forma_farmaceutica` | `concentracao` | `id_usuario_cadastro_med` | `doses_geradas_ate` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

5. **`ORIENTACAO`** — PK composta: `(id_item, numero_versao)`.

| `id_item` **(PK)** | `numero_versao` **(PK)** | `id_prescricao` | `id_medicamento` | `doses_geradas_ate` | `quantidade_dose` | `unidade` | `intervalo_dias` | `data_inicio_uso` | `data_fim_uso` | `data_hora_registro` | `motivo_alteracao` | `id_usuario_registro_orientacao` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

6. **`HORARIO_ORIENTACAO`** — PK composta: `(id_item, numero_versao, hora)`.

| `id_item` **(PK)** | `numero_versao` **(PK)** | `hora` **(PK)** |
| :--- | :--- | :--- |

7. **`DOSE`** — PK: `id_dose`.

| `id_dose` **(PK)** | `id_item` | `numero_versao` | `data_hora_prevista` | `status_dose` |
| :--- | :--- | :--- | :--- | :--- |

8. **`REGISTRO_DOSE`** — PK: `id_registro`.

| `id_registro` **(PK)** | `id_dose` | `tipo` | `data_hora_evento` | `data_hora_administracao` | `novo_horario` | `id_usuario_registro_dose` | `nome_usuario_registro_dose` | `email_usuario_registro_dose` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

9. **`LEMBRETE`** — PK: `id_lembrete`.

| `id_lembrete` **(PK)** | `id_dose` | `id_usuario_destinatario` | `nome_destinatario` | `email_destinatario` | `data_hora_envio` | `canal` | `status_envio` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

> **Resultado da 1FN:** Todos os atributos agora são atômicos e não há grupos repetitivos. Contudo, as relações com chave primária composta ainda apresentam **dependências parciais**, e várias tabelas carregam dados redundantes por **dependência transitiva**.

### Passagem `1FN → 2FN` (Eliminação de Dependências Parciais)

**Por que a transição é necessária?**  
Uma relação está na **2FN** quando está na 1FN e **nenhum atributo não-chave depende apenas de parte da chave primária** (isto é, não há dependência funcional parcial em chaves compostas). Tabelas com chave simples (`PACIENTE`, `TRATAMENTO_PRESCRICAO`, `DOSE`, `REGISTRO_DOSE`, `LEMBRETE`) já atendem à 2FN por definição. Já as tabelas com chave composta apresentam dependências parciais:

1. **Em `AUTORIZACAO` — PK `(id_paciente, id_autorizacao)`:**
   - Como `id_autorizacao` identifica unicamente cada autorização (`id_autorizacao → id_paciente, id_usuario_cuidador, data_concessao, data_revogacao, recebe_lembretes`), manter `id_paciente` na PK é redundante. Adota-se `id_autorizacao` como PK simples.
2. **Em `ITEM_MEDICAMENTO` — PK `(id_prescricao, id_item)`:**
   - `id_item` já individualiza cada item prescrito (`id_item → id_prescricao, id_medicamento, doses_geradas_ate`), logo `id_prescricao` na PK gera dependência parcial. Adota-se `id_item` como PK simples em `ITEM_PRESCRICAO`.
3. **Em `ORIENTACAO` — PK `(id_item, numero_versao)`:**
   - **Dependência parcial detectada:** `id_item → id_prescricao, id_medicamento, doses_geradas_ate`. Esses atributos não variam entre versões de uma mesma orientação; mantê-los em `ORIENTACAO` causaria anomalia de atualização (alterar `doses_geradas_ate` exigiria editar todas as versões) e de inserção.
   - **Dependência total preservada:** `quantidade_dose`, `unidade`, `intervalo_dias`, `data_inicio_uso`, `data_fim_uso`, `data_hora_registro`, `motivo_alteracao` e `id_usuario_registro` dependem integralmente de `(id_item, numero_versao)`.
4. **Em `HORARIO_ORIENTACAO` — PK `(id_item, numero_versao, hora)`:**
   - Não possui atributos não-chave; portanto, já está em 2FN.

##### Tabelas Resultantes na `2FN`

1. **`PACIENTE`** *(inalterada da 1FN — PK simples `id_paciente`)*:

| `id_paciente` **(PK)** | `nome_paciente` | `data_nascimento` | `cpf` | `sexo` | `recebe_lembretes_paciente` | `id_usuario_titular` | `nome_titular` | `email_titular` | `senha_hash_titular` | `telefone_titular` | `data_cadastro_titular` | `id_usuario_cadastrador` | `nome_cadastrador` | `email_cadastrador` | `senha_hash_cadastrador` | `telefone_cadastrador` | `data_cadastro_cadastrador` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

2. **`AUTORIZACAO`** *(corrigida — PK simples `id_autorizacao`)*:

| `id_autorizacao` **(PK)** | `id_paciente` | `id_usuario_cuidador` | `nome_cuidador` | `email_cuidador` | `senha_hash_cuidador` | `telefone_cuidador` | `data_cadastro_cuidador` | `data_concessao` | `data_revogacao` | `recebe_lembretes_cuidador` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

3. **`TRATAMENTO_PRESCRICAO`** *(inalterada da 1FN — PK simples `id_prescricao`)*:

| `id_prescricao` **(PK)** | `id_tratamento` | `id_paciente` | `nome_tratamento` | `descricao_tratamento` | `data_inicio` | `data_fim_prevista` | `status_tratamento` | `data_interrupcao` | `motivo_interrupcao` | `id_usuario_interrupcao` | `data_prescricao` | `nome_profissional` | `registro_profissional` | `observacoes` | `id_usuario_registro_prescricao` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

4. **`ITEM_PRESCRICAO`** *(corrigida — PK simples `id_item`)*:

| `id_item` **(PK)** | `id_prescricao` | `id_medicamento` | `nome_medicamento` | `principio_ativo` | `forma_farmaceutica` | `concentracao` | `id_usuario_cadastro_med` | `doses_geradas_ate` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

5. **`ORIENTACAO`** *(corrigida — removidas `id_prescricao`, `id_medicamento` e `doses_geradas_ate`)*:

| `id_item` **(PK)** | `numero_versao` **(PK)** | `quantidade_dose` | `unidade` | `intervalo_dias` | `data_inicio_uso` | `data_fim_uso` | `data_hora_registro` | `motivo_alteracao` | `id_usuario_registro_orientacao` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

6. **`HORARIO_ORIENTACAO`** *(inalterada — PK composta `(id_item, numero_versao, hora)`)*:

| `id_item` **(PK)** | `numero_versao` **(PK)** | `hora` **(PK)** |
| :--- | :--- | :--- |

7. **`DOSE`** *(inalterada da 1FN — PK simples `id_dose`)*:

| `id_dose` **(PK)** | `id_item` | `numero_versao` | `data_hora_prevista` | `status_dose` |
| :--- | :--- | :--- | :--- | :--- |

8. **`REGISTRO_DOSE`** *(inalterada da 1FN — PK simples `id_registro`)*:

| `id_registro` **(PK)** | `id_dose` | `tipo` | `data_hora_evento` | `data_hora_administracao` | `novo_horario` | `id_usuario_registro_dose` | `nome_usuario_registro_dose` | `email_usuario_registro_dose` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

9. **`LEMBRETE`** *(inalterada da 1FN — PK simples `id_lembrete`)*:

| `id_lembrete` **(PK)** | `id_dose` | `id_usuario_destinatario` | `nome_destinatario` | `email_destinatario` | `data_hora_envio` | `canal` | `status_envio` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

> **Resultado da 2FN:** Todas as dependências parciais foram eliminadas. Cada atributo não-chave depende da chave primária completa de sua tabela.

### Passagem `2FN → 3FN` (Eliminação de Dependências Transitivas)

**Por que a transição é necessária?**  
Uma relação está na **3FN** quando está na 2FN e **nenhum atributo não-chave depende transitivamente da chave primária** (ou seja, não existem dependências `PK → A → B` em que `A` e `B` sejam atributos não-chave). As tabelas em `2FN` ainda apresentam dependências transitivas que geram redundância e anomalias:

1. **Extração de `USUARIO`:**
   - Em `PACIENTE`: `id_paciente → id_usuario_titular → (nome_titular, email_titular, ...)` e `id_paciente → id_usuario_cadastrador → (nome_cadastrador, email_cadastrador, ...)`.
   - Em `AUTORIZACAO`: `id_autorizacao → id_usuario_cuidador → (nome_cuidador, email_cuidador, ...)`.
   - Em `REGISTRO_DOSE`: `id_registro → id_usuario_registro_dose → (nome_usuario_registro_dose, email_usuario_registro_dose)`.
   - Em `LEMBRETE`: `id_lembrete → id_usuario_destinatario → (nome_destinatario, email_destinatario)`.
   - **Correção:** Extrai-se **`USUARIO`**, mantendo apenas as respectivas chaves estrangeiras (`FK`) nas demais tabelas.
2. **Separação entre `TRATAMENTO` e `PRESCRICAO`:**
   - Em `TRATAMENTO_PRESCRICAO`: `id_prescricao → id_tratamento → (id_paciente, nome_tratamento, descricao_tratamento, data_inicio, data_fim_prevista, status_tratamento, data_interrupcao, motivo_interrupcao, id_usuario_interrupcao)`.
   - **Correção:** Separa-se em **`TRATAMENTO`** (`PK: id_tratamento`) e **`PRESCRICAO`** (`PK: id_prescricao`, `FK: id_tratamento`), permitindo inclusive tratamentos `planejado` sem prescrições.
3. **Extração de `MEDICAMENTO`:**
   - Em `ITEM_PRESCRICAO`: `id_item → id_medicamento → (nome_medicamento, principio_ativo, forma_farmaceutica, concentracao, id_usuario_cadastro_med)`.
   - **Correção:** Extrai-se o catálogo **`MEDICAMENTO`** (`UK: (nome, forma_farmaceutica, concentracao)`), deixando apenas `id_medicamento` como `FK` em **`ITEM_PRESCRICAO`**.

##### Tabelas Finais Resultantes na `3FN` (12 Entidades)

1. **`USUARIO`** *(extraída das dependências transitivas de usuário — `PK`: `id_usuario`; `UK`: `email`)*:

| `id_usuario` **(PK)** | `nome` | `email` **(UK)** | `senha_hash` | `telefone` | `data_cadastro` |
| :--- | :--- | :--- | :--- | :--- | :--- |

2. **`PACIENTE`** *(referencia `USUARIO` via `id_usuario` e `id_usuario_cadastrador` — `PK`: `id_paciente`; `UK`: `cpf`, `id_usuario`)*:

| `id_paciente` **(PK)** | `nome` | `data_nascimento` | `cpf` **(UK)** | `sexo` | `recebe_lembretes` | `id_usuario` **(FK, UK)** | `id_usuario_cadastrador` **(FK)** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

3. **`AUTORIZACAO`** *(referencia `PACIENTE` e `USUARIO` cuidador — `PK`: `id_autorizacao`)*:

| `id_autorizacao` **(PK)** | `id_paciente` **(FK)** | `id_usuario_cuidador` **(FK)** | `data_concessao` | `data_revogacao` | `recebe_lembretes` |
| :--- | :--- | :--- | :--- | :--- | :--- |

4. **`MEDICAMENTO`** *(catálogo compartilhado extraído de `ITEM_PRESCRICAO` — `PK`: `id_medicamento`; `UK`: `(nome, forma_farmaceutica, concentracao)`)*:

| `id_medicamento` **(PK)** | `nome` **(UK)** | `principio_ativo` | `forma_farmaceutica` **(UK)** | `concentracao` **(UK)** | `id_usuario_cadastro` **(FK)** |
| :--- | :--- | :--- | :--- | :--- | :--- |

5. **`TRATAMENTO`** *(separado de `PRESCRICAO` — `PK`: `id_tratamento`)*:

| `id_tratamento` **(PK)** | `id_paciente` **(FK)** | `nome` | `descricao` | `data_inicio` | `data_fim_prevista` | `status` | `data_interrupcao` | `motivo_interrupcao` | `id_usuario_interrupcao` **(FK)** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

6. **`PRESCRICAO`** *(referencia `TRATAMENTO` via `id_tratamento` — `PK`: `id_prescricao`)*:

| `id_prescricao` **(PK)** | `id_tratamento` **(FK)** | `data_prescricao` | `nome_profissional` | `registro_profissional` | `observacoes` | `id_usuario_registro` **(FK)** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |

7. **`ITEM_PRESCRICAO`** *(mantém apenas `id_medicamento` como `FK` — `PK`: `id_item`)*:

| `id_item` **(PK)** | `id_prescricao` **(FK)** | `id_medicamento` **(FK)** | `doses_geradas_ate` |
| :--- | :--- | :--- | :--- |

8. **`ORIENTACAO`** *(entidade fraca — `PK` composta: `(id_item, numero_versao)`)*:

| `id_item` **(PK, FK)** | `numero_versao` **(PK)** | `quantidade_dose` | `unidade` | `intervalo_dias` | `data_inicio_uso` | `data_fim_uso` | `data_hora_registro` | `motivo_alteracao` | `id_usuario_registro` **(FK)** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

9. **`HORARIO_ORIENTACAO`** *(entidade fraca — `PK` composta: `(id_item, numero_versao, hora)`)*:

| `id_item` **(PK, FK)** | `numero_versao` **(PK, FK)** | `hora` **(PK)** |
| :--- | :--- | :--- |

10. **`DOSE`** *(referencia a versão exata da orientação via `(id_item, numero_versao)` — `PK`: `id_dose`)*:

| `id_dose` **(PK)** | `id_item` **(FK)** | `numero_versao` **(FK)** | `data_hora_prevista` | `status` |
| :--- | :--- | :--- | :--- | :--- |

11. **`REGISTRO_DOSE`** *(referencia `DOSE` e `USUARIO` apenas por `FK` — `PK`: `id_registro`)*:

| `id_registro` **(PK)** | `id_dose` **(FK)** | `tipo` | `data_hora_evento` | `data_hora_administracao` | `novo_horario` | `id_usuario` **(FK)** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |

12. **`LEMBRETE`** *(referencia `DOSE` e `USUARIO` destinatário apenas por `FK` — `PK`: `id_lembrete`)*:

| `id_lembrete` **(PK)** | `id_dose` **(FK)** | `id_usuario_destinatario` **(FK)** | `data_hora_envio` | `canal` | `status_envio` |
| :--- | :--- | :--- | :--- | :--- | :--- |

### Dependências Funcionais (DFs)

Abaixo estão formalizadas as dependências funcionais de todas as **12 tabelas finais**, comprovando que em cada uma delas todo atributo não-chave depende funcionalmente apenas da chave primária (e eventuais chaves candidatas `UK`), sem dependências parciais ou transitivas.

#### 1. `USUARIO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_usuario` | `nome`, `email`, `senha_hash`, `telefone`, `data_cadastro` |
| `email` | `id_usuario`, `nome`, `senha_hash`, `telefone`, `data_cadastro` |

#### 2. `PACIENTE`

| Determinante | Dependentes |
| :--- | :--- |
| `id_paciente` | `nome`, `data_nascimento`, `cpf`, `sexo`, `recebe_lembretes`, `id_usuario`, `id_usuario_cadastrador` |
| `cpf` | `id_paciente`, `nome`, `data_nascimento`, `sexo`, `recebe_lembretes`, `id_usuario`, `id_usuario_cadastrador` |
| `id_usuario` | `id_paciente`, `nome`, `data_nascimento`, `cpf`, `sexo`, `recebe_lembretes`, `id_usuario_cadastrador` |

> **Observação:** `cpf` e `id_usuario` são opcionais (`NULL`), mas determinam a linha quando preenchidos por possuírem restrição `UNIQUE`.

#### 3. `AUTORIZACAO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_autorizacao` | `id_paciente`, `id_usuario_cuidador`, `data_concessao`, `data_revogacao`, `recebe_lembretes` |

> **Observação:** `(id_paciente, id_usuario_cuidador)` não é determinante porque autorizações revogadas são mantidas no histórico, permitindo múltiplas ocorrências do mesmo par ao longo do tempo (apenas uma ativa com `data_revogacao IS NULL`, conforme `RI02`).

#### 4. `MEDICAMENTO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_medicamento` | `nome`, `principio_ativo`, `forma_farmaceutica`, `concentracao`, `id_usuario_cadastro` |
| `(nome, forma_farmaceutica, concentracao)` | `id_medicamento`, `principio_ativo`, `id_usuario_cadastro` |

> **Observação:** `(nome, forma_farmaceutica, concentracao)` forma a `UK` composta do catálogo (`RI04`), e `principio_ativo` é tratado como atributo da apresentação completa (sem dependência parcial por `nome`).

#### 5. `TRATAMENTO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_tratamento` | `id_paciente`, `nome`, `descricao`, `data_inicio`, `data_fim_prevista`, `status`, `data_interrupcao`, `motivo_interrupcao`, `id_usuario_interrupcao` |

> **Observação:** `status = interrompido` torna obrigatórios `data_interrupcao`, `motivo_interrupcao` e `id_usuario_interrupcao` (`RI05`), mas isso é regra de obrigatoriedade (`NOT NULL` condicional), não dependência funcional.

#### 6. `PRESCRICAO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_prescricao` | `id_tratamento`, `data_prescricao`, `nome_profissional`, `registro_profissional`, `observacoes`, `id_usuario_registro` |

> **Observação:** `registro_profissional → nome_profissional` só existiria se `registro_profissional` fosse obrigatório e único por profissional; no entanto, o preenchimento de `registro_profissional` é opcional (`NULL`).

#### 7. `ITEM_PRESCRICAO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_item` | `id_prescricao`, `id_medicamento`, `doses_geradas_ate` |

> **Observação:** `(id_prescricao, id_medicamento)` não é determinante porque o mesmo medicamento pode constar mais de uma vez na mesma prescrição com orientações distintas.

#### 8. `ORIENTACAO`

| Determinante | Dependentes |
| :--- | :--- |
| `(id_item, numero_versao)` | `quantidade_dose`, `unidade`, `intervalo_dias`, `data_inicio_uso`, `data_fim_uso`, `data_hora_registro`, `motivo_alteracao`, `id_usuario_registro` |

> **Observação:** Não há dependência parcial porque todos os atributos não-chave podem mudar entre versões, dependendo integralmente da chave composta `(id_item, numero_versao)`.

#### 9. `HORARIO_ORIENTACAO`

- Não possui dependências funcionais não-triviais (todos os atributos compõem a chave primária `(id_item, numero_versao, hora)`).

#### 10. `DOSE`

| Determinante | Dependentes |
| :--- | :--- |
| `id_dose` | `id_item`, `numero_versao`, `data_hora_prevista`, `status` |

#### 11. `REGISTRO_DOSE`

| Determinante | Dependentes |
| :--- | :--- |
| `id_registro` | `id_dose`, `tipo`, `data_hora_evento`, `data_hora_administracao`, `novo_horario`, `id_usuario` |

> **Observação:** `tipo` apenas condiciona a obrigatoriedade de `data_hora_administracao` ou `novo_horario` (`RI10`), sem determinar seus valores; `id_dose` também não é determinante porque uma dose admite múltiplos registros (`0..N`).

#### 12. `LEMBRETE`

| Determinante | Dependentes |
| :--- | :--- |
| `id_lembrete` | `id_dose`, `id_usuario_destinatario`, `data_hora_envio`, `canal`, `status_envio` |

---

## 6. Amostra Mínima de Dados

Amostra fictícia para popular as 12 tabelas do esquema derivado de `docs/MER.md`, respeitando as restrições `RI01`–`RI12`. Todos os nomes, CPFs, e-mails, telefones, registros profissionais e hashes são inventados e não têm valor clínico.

**Data de referência da amostra:** 2026-12-08, 11:00. Doses e lembretes depois desse momento estão como `programada` e `pendente`.

`NULL` indica valor ausente permitido pelo MER.

---

#

## Tabelas

### 1.1 `USUARIO`

| id_usuario | nome | email | senha_hash | telefone | data_cadastro |
|---|---|---|---|---|---|
| 1 | Maria Souza | maria.souza@email.com | $2b$12$hash-fake-01 | (88) 99911-1001 | 2026-09-14 |
| 2 | João Souza | joao.souza@email.com | $2b$12$hash-fake-02 | (88) 99922-2002 | 2026-09-14 |
| 3 | Ana Lima | ana.lima@email.com | $2b$12$hash-fake-03 | (88) 99933-3003 | 2026-09-20 |
| 4 | Carlos Pereira | carlos.pereira@email.com | $2b$12$hash-fake-04 | (88) 99944-4004 | 2026-10-02 |
| 5 | Fernanda Alves | fernanda.alves@email.com | $2b$12$hash-fake-05 | (88) 99955-5005 | 2026-10-02 |
| 6 | Lucas Ribeiro | lucas.ribeiro@email.com | $2b$12$hash-fake-06 | (88) 99966-6006 | 2026-10-15 |

### 1.2 `PACIENTE`

| id_paciente | nome | data_nascimento | cpf | sexo | recebe_lembretes | id_usuario | id_usuario_cadastrador |
|---|---|---|---|---|---|---|---|
| 1 | Maria Souza | 1958-03-12 | 111.111.111-11 | F | true | 1 | 1 |
| 2 | Josefa Almeida | 1941-07-30 | 222.222.222-22 | F | false | NULL | 2 |
| 3 | Carlos Pereira | 1975-11-05 | 333.333.333-33 | M | true | 4 | 4 |
| 4 | Antônio Lima | 1949-01-18 | NULL | NULL | false | NULL | 3 |
| 5 | Lucas Ribeiro | 1990-02-14 | 555.555.555-55 | M | true | 6 | 6 |

### 1.3 `AUTORIZACAO`

| id_autorizacao | id_paciente | id_usuario_cuidador | data_concessao | data_revogacao | recebe_lembretes |
|---|---|---|---|---|---|
| 1 | 1 | 2 | 2026-09-15 | NULL | true |
| 2 | 1 | 3 | 2026-09-21 | 2026-11-02 | true |
| 3 | 2 | 2 | 2026-10-05 | NULL | true |
| 4 | 3 | 5 | 2026-10-03 | NULL | true |
| 5 | 3 | 6 | 2026-10-16 | 2026-11-15 | false |
| 6 | 4 | 3 | 2026-10-20 | NULL | true |

### 1.4 `MEDICAMENTO`

| id_medicamento | nome | principio_ativo | forma_farmaceutica | concentracao | id_usuario_cadastro |
|---|---|---|---|---|---|
| 1 | Losartana | Losartana potássica | Comprimido | 50 mg | 1 |
| 2 | Metformina | Cloridrato de metformina | Comprimido | 850 mg | 1 |
| 3 | Amoxicilina | Amoxicilina | Comprimido revestido | 875 mg | 5 |
| 4 | Sinvastatina | Sinvastatina | Comprimido | 20 mg | 4 |
| 5 | Omeprazol | Omeprazol | Cápsula | 20 mg | 2 |
| 6 | Paracetamol | Paracetamol | Comprimido | 750 mg | 3 |

### 1.5 `TRATAMENTO`

| id_tratamento | id_paciente | nome | descricao | data_inicio | data_fim_prevista | status | data_interrupcao | motivo_interrupcao | id_usuario_interrupcao |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | Controle da pressão arterial | Uso contínuo de anti-hipertensivo | 2026-09-16 | NULL | em_andamento | NULL | NULL | NULL |
| 2 | 1 | Tratamento de gastrite | Protetor gástrico por 6 semanas | 2026-10-01 | 2026-11-12 | concluido | NULL | NULL | NULL |
| 3 | 2 | Controle do diabetes | Antidiabético oral e protetor gástrico | 2026-10-06 | NULL | em_andamento | NULL | NULL | NULL |
| 4 | 3 | Controle do colesterol | Estatina de uso noturno | 2026-10-04 | 2027-01-04 | interrompido | 2026-11-20 | Suspenso por orientação médica após novos exames | 5 |
| 5 | 4 | Infecção respiratória | Antibiótico por 7 dias | 2026-12-05 | 2026-12-11 | em_andamento | NULL | NULL | NULL |
| 6 | 3 | Reavaliação cardiológica | Acompanhamento planejado, sem prescrição ainda | 2026-12-20 | 2027-03-20 | planejado | NULL | NULL | NULL |

### 1.6 `PRESCRICAO`

| id_prescricao | id_tratamento | data_prescricao | nome_profissional | registro_profissional | observacoes | id_usuario_registro |
|---|---|---|---|---|---|---|
| 1 | 1 | 2026-09-16 | Dra. Helena Barros | CRM-CE 10234 | Uso contínuo; retorno em 90 dias | 1 |
| 2 | 2 | 2026-10-01 | Dr. Marcos Vieira | CRM-CE 20871 | Tomar em jejum | 1 |
| 3 | 3 | 2026-10-06 | Dra. Camila Torres | CRM-CE 15540 | Medir a glicemia pela manhã | 2 |
| 4 | 4 | 2026-10-04 | Dr. Rafael Moura | CRM-CE 30112 | Reavaliar após 90 dias | 4 |
| 5 | 5 | 2026-12-05 | Dr. Marcos Vieira | CRM-CE 20871 | Completar os 7 dias mesmo com melhora | 3 |
| 6 | 3 | 2026-11-10 | NULL | NULL | Receita sem identificação do profissional | 2 |

### 1.7 `ITEM_PRESCRICAO`

| id_item | id_prescricao | id_medicamento | doses_geradas_ate |
|---|---|---|---|
| 1 | 1 | 1 | 2026-12-14 |
| 2 | 2 | 5 | 2026-11-12 |
| 3 | 3 | 2 | 2026-12-14 |
| 4 | 4 | 4 | 2026-11-27 |
| 5 | 5 | 3 | 2026-12-11 |
| 6 | 6 | 5 | 2026-12-14 |
| 7 | 3 | 2 | 2026-12-14 |

### 1.8 `ORIENTACAO` (chave composta `id_item`, `numero_versao`)

| id_item | numero_versao | quantidade_dose | unidade | intervalo_dias | data_inicio_uso | data_fim_uso | data_hora_registro | motivo_alteracao | id_usuario_registro |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | comprimido | 1 | 2026-09-16 | 2026-11-04 | 2026-09-16 08:10 | NULL | 1 |
| 1 | 2 | 1 | comprimido | 1 | 2026-11-05 | NULL | 2026-11-05 19:40 | Horário alterado para a noite por orientação médica | 2 |
| 2 | 1 | 1 | cápsula | 1 | 2026-10-01 | 2026-11-12 | 2026-10-01 07:30 | NULL | 1 |
| 3 | 1 | 1 | comprimido | 1 | 2026-10-06 | NULL | 2026-10-06 09:00 | NULL | 2 |
| 4 | 1 | 1 | comprimido | 1 | 2026-10-04 | 2027-01-04 | 2026-10-04 18:20 | NULL | 4 |
| 5 | 1 | 1 | comprimido | 1 | 2026-12-05 | 2026-12-11 | 2026-12-05 17:45 | NULL | 3 |
| 6 | 1 | 1 | cápsula | 1 | 2026-11-10 | NULL | 2026-11-10 10:15 | NULL | 2 |
| 7 | 1 | 1 | comprimido | 1 | 2026-10-06 | NULL | 2026-10-06 09:05 | NULL | 2 |

### 1.9 `HORARIO_ORIENTACAO` (chave composta `id_item`, `numero_versao`, `hora`)

| id_item | numero_versao | hora |
|---|---|---|
| 1 | 1 | 08:00 |
| 1 | 2 | 20:00 |
| 2 | 1 | 06:30 |
| 3 | 1 | 08:00 |
| 4 | 1 | 21:00 |
| 5 | 1 | 08:00 |
| 5 | 1 | 20:00 |
| 6 | 1 | 07:00 |
| 7 | 1 | 20:00 |

### 1.10 `DOSE`

| id_dose | id_item | numero_versao | data_hora_prevista | status |
|---|---|---|---|---|
| 1 | 1 | 2 | 2026-12-07 20:00 | tomada |
| 2 | 1 | 2 | 2026-12-08 20:00 | programada |
| 3 | 3 | 1 | 2026-12-07 08:00 | tomada_com_atraso |
| 4 | 7 | 1 | 2026-12-07 20:00 | esquecida |
| 5 | 5 | 1 | 2026-12-08 08:00 | adiada |
| 6 | 5 | 1 | 2026-12-08 20:00 | programada |
| 7 | 4 | 1 | 2026-11-21 21:00 | cancelada |
| 8 | 2 | 1 | 2026-11-12 06:30 | tomada |
| 9 | 6 | 1 | 2026-12-08 07:00 | tomada |
| 10 | 1 | 1 | 2026-11-04 08:00 | tomada |

### 1.11 `REGISTRO_DOSE`

| id_registro | id_dose | tipo | data_hora_evento | data_hora_administracao | novo_horario | id_usuario |
|---|---|---|---|---|---|---|
| 1 | 1 | tomada | 2026-12-07 20:05 | 2026-12-07 20:02 | NULL | 1 |
| 2 | 3 | tomada | 2026-12-07 10:25 | 2026-12-07 10:20 | NULL | 2 |
| 3 | 4 | esquecida | 2026-12-07 22:00 | NULL | NULL | NULL (sistema) |
| 4 | 5 | adiada | 2026-12-08 08:10 | NULL | 2026-12-08 10:00 | 3 |
| 5 | 5 | adiada | 2026-12-08 10:05 | NULL | 2026-12-08 12:00 | 3 |
| 6 | 8 | tomada | 2026-11-12 06:40 | 2026-11-12 06:35 | NULL | 1 |
| 7 | 9 | tomada | 2026-12-08 07:12 | 2026-12-08 07:10 | NULL | 2 |
| 8 | 10 | tomada | 2026-11-04 08:20 | 2026-11-04 08:15 | NULL | 1 |

### 1.12 `LEMBRETE`

| id_lembrete | id_dose | id_usuario_destinatario | data_hora_envio | canal | status_envio |
|---|---|---|---|---|---|
| 1 | 2 | 1 | 2026-12-08 19:45 | push | pendente |
| 2 | 2 | 2 | 2026-12-08 19:45 | push | pendente |
| 3 | 4 | 2 | 2026-12-07 22:30 | push | enviado |
| 4 | 5 | 3 | 2026-12-08 07:50 | sms | falhou |
| 5 | 5 | 3 | 2026-12-08 09:55 | push | enviado |
| 6 | 6 | 3 | 2026-12-08 19:45 | push | pendente |
---

## 7. Consultas em Linguagem Natural

<!-- Pendente: inserir 3 a 5 consultas em linguagem natural que o banco de dados deve responder (../docs/linguagem-natural.md encontra-se vazio) -->
