# api-tarefas-render

API de Lista de Tarefas com deploy automático no Render via tags SemVer (GitHub Actions).

## Endpoints

| Método | Rota           | Descrição             |
|--------|----------------|-----------------------|
| GET    | `/`            | Status / health check |
| GET    | `/tarefas`     | Listar tarefas        |
| POST   | `/tarefas`     | Criar tarefa          |
| PATCH  | `/tarefas/:id` | Atualizar tarefa      |
| DELETE | `/tarefas/:id` | Deletar tarefa        |

## Como rodar localmente

```bash
npm install
npm start
# http://localhost:5000
```

## Histórico de tags

| Tag    | Alteração                                      |
|--------|------------------------------------------------|
| v1.0.0 | Versão inicial da API                          |
| v1.0.1 | Adicionar timestamp na resposta raiz           |
| v1.0.2 | Adicionar emoji 🚀 na mensagem de status       |
| v1.0.3 | Adicionar campo `criada_em` na resposta raiz   |

## Comandos para criar as tags

```bash
# Tag v1.0.1
git add .
git commit -m "feat(api): adicionar timestamp na resposta raiz"
git tag -a v1.0.1 -m "Adicionar timestamp na API"
git push origin main
git push origin v1.0.1

# Tag v1.0.2
git add .
git commit -m "feat(api): adicionar emoji na mensagem de status"
git tag -a v1.0.2 -m "Adicionar emoji no status"
git push origin main
git push origin v1.0.2

# Tag v1.0.3
git add .
git commit -m "feat(api): adicionar campo criada_em na resposta raiz"
git tag -a v1.0.3 -m "Adicionar data de criacao da API"
git push origin main
git push origin v1.0.3
```
