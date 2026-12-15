# Etapa 13: Segredo no .env, perfis e validação

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 25 | 3 | `etapa-13` | [#40](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/40), [#41](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/41), [#42](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/42), [#43](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/43), [#44](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/44), [#45](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/45) |

## Onde a gente quer chegar

Fechar as portas: o segredo sai do código, cada rota diz quais perfis podem entrar, e o corpo de toda requisição é limpo antes de chegar na regra.

## Conceitos

- `.env` e `.env.example`: o segredo fica fora do Git, o exemplo vai para ele. `process.loadEnvFile()` do próprio Node.
- Autorização por perfil: `autorizar("cliente")` depois do `autenticar`, e o 403.
- Validação com lista de permitidos: o `req.body` fica só com os campos conhecidos, já limpos.
- Pensar como atacante: o que acontece se eu mandar `"perfil": "admin"`, o pedido de outra pessoa, um campo a mais?

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-13 etapa-12
```

## Passo a passo

1. O segredo do token vai para o `.env` ([#40](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/40)).
2. `ErroSemPermissao`, `src/middlewares/autorizar.js` e as contas da cozinha e da admin pelo `src/criar-usuario.js` ([#41](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/41)).
3. `src/middlewares/validar.js` ([#42](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/42)).
4. Pedidos com dono, `GET /pedidos/meus` e a fila da cozinha ([#43](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/43)).
5. O relatório CSV como rota, só para a admin ([#44](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/44)).
6. A seção "Perfis e ataques" da coleção, com P1 a P12 e A1 a A8 ([#45](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/45)).

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

```bash
cp .env.example .env
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
npm run api
```
Cole o resultado no `JWT_SEGREDO` do `.env`. Sem o `.env`, o servidor não liga e avisa o que falta. Depois rode a seção "Perfis e ataques" do [`docs/requisicoes.md`](../requisicoes.md).

## Para praticar

- Tente ler o pedido de outra pessoa com um token de cliente. Qual linha do service barra?
- Acrescente ao `validarCadastro` uma regra para o telefone ter 10 ou 11 dígitos.

## Comparar com a resposta

```bash
git diff etapa-12 etapa-13 --stat   # quais arquivos mudaram
git diff etapa-12 etapa-13          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](12-cadastro-e-login.md) | [Próxima etapa](14-lgpd.md)
