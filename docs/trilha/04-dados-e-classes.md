# Etapa 04: O cardápio como dados e as classes do Delivery

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 11 e 12 | 2 | `etapa-04` | [#12](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/12), [#13](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/13) |

## Onde a gente quer chegar

Representar o cardápio e o pedido como objetos de verdade: cada prato com nome, preço e estoque, e um `Pedido` que se valida sozinho.

## Conceitos

- Objetos e arrays de objetos: `{ id, nome, preco, ativo }`.
- Métodos de array: `find`, `filter`, `map`, `reduce`.
- Classes com `constructor`, métodos e campo privado (`#itens`): o pedido protege a própria lista.

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-04 etapa-03
```

## Passo a passo

1. O cardápio vira uma lista de objetos em `src/dados/cardapio.js`, com `buscarProduto(id)` e `listarAtivos()` ([#12](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/12)).
2. Três classes em `src/models/` ([#13](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/13)): `Produto` valida o preço e responde se tem estoque, `ItemPedido` guarda o preço do dia e calcula o subtotal, e `Pedido` valida estoque, área, horário e mínimo e calcula o total com as funções do `regras.js`.
3. `src/demo-pedido.js` monta dois pedidos com as classes.

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

```bash
node src/testar-cardapio.js
node src/demo-pedido.js
```
O demo mostra dois pedidos, de R$ 46,00 e de R$ 32,00.

## Para praticar

- Crie no `Pedido` um método `quantidadeDeItens()` que soma as quantidades de todos os itens.
- Tente fazer `pedido.#itens` fora da classe e leia o erro: é isso que o campo privado protege.

## Comparar com a resposta

```bash
git diff etapa-03 etapa-04 --stat   # quais arquivos mudaram
git diff etapa-03 etapa-04          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](03-funcoes-e-regras.md) | [Próxima etapa](05-modulos-e-npm.md)
