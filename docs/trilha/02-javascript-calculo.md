# Etapa 02: O cálculo do pedido em JavaScript

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 7 e 8 | 1 | `etapa-02` | [#9](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/9), [#10](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/10) |

## Onde a gente quer chegar

Fazer o primeiro programa: o `src/calculo.js`, que soma os itens, põe a taxa do bairro, aplica o cupom e diz se o pedido pode ser aceito.

## Conceitos

- Variáveis (`const` e `let`), números e textos, e por que o dinheiro fica em **centavos** (`0.1 + 0.2` não dá `0.3`).
- `if`, `switch`, operador ternário e laço `for` com `continue`.
- `Intl.NumberFormat` para mostrar `R$ 46,00`.

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-02 etapa-01
```

## Passo a passo

1. Primeira versão: preços e quantidades fixos em centavos, subtotal, taxa fixa e total ([#9](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/9)).
2. As regras da Dona Ju entram no mesmo arquivo ([#10](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/10)): cardápio e pedido viram listas, a taxa sai de um `switch` por bairro, e o `if` recusa bairro fora da área, pedido fora do horário e pedido abaixo do mínimo. O cupom `PRIMEIRA10` dá 10% nos itens na primeira compra.

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

```bash
node src/calculo.js
```
O terminal mostra o resumo de cada pedido, com o total em reais ou o motivo da recusa.

## Para praticar

- Acrescente um bairro novo ao `switch`, com a taxa que você escolher, e um pedido de teste para ele.
- Mostre também quantos itens o pedido tem no total, escrevendo `item` ou `itens` com o ternário.

## Comparar com a resposta

```bash
git diff etapa-01 etapa-02 --stat   # quais arquivos mudaram
git diff etapa-01 etapa-02          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](01-html-cardapio-e-pedido.md) | [Próxima etapa](03-funcoes-e-regras.md)
