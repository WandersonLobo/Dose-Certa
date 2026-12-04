# MER (Modelo Entidade-Relacionamento)

**Legenda:** **PK** = chave primária (identificador); **UK** = chave única; **chave parcial** = atributo discriminador de entidade fraca; *(fraca)* = entidade fraca cuja identificação depende de outra entidade proprietária. 
## 1. Entidades e atributos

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

## 2. Relacionamentos e cardinalidades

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

### Relacionamentos N:M

1. **PACIENTE ↔ USUARIO no papel de cuidador:** um paciente com conta pode autorizar vários cuidadores, e um cuidador pode acompanhar vários pacientes. A entidade AUTORIZACAO representa cada associação, armazenando a data de concessão, a eventual revogação e a preferência por lembretes.

2. **PRESCRICAO ↔ MEDICAMENTO:** uma prescrição pode indicar vários medicamentos, e um medicamento pode aparecer em várias prescrições. ITEM_PRESCRICAO individualiza cada ocorrência, inclusive quando o mesmo medicamento aparece mais de uma vez na mesma prescrição com orientações distintas.

3. **DOSE ↔ USUARIO (destinatário):** uma dose pode originar lembretes destinados a diferentes usuários, e um usuário pode receber lembretes referentes a várias doses. A entidade LEMBRETE representa cada envio, identificando a dose, o destinatário, o canal e o estado do envio.

## 3. Restrições de Integridade e Regras de Domínio do MER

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

