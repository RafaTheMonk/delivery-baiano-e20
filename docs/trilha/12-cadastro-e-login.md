# Etapa 12: Cadastro e login com bcrypt e JWT

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 24 | 3 | `etapa-12` | [#35](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/35), [#36](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/36), [#37](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/37), [#38](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/38), [#39](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/39) |

## Onde a gente quer chegar

Deixar a pessoa criar conta e entrar, guardando a senha do jeito certo e devolvendo um token que prova quem ela é.

## Conceitos

- Hash com salt (bcrypt): a mesma senha dá um hash diferente a cada vez, e o `compare` confere.
- JWT: o token tem três partes; o meio se lê sem o segredo, mas não se altera sem ele.
- Middleware de autenticação: lê o `Authorization: Bearer`, confere o token e põe o usuário em `req.usuario`.

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-12 etapa-11
```

## Passo a passo

1. Os pacotes `bcryptjs` e `jsonwebtoken` ([#35](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/35)).
2. `src/config/auth.js`, o `ErroNaoAutenticado` e o repository de usuários em arquivo ([#36](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/36)).
3. `src/services/authService.js` com `cadastrar` e `entrar`, e `src/testar-senha.js` ([#37](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/37)).
4. `src/middlewares/autenticar.js` e as rotas `POST /auth/cadastro`, `POST /auth/login` e `GET /auth/eu` ([#38](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/38)).
5. A seção do login na coleção de requisições ([#39](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/39)).

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

```bash
node src/testar-senha.js
npm run api
```
Rode as 8 requisições da seção "Login (Aula 24)" do [`docs/requisicoes.md`](../requisicoes.md). Cadastro pedindo `"perfil": "admin"` nasce cliente, e senha errada e e-mail inexistente dão a mesma mensagem.

## Para praticar

- Cole um token em [jwt.io](https://jwt.io) e leia o que tem no meio. Por que não tem a senha lá?
- Explique por que senha errada e e-mail que não existe devem dar a mesma mensagem.

## Comparar com a resposta

```bash
git diff etapa-11 etapa-12 --stat   # quais arquivos mudaram
git diff etapa-11 etapa-12          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](11-seguranca-no-papel.md) | [Próxima etapa](13-env-perfis-e-validacao.md)
