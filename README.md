# 📋 Management Tasks

Gerenciador de tarefas via terminal desenvolvido em Python. Permite criar, listar e atualizar o status das suas tarefas, com persistência de dados em arquivo JSON.

---

## 🚀 Funcionalidades

- ➕ Adicionar novas tarefas
- 📃 Listar todas as tarefas
- 🔄 Atualizar o status de uma tarefa (`pendente`, `progresso`, `feito`)
- ✅ Listar somente tarefas **concluídas**
- ⏳ Listar somente tarefas **pendentes**
- 🔧 Listar somente tarefas **em progresso**

---

## 🗂️ Estrutura do Projeto

```
MANAGEMENT_TASKS/
├── main.py       # Lógica principal da aplicação
└── task.json     # Arquivo de persistência das tarefas
```

---

## 📦 Pré-requisitos

- Python 3.x (sem dependências externas)

---

## ▶️ Como usar

1. Clone ou baixe o repositório
2. Execute o arquivo principal:

```bash
python main.py
```

3. Selecione uma opção no menu interativo:

```
1 - Adicionar Tarefa
2 - Marcar tarefa como Progresso/Feito
3 - Listar todas as tasks
4 - Listar tarefas feitas
5 - Listar tarefas pendentes
6 - Listar tarefas em progresso
7 - Sair
```

---

## 💾 Estrutura do arquivo `task.json`

Cada tarefa é armazenada com dois campos:

```json
[
    {
        "nome": "Estudar Python",
        "status": "progresso"
    },
    {
        "nome": "Ler",
        "status": "feito"
    }
]
```

**Status disponíveis:** `pendente` | `progresso` | `feito`

---

## 🛠️ Hard Skills utilizadas

| Tecnologia / Conceito        | Uso no projeto                                              |
|-----------------------------|--------------------------------------------------------------|
| **Python 3**                | Linguagem principal do projeto                               |
| **JSON (módulo `json`)**    | Leitura e escrita de dados persistentes                      |
| **Manipulação de arquivos** | `open()`, `json.load()`, `json.dump()` com encoding UTF-8   |
| **List Comprehension**      | Filtro de tarefas por status                                 |
| **Funções**                 | Organização do código em funções reutilizáveis               |
| **Loops (`while`, `for`)** | Menu interativo e iteração sobre tarefas                     |
| **`enumerate()`**           | Listagem numerada das tarefas                                |
| **Tratamento de input**     | Validação de entradas do usuário no terminal                 |
| **Estrutura de dados**      | Uso de listas de dicionários para representar as tarefas     |
| **f-strings**               | Formatação de saída no terminal                              |

---

## 👨‍💻 Autor

Desenvolvido como projeto de aprendizado em Python.
