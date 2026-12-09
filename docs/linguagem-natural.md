## Consultas em linguagem natural

As consultas abaixo mostram perguntas que o banco de dados do Dose Certa deve ser capaz de responder.

1. **Doses pendentes de hoje:** quais doses de um determinado paciente estão programadas para hoje e ainda não foram tomadas, com o nome do medicamento e o horário previsto?
   *(Tabelas: PACIENTE, TRATAMENTO, PRESCRICAO, ITEM_PRESCRICAO, MEDICAMENTO, DOSE — filtro: `DOSE.status = 'programada'`)*

2. **Adesão ao tratamento:** nos últimos 30 dias, quantas doses cada paciente tomou no horário, tomou com atraso e esqueceu?
   *(Tabelas: PACIENTE, TRATAMENTO, PRESCRICAO, ITEM_PRESCRICAO, DOSE — agrupamento por `DOSE.status`)*

3. **Pacientes acompanhados por um cuidador:** quais pacientes um determinado cuidador acompanha atualmente, ou seja, com autorização ainda não revogada?
   *(Tabelas: USUARIO, AUTORIZACAO, PACIENTE — filtro: `data_revogacao IS NULL`)*

4. **Medicamentos em uso:** quais medicamentos, com dose, unidade e horários da orientação vigente, fazem parte dos tratamentos em andamento de um determinado paciente?
   *(Tabelas: PACIENTE, TRATAMENTO, PRESCRICAO, ITEM_PRESCRICAO, MEDICAMENTO, ORIENTACAO, HORARIO_ORIENTACAO — filtro: `TRATAMENTO.status = 'em_andamento'` e maior `numero_versao`)*

5. **Histórico de alterações de orientação:** quais foram as versões da orientação de um determinado medicamento prescrito, com data, motivo da alteração e usuário responsável pelo registro?
   *(Tabelas: ITEM_PRESCRICAO, MEDICAMENTO, ORIENTACAO, USUARIO)*