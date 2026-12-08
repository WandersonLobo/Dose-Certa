# Amostra Mínima de Dados — Dose-Certa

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
