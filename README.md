# Node.js Express

Repositório de estudos de Node.js: uma API de exemplo com Express (rotas, parâmetros de rota e de consulta, métodos HTTP e códigos de status) e um servidor simulado (`mockserver`) para praticar o protocolo HTTP no modelo cliente-servidor.

## API Express

Código em [`src/index.mjs`](src/index.mjs). Os dados ficam em memória (um array de usuários fictícios) e são perdidos ao reiniciar o servidor.

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/` | Resposta de exemplo `{ "msg": "Hello" }` com status `201` |
| `GET` | `/api/users` | Lista usuários. Aceita `?id=<n>` (busca por ID; `400` se inválido, `404` se não existir) e `?filter=<campo>&value=<texto>` (filtra por `nome` ou `sobrenome`) |
| `GET` | `/api/users/:id` | Busca usuário pelo parâmetro de rota (`404` se não existir) |
| `POST` | `/api/users` | Cria um usuário com o corpo JSON recebido e retorna `201` |
| `GET` | `/api/produtos` | Lista de produtos de exemplo |

A porta vem da variável de ambiente `PORT` (padrão `3000`).

### Como executar

Requer Node.js (o repositório traz arquivos `.nvmrc` nas pastas `projetov18` e `projetov22`, indicando as versões 18.20.5 e 22.12.0).

```bash
npm install
npm start          # node ./src/index.mjs
npm run start:dev  # com nodemon, recarrega ao editar
```

## Servidor simulado (`mockserver/`)

Projeto separado, com seu próprio `package.json`, descrito como servidor simulado para prática do protocolo HTTP.

- `index.js`, `index.cjs` e `index.mjs`: servidor mínimo com o módulo nativo `node:http` (ESM e CommonJS) em `http://127.0.0.1:3000`
- `webservice/server.js`: servidor em `http://localhost:3001` que responde com uma lista de filmes em JSON, com CORS liberado
- `dist/`: página estática que consome esse serviço; `npm start` dentro de `mockserver/` a serve na porta 3000 com `serve`

```bash
cd mockserver
npm install
node webservice/server.js   # serviço de dados na porta 3001
npm start                   # página em http://localhost:3000
```

## Anotações

- [`definicoes.txt`](definicoes.txt): definições de rota, parâmetro de rota, parâmetro de consulta e métodos HTTP
- [`tipos-status-code.txt`](tipos-status-code.txt): classes de códigos de status HTTP

## Tecnologias

Node.js, [Express](https://expressjs.com/) 5 e Nodemon (API); [serve](https://github.com/vercel/serve) (mockserver).
