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
