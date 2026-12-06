# Esquema Relacional

**Legenda:** `PK` = Chave Primária; `FK` = Chave Estrangeira; `UK` = Chave Única (`UNIQUE`); `NULL` = valor opcional.

---

### 1. `USUARIO`
| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_usuario` | `PK` | — | Identificador único do usuário. |
| `nome` | — | — | — |
| `email` | `UK` | — | Restrição `UNIQUE`. |
| `senha_hash` | — | — | — |
| `telefone` | — | — | — |
| `data_cadastro` | — | — | — |

---

### 2. `PACIENTE`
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

---

### 3. `AUTORIZACAO`
> **Regra da tabela:** Deve existir apenas uma autorização ativa (`data_revogacao IS NULL`) por par `(id_paciente, id_usuario_cuidador)`.

| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_autorizacao` | `PK` | — | Identificador único da autorização. |
| `id_paciente` | `FK` | `PACIENTE(id_paciente)` | — |
| `id_usuario_cuidador` | `FK` | `USUARIO(id_usuario)` | — |
| `data_concessao` | — | — | — |
| `data_revogacao` | — | — | `NULL` indica autorização ativa. |
| `recebe_lembretes` | — | — | — |

---

### 4. `MEDICAMENTO`
> **Regra da tabela:** Catálogo compartilhado com restrição composta `UNIQUE (nome, forma_farmaceutica, concentracao)`.

| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_medicamento` | `PK` | — | Identificador único do medicamento. |
| `nome` | `UK` | — | Compõe a chave única composta. |
| `principio_ativo` | — | — | — |
| `forma_farmaceutica` | `UK` | — | Compõe a chave única composta. |
| `concentracao` | `UK` | — | Compõe a chave única composta. |
| `id_usuario_cadastro` | `FK` | `USUARIO(id_usuario)` | — |

---

### 5. `TRATAMENTO`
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

---

### 6. `PRESCRICAO`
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

---

### 7. `ITEM_PRESCRICAO`
> **Observação:** Tabela derivada da entidade associativa entre `PRESCRICAO` e `MEDICAMENTO`.

| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_item` | `PK` | — | Identificador único do item prescrito. |
| `id_prescricao` | `FK` | `PRESCRICAO(id_prescricao)` | — |
| `id_medicamento` | `FK` | `MEDICAMENTO(id_medicamento)` | — |
| `doses_geradas_ate` | — | — | — |

---

### 8. `ORIENTACAO`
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

---

### 9. `HORARIO_ORIENTACAO`
> **Observação:** Tabela derivada de entidade fraca. Chave primária composta `(id_item, numero_versao, hora)` e chave estrangeira composta `(id_item, numero_versao) → ORIENTACAO(id_item, numero_versao)`.

| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_item` | `PK`, `FK` | `ORIENTACAO(id_item, numero_versao)` | Compõe a PK e a FK composta. |
| `numero_versao` | `PK`, `FK` | `ORIENTACAO(id_item, numero_versao)` | Compõe a PK e a FK composta. |
| `hora` | `PK` | — | Identificador parcial; compõe a PK composta. |

---

### 10. `DOSE`
> **Observação:** A FK composta `(id_item, numero_versao) → ORIENTACAO(id_item, numero_versao)` identifica a versão exata da orientação que originou a dose.

| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_dose` | `PK` | — | Identificador único da dose. |
| `id_item` | `FK` | `ORIENTACAO(id_item, numero_versao)` | Compõe a FK composta. |
| `numero_versao` | `FK` | `ORIENTACAO(id_item, numero_versao)` | Compõe a FK composta. |
| `data_hora_prevista` | — | — | — |
| `status` | — | — | — |

---

### 11. `REGISTRO_DOSE`
| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_registro` | `PK` | — | Identificador único do evento da dose. |
| `id_dose` | `FK` | `DOSE(id_dose)` | — |
| `tipo` | — | — | Define a obrigatoriedade dos horários adicionais. |
| `data_hora_evento` | — | — | — |
| `data_hora_administracao` | — | — | `NULL` (obrigatório quando `tipo = tomada`). |
| `novo_horario` | — | — | `NULL` (obrigatório quando `tipo = adiada`). |
| `id_usuario` | `FK` | `USUARIO(id_usuario)` | `NULL` quando o evento é registrado pelo sistema. |

---

### 12. `LEMBRETE`
> **Observação:** Representa o envio de um lembrete referente a uma dose para um usuário.

| Coluna | Chave | Referência (FK) | Restrições / Observações |
| :--- | :---: | :--- | :--- |
| `id_lembrete` | `PK` | — | Identificador único do lembrete. |
| `id_dose` | `FK` | `DOSE(id_dose)` | — |
| `id_usuario_destinatario` | `FK` | `USUARIO(id_usuario)` | — |
| `data_hora_envio` | — | — | `NULL` enquanto não houver envio. |
| `canal` | — | — | — |
| `status_envio` | — | — | — |

---

## Observações gerais

- Todas as tabelas possuem suas respectivas chaves primárias (`PK`).
- As chaves estrangeiras (`FK`) garantem a integridade referencial entre as tabelas.
- `ORIENTACAO` possui chave primária composta por `(id_item, numero_versao)`.
- `HORARIO_ORIENTACAO` possui chave primária composta por `(id_item, numero_versao, hora)`.
- `DOSE` utiliza uma chave estrangeira composta para referenciar a versão específica de `ORIENTACAO`.
- Os atributos opcionais permitem valores `NULL`, conforme indicado nas observações.
- As restrições `UNIQUE` e as regras de integridade complementares devem ser implementadas no banco de dados.
