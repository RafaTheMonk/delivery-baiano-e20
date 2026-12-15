# Arquitetura do Delivery

Como as peças do projeto se encaixam. Leia depois de rodar a API pela primeira vez: fica mais fácil reconhecer cada parte.

## Visão geral

```mermaid
flowchart LR
    N[Navegador ou Thunder Client] -->|HTTPS 8443| X[Nginx]
    X -->|HTTP 3000| A[API Node.js + Express]
    A --> B[(PostgreSQL no Supabase)]
    A --> L[data/auditoria.log]
```

- **Nginx**: a porta da frente. Recebe em HTTPS e repassa para a API. Só existe quando o projeto sobe com Docker (etapa 17).
- **API**: o programa em Node.js com Express. Recebe a requisição, aplica as regras da Dona Ju e responde em JSON.
- **Banco**: o PostgreSQL no Supabase guarda usuários e pedidos (etapa 16). Antes disso, eles ficavam em arquivos dentro de `data/`.
- **Auditoria**: uma linha por acesso às rotas de conta, pedidos e relatórios, num arquivo que só cresce (etapa 14).

## As camadas da API

Cada requisição atravessa as camadas sempre na mesma ordem. Cada uma tem um trabalho só.

```mermaid
flowchart TD
    R[rotas/] -->|qual função atende este endereço| M[middlewares/]
    M -->|quem é, pode, corpo limpo| C[controllers/]
    C -->|lê req, chama o service, responde| S[services/]
    S -->|as regras do negócio| P[repositories/]
    P -->|SQL ou arquivo| D[(dados)]
    S -. usa .-> MO[models/ e regras.js]
```

| Camada | Pasta | O que faz | O que **não** faz |
|---|---|---|---|
| Rota | `src/rotas/` | Liga cada endereço (`POST /pedidos`) aos middlewares e ao controller | Não tem regra nenhuma |
| Middleware | `src/middlewares/` | Confere o token (`autenticar`), o perfil (`autorizar`), limpa o corpo (`validar`) e anota o acesso (`auditar`) | Não sabe o que é um pedido |
| Controller | `src/controllers/` | Lê o `req`, chama o service e responde com o status HTTP certo | Não decide regra |
| Service | `src/services/` | As regras: pedido mínimo, dono do pedido, senha com bcrypt, token | Não conhece `req` nem `res` |
| Repository | `src/repositories/` | Lê e grava: no banco (`*PgRepository.js`) ou em arquivo (`*ArquivoRepository.js`) | Não decide regra |
| Model | `src/models/`, `src/regras.js` | As classes `Produto`, `ItemPedido` e `Pedido` e as funções de cálculo | Não sabe de HTTP nem de banco |

Por que separar assim? Porque cada mudança fica num lugar só. Na etapa 16 os dados saíram dos arquivos e foram para o banco, e os services trocaram **uma linha de import**: as regras nem perceberam.

## O caminho de um pedido

O que acontece quando um cliente manda `POST /pedidos` com o token:

```mermaid
sequenceDiagram
    participant C as Cliente
    participant R as rotas/pedidos.js
    participant M as middlewares
    participant Ct as pedidoController
    participant S as pedidoService
    participant P as pedidoPgRepository
    C->>R: POST /pedidos + token + JSON
    R->>M: autenticar, autorizar("cliente"), validarPedido
    M->>Ct: req.usuario e req.body já limpos
    Ct->>S: criarPedido(dados, usuario)
    S->>S: monta o Pedido com as classes e confere as regras
    S->>P: salvar(pedido)
    P-->>S: pedido com id
    S-->>Ct: pedido
    Ct-->>C: 201 + pedido em JSON
```

Se alguma regra falha, o service lança um erro com nome (`ErroValidacao`, `ErroSemPermissao`...) e a **central de erros** no fim do `src/app.js` transforma o erro no status certo:

| Erro | Status | Exemplo |
|---|---|---|
| `ErroValidacao` | 400 | pedido abaixo do mínimo, JSON inválido |
| `ErroNaoAutenticado` | 401 | sem token, token adulterado |
| `ErroSemPermissao` | 403 | cliente pedindo a fila da cozinha |
| `ErroNaoEncontrado` | 404 | pedido que não existe |
| qualquer outro | 500 | o detalhe fica só no terminal |

## As rotas

| Método e endereço | Quem pode | Arquivo |
|---|---|---|
| `GET /saude` | todos | `rotas/saude.js` |
| `GET /produtos`, `GET /produtos/:id` | todos | `rotas/produtos.js` |
| `POST /auth/cadastro`, `POST /auth/login` | todos | `rotas/auth.js` |
| `GET /auth/eu` | quem entrou | `rotas/auth.js` |
| `DELETE /auth/conta` | cliente | `rotas/auth.js` |
| `POST /pedidos`, `GET /pedidos/meus` | cliente | `rotas/pedidos.js` |
| `GET /pedidos/:id` | o dono do pedido, a cozinha e a admin | `rotas/pedidos.js` |
| `GET /pedidos`, `PATCH /pedidos/:id/status` | cozinha e admin | `rotas/pedidos.js` |
| `GET /relatorios/pedidos.csv` | admin | `rotas/relatorios.js` |

A tabela completa, com o motivo de cada permissão, está em [`matriz-permissoes.md`](matriz-permissoes.md). Cada rota tem requisições prontas para testar em [`requisicoes.md`](requisicoes.md).

## Mapa das pastas

```
public/              as páginas: cardápio, pedido e aviso de privacidade
src/
  app.js             monta o Express: log, auditoria, JSON, páginas, rotas e central de erros
  server.js          liga o app na porta 3000
  db.js              a conexão com o PostgreSQL (Pool com SSL)
  erros.js           os erros com nome
  regras.js          as regras de cálculo da Dona Ju
  config/auth.js     o segredo e a validade do token, lidos do .env
  dados/             o cardápio em CSV e quem o lê
  models/            as classes Produto, ItemPedido e Pedido
  rotas/ middlewares/ controllers/ services/ repositories/   as camadas
  relatorios/        o CSV dos pedidos pelo terminal
  testar-*.js        conferências rápidas de cada etapa, rodadas com node
tests/               os testes automáticos do npm test
db/                  o SQL: tabelas, dados de exemplo e consultas
docs/                documentação, trilha de estudo e glossário
nginx/               a configuração do Nginx com HTTPS
Dockerfile, compose.yaml   a publicação em containers
```

Os arquivos `testar-*.js`, `demo-pedido.js`, `pedido-agora.js`, `salvar-pedido.js` e `listar-pedidos.js` são de etapas anteriores à API. Continuam aqui de propósito: mostram cada peça funcionando sozinha, sem servidor.
