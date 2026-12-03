# MER (Modelo Entidade-Relacionamento)

**Legenda:** **PK** = chave primária; **FK** = chave estrangeira; **UK** = chave única; *(fraca)* = entidade fraca; *(dependente)* = entidade cuja identificação depende de outra entidade.

## 1. Entidades e atributos

| # | Entidade | Identificador conceitual | Atributos | Observações |
|---|---|---|---|---|
| 1 | **USUARIO** | Identificação do usuário | **PK** id_usuario; nome; email (único); senha_hash; telefone; data_cadastro | Conta de acesso de uma pessoa que pode atuar como paciente, cuidador ou ambos (RF01). |
| 2 | **PACIENTE** | Identificação do paciente | **PK** id_paciente; nome; data_nascimento; cpf (opcional, único); sexo (opcional); recebe_lembretes; **FK** id_usuario (opcional, único); **FK** id_usuario_cadastrador | Pessoa que recebe o tratamento, com ou sem conta própria (RF03). `id_usuario` nulo = paciente sem conta. O vínculo posterior é um UPDATE desse campo (RF04). O usuário que cadastrou o paciente permanece identificável. |
| 3 | **AUTORIZACAO** | Identificação da autorização | **PK** id_autorizacao; **FK** id_paciente; **FK** id_usuario_cuidador; data_concessao; data_revogacao (nula = ativa); recebe_lembretes | Permissão para um usuário acompanhar um paciente como cuidador. Entidade associativa N:M entre Paciente e Usuário (RF05 a RF09). |
| 4 | **MEDICAMENTO** | Identificação do medicamento | **PK** id_medicamento; nome; principio_ativo; forma_farmaceutica; concentracao; **FK** id_usuario_cadastro | Catálogo compartilhado de medicamentos (RF10 a RF12). A combinação de nome, forma farmacêutica e concentração identifica conceitualmente uma apresentação do medicamento. |
| 5 | **TRATAMENTO** | Identificação do tratamento | **PK** id_tratamento; **FK** id_paciente; nome; descricao; data_inicio; data_fim_prevista (nula = indeterminado); status; data_interrupcao; motivo_interrupcao; **FK** id_usuario_interrupcao | Acompanhamento medicamentoso de um paciente. Pode ser interrompido, informando data, motivo e responsável (RF13, RF14, RF21). |
| 6 | **PRESCRICAO** | Identificação da prescrição | **PK** id_prescricao; **FK** id_tratamento; data_prescricao; nome_profissional (opcional); registro_profissional (opcional); observacoes; **FK** id_usuario_registro | Conjunto de orientações recebidas para um tratamento, com identificação do profissional e do usuário responsável pelo registro (RF15, RF16). |
| 7 | **ITEM_PRESCRICAO** | Identificação do item | **PK** id_item; **FK** id_prescricao; **FK** id_medicamento; doses_geradas_ate | Entidade associativa N:M entre Prescrição e Medicamento (RF17). Representa uma ocorrência individual de um medicamento numa prescrição, permitindo que o mesmo medicamento apareça mais de uma vez com orientações distintas. `doses_geradas_ate` controla a janela de 7 dias (RF23). |
| 8 | **ORIENTACAO** *(fraca)* | Número da versão (identificador parcial no item) | **PK, FK** id_item; **PK** numero_versao; quantidade_dose; unidade; intervalo_dias; data_inicio_uso; data_fim_uso; data_hora_registro; motivo_alteracao; **FK** id_usuario_registro | Representa uma versão das instruções de uso de um item (RF18, RF19, RF20, RF36). Sua identificação depende do ITEM_PRESCRICAO ao qual pertence, juntamente com o número da versão. Chave composta: (`id_item`, `numero_versao`). |
| 9 | **HORARIO_ORIENTACAO** *(dependente)* | Hora (identificador parcial na orientação) | **PK, FK** id_item; **PK, FK** numero_versao; **PK** hora | Representa um dos horários previstos para uma versão da orientação (RF18). Sua identificação depende da ORIENTACAO à qual pertence, juntamente com a hora. Chave composta: (`id_item`, `numero_versao`, `hora`). |
| 10 | **DOSE** | Identificação da dose | **PK** id_dose; **FK** (id_item, numero_versao); data_hora_prevista; status | Ocorrência programada segundo uma versão específica da orientação (RF22 a RF24, RF29, RF34). Status: programada, tomada, adiada, esquecida ou cancelada. |
| 11 | **REGISTRO_DOSE** | Identificação do registro | **PK** id_registro; **FK** id_dose; tipo (tomada, esquecida, adiada); data_hora_evento; data_hora_administracao (nula); novo_horario (nulo); **FK** id_usuario (nulo = sistema) | Evento registrado para uma dose, como tomada, esquecimento ou adiamento. Mantém o histórico de eventos e identifica o usuário responsável pelo registro (RF25 a RF28, RF30, RF35). |
| 12 | **LEMBRETE** | Identificação do lembrete | **PK** id_lembrete; **FK** id_dose; **FK** id_usuario_destinatario; data_hora_envio; canal; status_envio | Aviso referente a uma dose e destinado a um usuário. Entidade associativa entre Dose e Usuário (RF31 a RF33). |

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
| USUARIO | realiza | REGISTRO_DOSE | 1 | 0..N | Cada evento identifica um usuário responsável ou o sistema; um usuário pode registrar vários eventos. |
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

## 3. Regras de negócio

| ID | Regra |
|---|---|
| RN01 | `PACIENTE.id_usuario` é opcional e único: um paciente pode existir sem conta própria, e um usuário tem no máximo um perfil de paciente. O vínculo posterior de uma conta ao paciente atualiza esse campo, sem criar outro paciente. O usuário que cadastrou o paciente permanece identificado. |
| RN02 | Só pode haver uma autorização ativa (`data_revogacao` nula) por par (paciente, cuidador). Uma autorização vigente permite ao cuidador acompanhar os dados do paciente; a revogação impede novos acessos, conservando os registros já realizados. |
| RN03 | O cuidador não pode ser o próprio usuário vinculado ao paciente. |
| RN04 | Só o usuário vinculado ao paciente ou um cuidador com autorização ativa pode consultar ou registrar dados do paciente. Pacientes sem conta própria são acompanhados pelo usuário que os cadastrou, conforme as permissões definidas pelo sistema. |
| RN05 | `data_fim_prevista` deve ser maior ou igual a `data_inicio` no tratamento, e `data_fim_uso` deve ser maior ou igual a `data_inicio_uso` na orientação. Datas de término podem ser nulas quando o período for indeterminado. |
| RN06 | A interrupção do tratamento exige data, motivo e responsável. A interrupção ou conclusão cancela as doses futuras pendentes, sem apagar doses passadas nem registros existentes. |
| RN07 | A orientação vigente é a de maior `numero_versao` para cada item. Toda alteração gera uma nova versão, preservando as anteriores, e exige identificação do usuário responsável e data/hora do registro. Cada versão deve definir pelo menos um horário previsto. |
| RN08 | `tipo = tomada` exige `data_hora_administracao`; `tipo = adiada` exige `novo_horario`. Uma dose pode ter vários eventos de adiamento, mas no máximo uma administração efetiva. |
| RN09 | Não há exclusão física de registros clínicos: utiliza-se status ou data de revogação, preservando o histórico de tratamentos, doses, eventos e autorizações. |
| RN10 | O sistema é organizacional: registra orientações recebidas, sem diagnosticar, prescrever, recomendar medicamentos ou alterar doses por conta própria. |
| RN11 | Um tratamento planejado pode ter zero prescrições. Para passar ao estado em andamento, precisa possuir pelo menos uma prescrição. Cada prescrição registrada deve conter pelo menos um item. |
| RN12 | Um medicamento é distinguido conceitualmente pela combinação de nome, forma farmacêutica e concentração. Quantidade, frequência, horários e período de uso pertencem à orientação do item, não ao medicamento do catálogo. |
| RN13 | Cada item de prescrição deve possuir pelo menos uma orientação. Alterações nas instruções geram novas versões, sem sobrescrever as anteriores. |
| RN14 | Cada dose deve estar vinculada à versão específica da orientação que a originou. Alterações na orientação afetam as doses futuras pertinentes, preservando doses passadas e registros já realizados. |
| RN15 | Uma dose ainda pendente 24 horas após o horário previsto, sem administração registrada, é classificada como esquecida. Uma tomada posterior deve guardar o horário real da administração. |
| RN16 | Lembretes não são enviados para doses já administradas ou canceladas. O destinatário deve ser o paciente com conta própria ou um cuidador com autorização vigente. Envios já realizados permanecem registrados. |
| RN17 | A combinação de nome, forma farmacêutica e concentração do medicamento deve ser única no catálogo, evitando duplicidade da mesma apresentação. |

