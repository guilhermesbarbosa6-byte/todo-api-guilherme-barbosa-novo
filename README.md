# API de Tarefas

**Aluno(a):** _Guilherme barbosa_

API de gestão de tarefas feita com Node.js, Express e MySQL, no padrão MVC.

## Como rodar

1. `npm install`
2. Copie o arquivo `.env.example` para `.env` e coloque a senha do seu MySQL.
3. No MySQL Workbench, abra e rode o arquivo `src/database/todo.sql` (raio ⚡).
4. `npm run dev` → o terminal mostra `Conectado ao MySQL!`.
5. Para conferir a API, em outro terminal: `npm run conferir`.

## Endpoints

_(Sprint 2: uma linha para cada rota da API)_

## Endpoints

| Método | Rota | O que faz | Status de sucesso |
| :--- | :--- | :--- | :--- |
| GET | /tarefas | Lista todas as tarefas (com o nome da categoria) | 200 |
| GET | /tarefas/:id | Busca uma tarefa pelo ID | 200 |
| POST | /tarefas | Cria uma nova tarefa | 201 |
| PUT | /tarefas/:id | Atualiza todos os dados de uma tarefa | 200 |
| PATCH | /tarefas/:id | Atualiza parcialmente uma tarefa | 200 |
| DELETE | /tarefas/:id | Remove uma tarefa pelo ID | 204 |
| GET | /categorias | Lista todas as categorias | 200 |
| GET | /categorias/:id | Busca uma categoria pelo ID | 200 |
| POST | /categorias | Cria uma nova categoria | 201 |
| PUT | /categorias/:id | Atualiza o nome de uma categoria | 200 |
| PATCH | /categorias/:id | Atualiza parcialmente uma categoria | 200 |
| DELETE | /categorias/:id | Remove uma categoria pelo ID | 204 |

## Diagrama de classes
<img width="348" height="182" alt="image" src="https://github.com/user-attachments/assets/e3806e06-7086-4f92-abb9-c3ae963109a7" />

![Diagrama de classes](docs/diagrama-classes.png)

---

# Acompanhamento do projeto

**Quadro usado:** _(preencher: GitHub Projects ou Trello)_

## Sprint 1 — Tarefas

**Quadro no início:**

<img width="1357" height="893" alt="image" src="https://github.com/user-attachments/assets/0496243e-f78a-4715-8908-d28c4ceeabf6" />



**Quadro no fim:**



<img width="1849" height="822" alt="image" src="https://github.com/user-attachments/assets/edd52dfe-4e05-4abd-9e0f-27d8d24b9a91" />



**Placar do `npm run conferir`:** Sprint 1: _14_ de 14 · Bônus: _2_ de 5

## Sprint 2 — Categorias e relacionamento

**Quadro no início:**

<img width="1912" height="861" alt="image" src="https://github.com/user-attachments/assets/74ec0826-c037-4c08-8580-455f9090496d" />



**Quadro no fim:**
<img width="921" height="820" alt="image" src="https://github.com/user-attachments/assets/621999c5-022c-4edf-b012-cbe8b8007c02" />


**Placar do `npm run conferir`:** Sprint 1: 14 de 14 · Sprint 2: 8 de 8 · Bônus: 5 de 5

## Reflexão final

- **O que aprendi:** Aprendi a relacionar o que eu errei, encontrar meus erros e fazer uma API do zero.
- **O que foi mais difícil:** Procurar meus erros e dar os commits
- **O que eu faria diferente:** desde o começo eu deveria ter lido o enunciado melhor e ter dado os commits certinho
