# Etapa 05: Módulos, npm e a primeira biblioteca

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 13 | 2 | `etapa-05` | [#14](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/14), [#15](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/15), [#16](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/16) |

## Onde a gente quer chegar

Organizar o projeto como um projeto Node de verdade: `package.json` com scripts, `import` e `export`, e uma biblioteca instalada pelo npm.

## Conceitos

- `package.json`: nome, versão, scripts (`npm start`, `npm test`) e dependências.
- ES modules: `import` e `export` no lugar de `require` e `module.exports` (`"type": "module"`).
- npm: `npm install`, `package-lock.json` no Git, `node_modules` fora dele, e `npm audit` para conferir vulnerabilidades.

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-05 etapa-04
```

## Passo a passo

1. Os scripts `start`, `dev` e `test` e a troca para ES modules em 9 arquivos ([#14](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/14)). As regras não mudam: os totais continuam iguais.
2. A dayjs entra para a data do pedido, isolada em `src/relogio.js`, e `src/pedido-agora.js` monta um pedido com a hora de agora ([#15](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/15)).
3. O README ganha como rodar, a tabela de bibliotecas e o resultado do `npm audit` ([#16](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/16)).

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

```bash
npm install
npm start
node src/pedido-agora.js
```
Das 11h às 21h59 o pedido de agora dá `Total: R$ 42,00`. Fora desse horário ele para com o aviso do horário.

## Para praticar

- Crie o script `npm run agora`, que roda o `src/pedido-agora.js`.
- Use a dayjs para mostrar também o dia da semana do pedido, em português.

## Comparar com a resposta

```bash
git diff etapa-04 etapa-05 --stat   # quais arquivos mudaram
git diff etapa-04 etapa-05          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](04-dados-e-classes.md) | [Próxima etapa](06-pedidos-em-arquivo.md)
