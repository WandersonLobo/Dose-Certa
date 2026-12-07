# Dependências Funcionais (DFs)
---
### 1. `USUARIO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_usuario` | `nome`, `email`, `senha_hash`, `telefone`, `data_cadastro` |
| `email` | `id_usuario`, `nome`, `senha_hash`, `telefone`, `data_cadastro` |

---

### 2. `PACIENTE`

| Determinante | Dependentes |
| :--- | :--- |
| `id_paciente` | `nome`, `data_nascimento`, `cpf`, `sexo`, `recebe_lembretes`, `id_usuario`, `id_usuario_cadastrador` |

> **Observação:** `cpf` e `id_usuario` são opcionais (`NULL`), mas determinam a linha quando preenchidos por possuírem restrição `UNIQUE`.
> 

Determinante | Dependentes
| :--- | :--- |
| `cpf` | `id_paciente`, `nome`, `data_nascimento`, `sexo`, `recebe_lembretes`, `id_usuario`, `id_usuario_cadastrador` |
| `id_usuario` | `id_paciente`, `nome`, `data_nascimento`, `cpf`, `sexo`, `recebe_lembretes`, `id_usuario_cadastrador` |


---

### 3. `AUTORIZACAO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_autorizacao` | `id_paciente`, `id_usuario_cuidador`, `data_concessao`, `data_revogacao`, `recebe_lembretes` |

> **Observação:** `(id_paciente, id_usuario_cuidador)` não é determinante porque autorizações revogadas são mantidas no histórico, permitindo múltiplas ocorrências do mesmo par ao longo do tempo.

---

### 4. `MEDICAMENTO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_medicamento` | `nome`, `principio_ativo`, `forma_farmaceutica`, `concentracao`, `id_usuario_cadastro` |
| `(nome, forma_farmaceutica, concentracao)` | `id_medicamento`, `principio_ativo`, `id_usuario_cadastro` |

> **Observação:** `(nome, forma_farmaceutica, concentracao)` forma a `UK` composta do catálogo, e `principio_ativo` é tratado como atributo da apresentação completa (sem dependência parcial por `nome`).

---

### 5. `TRATAMENTO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_tratamento` | `id_paciente`, `nome`, `descricao`, `data_inicio`, `data_fim_prevista`, `status`, `data_interrupcao`, `motivo_interrupcao`, `id_usuario_interrupcao` |

> **Observação:** `status = interrompido` torna obrigatórios `data_interrupcao`, `motivo_interrupcao` e `id_usuario_interrupcao`, mas isso é regra de obrigatoriedade (`NOT NULL`), não DF.

---

### 6. `PRESCRICAO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_prescricao` | `id_tratamento`, `data_prescricao`, `nome_profissional`, `registro_profissional`, `observacoes`, `id_usuario_registro` |

> **Observação:** `registro_profissional → nome_profissional` só existiria se `registro_profissional` fosse obrigatório e único por profissional, no entanto, não é obrigatório o preenchimento de `registro_profissional`.

---

### 7. `ITEM_PRESCRICAO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_item` | `id_prescricao`, `id_medicamento`, `doses_geradas_ate` |

> **Observação:** `(id_prescricao, id_medicamento)` não é determinante porque o mesmo medicamento pode constar mais de uma vez na mesma prescrição com orientações distintas.

---

### 8. `ORIENTACAO`

| Determinante | Dependentes |
| :--- | :--- |
| `(id_item, numero_versao)` | `quantidade_dose`, `unidade`, `intervalo_dias`, `data_inicio_uso`, `data_fim_uso`, `data_hora_registro`, `motivo_alteracao`, `id_usuario_registro` |

> **Observação:** Não há dependência parcial porque todos os atributos não-chave podem mudar entre versões, dependendo integralmente da chave composta `(id_item, numero_versao)`.

---

### 9. `HORARIO_ORIENTACAO`

- Não possui dependências funcionais não-triviais (todos os atributos compõem a chave primária `(id_item, numero_versao, hora)`).

---

### 10. `DOSE`

| Determinante | Dependentes |
| :--- | :--- |
| `id_dose` | `id_item`, `numero_versao`, `data_hora_prevista`, `status` |

---

### 11. `REGISTRO_DOSE`

| Determinante | Dependentes |
| :--- | :--- |
| `id_registro` | `id_dose`, `tipo`, `data_hora_evento`, `data_hora_administracao`, `novo_horario`, `id_usuario` |

> **Observação:** `tipo` apenas condiciona a obrigatoriedade de `data_hora_administracao` ou `novo_horario`, sem determinar seus valores; `id_dose` também não é determinante porque uma dose admite múltiplos registros.

---

### 12. `LEMBRETE`

| Determinante | Dependentes |
| :--- | :--- |
| `id_lembrete` | `id_dose`, `id_usuario_destinatario`, `data_hora_envio`, `canal`, `status_envio` |
