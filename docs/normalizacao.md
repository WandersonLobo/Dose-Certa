# Normalização do Banco de Dados (`0FN → 1FN → 2FN → 3FN`)

Este documento apresenta o processo completo de normalização do sistema **Dose Certa**, partindo de estruturas iniciais não normalizadas (**0FN**) e aplicando sucessivamente os critérios da **Primeira Forma Normal (1FN)**, **Segunda Forma Normal (2FN)** e **Terceira Forma Normal (3FN)**.

---

##  Visão Geral da Progressão

| Forma Normal | Critério Principal | Problema Resolvido|
| :--- | :--- | :--- |
| **0FN** | Estrutura bruta, sem restrições de atomicidade. | Presença de grupos repetitivos aninhados (cuidadores, itens da prescrição, versões de orientação, horários, registros de dose e lembretes) e mistura de entidades distintas na mesma ficha. |
| **1FN** | Atributos atômicos; eliminação de grupos repetitivos e atributos multivalorados. | Cada ocorrência de grupo repetitivo passa a ocupar uma tupla própria em relação separada, eliminando listas internas como `{horarios}` e `{cuidadores}`. |
| **2FN** | Estar na 1FN + eliminar **dependências funcionais parciais** (atributos não-chave dependendo de apenas parte de uma chave primária composta). | Separação de atributos que dependiam apenas de `id_item`, `id_prescricao` ou `id_medicamento` em chaves compostas como `(id_item, numero_versao)` e `(id_prescricao, id_item)`. |
| **3FN** | Estar na 2FN + eliminar **dependências funcionais transitivas** (atributos não-chave determinando outros atributos não-chave). | Separação de `USUARIO`, `TRATAMENTO`, `PRESCRICAO`, `MEDICAMENTO` e `DOSE` para eliminar redundância de dados de cadastro (nome, e-mail, princípio ativo, dados do tratamento) repetidos em múltiplas linhas. |

---

##  Modelagem Inicial Não Normalizada (`0FN`)

---

### **1. `CADASTRO_PACIENTE`**
> Agrupa dados do paciente, do usuário titular (se houver), do usuário cadastrador e o grupo repetitivo `{cuidadores_autorizados}`.

| `id_paciente` | `nome_paciente` | `data_nascimento` | `cpf` | `sexo` | `recebe_lembretes_paciente` | `id_usuario_titular` | `nome_titular` | `email_titular` | `senha_hash_titular` | `telefone_titular` | `data_cadastro_titular` | `id_usuario_cadastrador` | `nome_cadastrador` | `email_cadastrador` | `senha_hash_cadastrador` | `telefone_cadastrador` | `data_cadastro_cadastrador` | `id_autorizacao` | `id_usuario_cuidador` | `nome_cuidador` | `email_cuidador` | `senha_hash_cuidador` | `telefone_cuidador` | `data_cadastro_cuidador` | `data_concessao` | `data_revogacao` | `recebe_lembretes_cuidador` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **2. `PLANO_PRESCRICAO`**
> Agrupa dados do tratamento, da prescrição e a árvore aninhada de `{itens_prescricao}`, `{orientacoes}` e `{horarios}`.

| `id_tratamento` | `id_paciente` | `nome_tratamento` | `descricao_tratamento` | `data_inicio` | `data_fim_prevista` | `status_tratamento` | `data_interrupcao` | `motivo_interrupcao` | `id_usuario_interrupcao` | `id_prescricao` | `data_prescricao` | `nome_profissional` | `registro_profissional` | `observacoes` | `id_usuario_registro_prescricao` | `id_item` | `id_medicamento` | `nome_medicamento` | `principio_ativo` | `forma_farmaceutica` | `concentracao` | `id_usuario_cadastro_med` | `doses_geradas_ate` | `numero_versao` | `quantidade_dose` | `unidade` | `intervalo_dias` | `data_inicio_uso` | `data_fim_uso` | `data_hora_registro` | `motivo_alteracao` | `id_usuario_registro_orientacao` | `hora` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **3. `ACOMPANHAMENTO_DOSE`**
> Agrupa cada dose programada com os grupos repetitivos `{registros_dose}` *(eventos)* e `{lembretes}` *(notificações)*.

| `id_dose` | `id_item` | `numero_versao` | `data_hora_prevista` | `status_dose` | `id_registro` | `tipo` | `data_hora_evento` | `data_hora_administracao` | `novo_horario` | `id_usuario_registro_dose` | `nome_usuario_registro_dose` | `email_usuario_registro_dose` | `id_lembrete` | `id_usuario_destinatario` | `nome_destinatario` | `email_destinatario` | `data_hora_envio` | `canal` | `status_envio` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

## Passagem `0FN → 1FN` (Atomicidade e Remoção de Grupos Repetitivos)

### Por que a transição é necessária?
As estruturas em `0FN` violam a **1FN** porque armazenam coleções de valores dentro de uma única célula/tupla (`{cuidadores_autorizados}`, `{itens_prescricao}`, `{orientacoes}`, `{horarios}`, `{registros_dose}`, `{lembretes}`). Isso impede a indexação individual, dificulta consultas relacionais (como verificar se um horário específico já passou ou se uma autorização está ativa) e gera registros de tamanho variável.

### Como foi feita a decomposição
Cada grupo repetitivo foi extraído para uma tabela própria, levando consigo a chave do elemento pai para preservar o vínculo. Todos os atributos passam a ser **atômicos**.

---

### **1. `PACIENTE`**
> PK: `id_paciente`.

| `id_paciente` **(PK)** | `nome_paciente` | `data_nascimento` | `cpf` | `sexo` | `recebe_lembretes_paciente` | `id_usuario_titular` | `nome_titular` | `email_titular` | `senha_hash_titular` | `telefone_titular` | `data_cadastro_titular` | `id_usuario_cadastrador` | `nome_cadastrador` | `email_cadastrador` | `senha_hash_cadastrador` | `telefone_cadastrador` | `data_cadastro_cadastrador` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **2. `AUTORIZACAO`**
> PK composta: `(id_paciente, id_autorizacao)`.

| `id_paciente` **(PK)** | `id_autorizacao` **(PK)** | `id_usuario_cuidador` | `nome_cuidador` | `email_cuidador` | `senha_hash_cuidador` | `telefone_cuidador` | `data_cadastro_cuidador` | `data_concessao` | `data_revogacao` | `recebe_lembretes_cuidador` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **3. `TRATAMENTO_PRESCRICAO`**
> PK: `id_prescricao`.

| `id_prescricao` **(PK)** | `id_tratamento` | `id_paciente` | `nome_tratamento` | `descricao_tratamento` | `data_inicio` | `data_fim_prevista` | `status_tratamento` | `data_interrupcao` | `motivo_interrupcao` | `id_usuario_interrupcao` | `data_prescricao` | `nome_profissional` | `registro_profissional` | `observacoes` | `id_usuario_registro_prescricao` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **4. `ITEM_MEDICAMENTO`**
> PK composta: `(id_prescricao, id_item)`.

| `id_prescricao` **(PK)** | `id_item` **(PK)** | `id_medicamento` | `nome_medicamento` | `principio_ativo` | `forma_farmaceutica` | `concentracao` | `id_usuario_cadastro_med` | `doses_geradas_ate` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **5. `ORIENTACAO`**
> PK composta: `(id_item, numero_versao)`.

| `id_item` **(PK)** | `numero_versao` **(PK)** | `id_prescricao` | `id_medicamento` | `doses_geradas_ate` | `quantidade_dose` | `unidade` | `intervalo_dias` | `data_inicio_uso` | `data_fim_uso` | `data_hora_registro` | `motivo_alteracao` | `id_usuario_registro_orientacao` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **6. `HORARIO_ORIENTACAO`**
> PK composta: `(id_item, numero_versao, hora)`.

| `id_item` **(PK)** | `numero_versao` **(PK)** | `hora` **(PK)** |
| :--- | :--- | :--- |

---

### **7. `DOSE`**
> PK: `id_dose`.

| `id_dose` **(PK)** | `id_item` | `numero_versao` | `data_hora_prevista` | `status_dose` |
| :--- | :--- | :--- | :--- | :--- |

---

### **8. `REGISTRO_DOSE`**
> PK: `id_registro`.

| `id_registro` **(PK)** | `id_dose` | `tipo` | `data_hora_evento` | `data_hora_administracao` | `novo_horario` | `id_usuario_registro_dose` | `nome_usuario_registro_dose` | `email_usuario_registro_dose` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **9. `LEMBRETE`**
> PK: `id_lembrete`.

| `id_lembrete` **(PK)** | `id_dose` | `id_usuario_destinatario` | `nome_destinatario` | `email_destinatario` | `data_hora_envio` | `canal` | `status_envio` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

> **Resultado da 1FN:** Todos os atributos agora são atômicos e não há grupos repetitivos. Contudo, as relações com chave primária composta ainda apresentam **dependências parciais**, e várias tabelas carregam dados redundantes por **dependência transitiva**.

---

## 2. Passagem `1FN → 2FN` (Eliminação de Dependências Parciais)

### Por que a transição é necessária?
Uma relação está na **2FN** quando está na 1FN e **nenhum atributo não-chave depende apenas de parte da chave primária** (isto é, não há dependência funcional parcial em chaves compostas). Tabelas com chave simples (`PACIENTE`, `TRATAMENTO_PRESCRICAO`, `DOSE`, `REGISTRO_DOSE`, `LEMBRETE`) já atendem à 2FN por definição. Já as tabelas com chave composta apresentam dependências parciais:

1. **Em `AUTORIZACAO` — PK `(id_paciente, id_autorizacao)`:**
   - Como `id_autorizacao` identifica unicamente cada autorização (`id_autorizacao → id_paciente, id_usuario_cuidador, data_concessao, data_revogacao, recebe_lembretes`), manter `id_paciente` na PK é redundante. Adota-se `id_autorizacao` como PK simples.
2. **Em `ITEM_MEDICAMENTO` — PK `(id_prescricao, id_item)`:**
   - `id_item` já individualiza cada item prescrito (`id_item → id_prescricao, id_medicamento, doses_geradas_ate`), logo `id_prescricao` na PK gera dependência parcial. Adota-se `id_item` como PK simples em `ITEM_PRESCRICAO_2FN`.
3. **Em `ORIENTACAO` — PK `(id_item, numero_versao)`:**
   - **Dependência parcial detectada:** `id_item → id_prescricao, id_medicamento, doses_geradas_ate`. Esses atributos não variam entre versões de uma mesma orientação; mantê-los em `ORIENTACAO` causaria anomalia de atualização (alterar `doses_geradas_ate` exigiria editar todas as versões) e de inserção.
   - **Dependência total preservada:** `quantidade_dose`, `unidade`, `intervalo_dias`, `data_inicio_uso`, `data_fim_uso`, `data_hora_registro`, `motivo_alteracao` e `id_usuario_registro` dependem integralmente de `(id_item, numero_versao)`.
4. **Em `HORARIO_ORIENTACAO` — PK `(id_item, numero_versao, hora)`:**
   - Não possui atributos não-chave; portanto, já está em 2FN.

### Tabelas Resultantes na `2FN`

---

### **1. `PACIENTE`**
> inalterada da 1FN — PK simples `id_paciente`.

| `id_paciente` **(PK)** | `nome_paciente` | `data_nascimento` | `cpf` | `sexo` | `recebe_lembretes_paciente` | `id_usuario_titular` | `nome_titular` | `email_titular` | `senha_hash_titular` | `telefone_titular` | `data_cadastro_titular` | `id_usuario_cadastrador` | `nome_cadastrador` | `email_cadastrador` | `senha_hash_cadastrador` | `telefone_cadastrador` | `data_cadastro_cadastrador` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **2. `AUTORIZACAO`**
> corrigida: PK simples `id_autorizacao`.

| `id_autorizacao` **(PK)** | `id_paciente` | `id_usuario_cuidador` | `nome_cuidador` | `email_cuidador` | `senha_hash_cuidador` | `telefone_cuidador` | `data_cadastro_cuidador` | `data_concessao` | `data_revogacao` | `recebe_lembretes_cuidador` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **3. `TRATAMENTO_PRESCRICAO`**
> inalterada da 1FN — PK simples `id_prescricao`.

| `id_prescricao` **(PK)** | `id_tratamento` | `id_paciente` | `nome_tratamento` | `descricao_tratamento` | `data_inicio` | `data_fim_prevista` | `status_tratamento` | `data_interrupcao` | `motivo_interrupcao` | `id_usuario_interrupcao` | `data_prescricao` | `nome_profissional` | `registro_profissional` | `observacoes` | `id_usuario_registro_prescricao` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **4. `ITEM_PRESCRICAO`**
> corrigida: PK simples `id_item`.

| `id_item` **(PK)** | `id_prescricao` | `id_medicamento` | `nome_medicamento` | `principio_ativo` | `forma_farmaceutica` | `concentracao` | `id_usuario_cadastro_med` | `doses_geradas_ate` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **5. `ORIENTACAO`**
> corrigida: removidas `id_prescricao`, `id_medicamento` e `doses_geradas_ate`.

| `id_item` **(PK)** | `numero_versao` **(PK)** | `quantidade_dose` | `unidade` | `intervalo_dias` | `data_inicio_uso` | `data_fim_uso` | `data_hora_registro` | `motivo_alteracao` | `id_usuario_registro_orientacao` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **6. `HORARIO_ORIENTACAO`**
> inalterada — PK composta `(id_item, numero_versao, hora)`.

| `id_item` **(PK)** | `numero_versao` **(PK)** | `hora` **(PK)** |
| :--- | :--- | :--- |

---

### **7. `DOSE`**
> inalterada da 1FN — PK simples `id_dose`.

| `id_dose` **(PK)** | `id_item` | `numero_versao` | `data_hora_prevista` | `status_dose` |
| :--- | :--- | :--- | :--- | :--- |

---

### **8. `REGISTRO_DOSE`**
> inalterada da 1FN — PK simples `id_registro`.

| `id_registro` **(PK)** | `id_dose` | `tipo` | `data_hora_evento` | `data_hora_administracao` | `novo_horario` | `id_usuario_registro_dose` | `nome_usuario_registro_dose` | `email_usuario_registro_dose` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **9. `LEMBRETE`**
> inalterada da 1FN — PK simples `id_lembrete`.

| `id_lembrete` **(PK)** | `id_dose` | `id_usuario_destinatario` | `nome_destinatario` | `email_destinatario` | `data_hora_envio` | `canal` | `status_envio` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

> **Resultado da 2FN:** Todas as dependências parciais foram eliminadas. Cada atributo não-chave depende da chave primária completa de sua tabela.

---

## 5. Passagem `2FN → 3FN` (Eliminação de Dependências Transitivas)

### Por que a transição é necessária?
Uma relação está na **3FN** quando está na 2FN e **nenhum atributo não-chave depende transitivamente da chave primária** (ou seja, não existem dependências `PK → A → B` em que `A` e `B` sejam atributos não-chave). As tabelas em `2FN` ainda apresentam dependências transitivas que geram redundância e anomalias:

1. **Extração de `USUARIO`:**
   - Em `PACIENTE`: `id_paciente → id_usuario_titular → (nome_titular, email_titular, ...)` e `id_paciente → id_usuario_cadastrador → (nome_cadastrador, email_cadastrador, ...)`.
   - Em `AUTORIZACAO`: `id_autorizacao → id_usuario_cuidador → (nome_cuidador, email_cuidador, ...)`.
   - Em `REGISTRO_DOSE`: `id_registro → id_usuario_registro_dose → (nome_usuario_registro_dose, email_usuario_registro_dose)`.
   - Em `LEMBRETE`: `id_lembrete → id_usuario_destinatario → (nome_destinatario, email_destinatario)`.
   - **Correção:** Extrai-se **`USUARIO`**, mantendo apenas as respectivas chaves estrangeiras (`FK`) nas demais tabelas.
2. **Separação entre `TRATAMENTO` e `PRESCRICAO`:**
   - Em `TRATAMENTO_PRESCRICAO`: `id_prescricao → id_tratamento → (id_paciente, nome_tratamento, descricao_tratamento, data_inicio, data_fim_prevista, status_tratamento, data_interrupcao, motivo_interrupcao, id_usuario_interrupcao)`.
   - **Correção:** Separa-se em **`TRATAMENTO`** (`PK: id_tratamento`) e **`PRESCRICAO`** (`PK: id_prescricao`, `FK: id_tratamento`), permitindo inclusive tratamentos `planejado` sem prescrições .
3. **Extração de `MEDICAMENTO`:**
   - Em `ITEM_PRESCRICAO`: `id_item → id_medicamento → (nome_medicamento, principio_ativo, forma_farmaceutica, concentracao, id_usuario_cadastro_med)`.
   - **Correção:** Extrai-se o catálogo **`MEDICAMENTO`** (`UK: (nome, forma_farmaceutica, concentracao)`), deixando apenas `id_medicamento` como `FK` em **`ITEM_PRESCRICAO`**.

### Tabelas Finais Resultantes na `3FN` (12 Entidades)

---

### **1. `USUARIO`**
> Extraída das dependências transitivas de usuário — `PK`: `id_usuario`; `UK`: `email`.

| `id_usuario` **(PK)** | `nome` | `email` **(UK)** | `senha_hash` | `telefone` | `data_cadastro` |
| :--- | :--- | :--- | :--- | :--- | :--- |

---

### **2. `PACIENTE`**
> Referencia `USUARIO` via `id_usuario` e `id_usuario_cadastrador` — `PK`: `id_paciente`; `UK`: `cpf`, `id_usuario`.

| `id_paciente` **(PK)** | `nome` | `data_nascimento` | `cpf` **(UK)** | `sexo` | `recebe_lembretes` | `id_usuario` **(FK, UK)** | `id_usuario_cadastrador` **(FK)** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **3. `AUTORIZACAO`**
> Referencia `PACIENTE` e `USUARIO` (cuidador) — `PK`: `id_autorizacao`.

| `id_autorizacao` **(PK)** | `id_paciente` **(FK)** | `id_usuario_cuidador` **(FK)** | `data_concessao` | `data_revogacao` | `recebe_lembretes` |
| :--- | :--- | :--- | :--- | :--- | :--- |

---

### **4. `MEDICAMENTO`**
> Catálogo compartilhado extraído de `ITEM_PRESCRICAO` — `PK`: `id_medicamento`; `UK`: `(nome, forma_farmaceutica, concentracao)`.

| `id_medicamento` **(PK)** | `nome` **(UK)** | `principio_ativo` | `forma_farmaceutica` **(UK)** | `concentracao` **(UK)** | `id_usuario_cadastro` **(FK)** |
| :--- | :--- | :--- | :--- | :--- | :--- |

---

### **5. `TRATAMENTO`**
> Separado de `PRESCRICAO` — `PK`: `id_tratamento`.

| `id_tratamento` **(PK)** | `id_paciente` **(FK)** | `nome` | `descricao` | `data_inicio` | `data_fim_prevista` | `status` | `data_interrupcao` | `motivo_interrupcao` | `id_usuario_interrupcao` **(FK)** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **6. `PRESCRICAO`**
> Referencia `TRATAMENTO` via `id_tratamento` — `PK`: `id_prescricao`.

| `id_prescricao` **(PK)** | `id_tratamento` **(FK)** | `data_prescricao` | `nome_profissional` | `registro_profissional` | `observacoes` | `id_usuario_registro` **(FK)** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **7. `ITEM_PRESCRICAO`**
> Mantém apenas `id_medicamento` como `FK` — `PK`: `id_item`.

| `id_item` **(PK)** | `id_prescricao` **(FK)** | `id_medicamento` **(FK)** | `doses_geradas_ate` |
| :--- | :--- | :--- | :--- |

---

### **8. `ORIENTACAO`**
> Entidade fraca — `PK` composta: `(id_item, numero_versao)`.

| `id_item` **(PK, FK)** | `numero_versao` **(PK)** | `quantidade_dose` | `unidade` | `intervalo_dias` | `data_inicio_uso` | `data_fim_uso` | `data_hora_registro` | `motivo_alteracao` | `id_usuario_registro` **(FK)** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **9. `HORARIO_ORIENTACAO`**
> Entidade fraca — `PK` composta: `(id_item, numero_versao, hora)`.

| `id_item` **(PK, FK)** | `numero_versao` **(PK, FK)** | `hora` **(PK)** |
| :--- | :--- | :--- |

---

### **10. `DOSE`**
> Referencia a versão exata da orientação via `(id_item, numero_versao)` — `PK`: `id_dose`.

| `id_dose` **(PK)** | `id_item` **(FK)** | `numero_versao` **(FK)** | `data_hora_prevista` | `status` |
| :--- | :--- | :--- | :--- | :--- |

---

### **11. `REGISTRO_DOSE`**
> Referencia `DOSE` e `USUARIO` apenas por `FK` — `PK`: `id_registro`.

| `id_registro` **(PK)** | `id_dose` **(FK)** | `tipo` | `data_hora_evento` | `data_hora_administracao` | `novo_horario` | `id_usuario` **(FK)** |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |

---

### **12. `LEMBRETE`**
> Referencia `DOSE` e `USUARIO` (destinatário) apenas por `FK` — `PK`: `id_lembrete`.

| `id_lembrete` **(PK)** | `id_dose` **(FK)** | `id_usuario_destinatario` **(FK)** | `data_hora_envio` | `canal` | `status_envio` |
| :--- | :--- | :--- | :--- | :--- | :--- |

---

# Dependências Funcionais (DFs)

Abaixo estão formalizadas as dependências funcionais de todas as **12 tabelas finais**, comprovando que em cada uma delas todo atributo não-chave depende funcionalmente apenas da chave primária (e eventuais chaves candidatas `UK`), sem dependências parciais ou transitivas.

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
| `cpf` | `id_paciente`, `nome`, `data_nascimento`, `sexo`, `recebe_lembretes`, `id_usuario`, `id_usuario_cadastrador` |
| `id_usuario` | `id_paciente`, `nome`, `data_nascimento`, `cpf`, `sexo`, `recebe_lembretes`, `id_usuario_cadastrador` |

> **Observação:** `cpf` e `id_usuario` são opcionais (`NULL`), mas determinam a linha quando preenchidos por possuírem restrição `UNIQUE`.

---

### 3. `AUTORIZACAO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_autorizacao` | `id_paciente`, `id_usuario_cuidador`, `data_concessao`, `data_revogacao`, `recebe_lembretes` |

> **Observação:** `(id_paciente, id_usuario_cuidador)` não é determinante porque autorizações revogadas são mantidas no histórico, permitindo múltiplas ocorrências do mesmo par ao longo do tempo (apenas uma ativa com `data_revogacao IS NULL`, conforme `RI02`).

---

### 4. `MEDICAMENTO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_medicamento` | `nome`, `principio_ativo`, `forma_farmaceutica`, `concentracao`, `id_usuario_cadastro` |
| `(nome, forma_farmaceutica, concentracao)` | `id_medicamento`, `principio_ativo`, `id_usuario_cadastro` |

> **Observação:** `(nome, forma_farmaceutica, concentracao)` forma a `UK` composta do catálogo (`RI04`), e `principio_ativo` é tratado como atributo da apresentação completa (sem dependência parcial por `nome`).

---

### 5. `TRATAMENTO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_tratamento` | `id_paciente`, `nome`, `descricao`, `data_inicio`, `data_fim_prevista`, `status`, `data_interrupcao`, `motivo_interrupcao`, `id_usuario_interrupcao` |

> **Observação:** `status = interrompido` torna obrigatórios `data_interrupcao`, `motivo_interrupcao` e `id_usuario_interrupcao` (`RI05`), mas isso é regra de obrigatoriedade (`NOT NULL` condicional), não dependência funcional.

---

### 6. `PRESCRICAO`

| Determinante | Dependentes |
| :--- | :--- |
| `id_prescricao` | `id_tratamento`, `data_prescricao`, `nome_profissional`, `registro_profissional`, `observacoes`, `id_usuario_registro` |

> **Observação:** `registro_profissional → nome_profissional` só existiria se `registro_profissional` fosse obrigatório e único por profissional; no entanto, o preenchimento de `registro_profissional` é opcional (`NULL`).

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

> **Observação:** `tipo` apenas condiciona a obrigatoriedade de `data_hora_administracao` ou `novo_horario` (`RI10`), sem determinar seus valores; `id_dose` também não é determinante porque uma dose admite múltiplos registros (`0..N`).

---

### 12. `LEMBRETE`

| Determinante | Dependentes |
| :--- | :--- |
| `id_lembrete` | `id_dose`, `id_usuario_destinatario`, `data_hora_envio`, `canal`, `status_envio` |
