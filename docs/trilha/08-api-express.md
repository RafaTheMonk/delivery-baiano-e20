# Etapa 08: A API com Express

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 16 | 2 | `etapa-08` | [#23](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/23), [#24](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/24), [#25](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/25) |

## Onde a gente quer chegar

Pôr o Delivery na web: um servidor que responde em JSON, para o site e para qualquer outro programa.

## Conceitos

- HTTP: método (`GET`, `POST`, `PATCH`), endereço, corpo, status (200, 201, 400, 404, 500) e JSON.
- Express: `app.get`, `app.post`, `req.params`, `req.body`, `res.status().json()`.
- Middleware: função que roda antes da rota (`express.json()`, o log) e a **central de erros**, que transforma cada erro com nome num status.

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-08 etapa-07
```

## Passo a passo

1. Express instalado, `src/app.js`, `src/server.js` na porta 3000 e as rotas do cardápio em `src/rotas/produtos.js` ([#23](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/23)).
2. `POST /pedidos` valida com as classes e grava no arquivo, e `GET /pedidos/:id` busca ([#24](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/24)).
3. `PATCH /pedidos/:id/status` e a coleção de requisições em `docs/requisicoes.md` ([#25](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/25)).

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

```bash
npm run api
```
Com o servidor ligado, abra `http://localhost:3000/produtos` no navegador e rode as 11 requisições da primeira seção do [`docs/requisicoes.md`](../requisicoes.md) no Thunder Client. Cada uma dá o status anotado.

## Para praticar

- Crie `GET /bairros`, que devolve os bairros atendidos e a taxa de cada um.
- Mande um `POST /pedidos` com o JSON quebrado (falta uma vírgula) e veja qual parte do `app.js` responde.

## Comparar com a resposta

```bash
git diff etapa-07 etapa-08 --stat   # quais arquivos mudaram
git diff etapa-07 etapa-08          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](07-erros-e-csv.md) | [Próxima etapa](09-banco-sql.md)
