# Etapa 03: As regras viram funções

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 10 | 1 | `etapa-03` | [#11](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/11) |

## Onde a gente quer chegar

Tirar as regras do meio do `calculo.js` e dar um nome a cada uma, num arquivo só delas, com testes que avisam quando alguma quebra.

## Conceitos

- Função com parâmetro e `return`: uma regra por função.
- Teste com `console.assert`: o programa só reclama quando o resultado está errado.
- Começar pelos testes: com as funções ainda vazias, os testes falham, e cada passo faz um deles passar.

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-03 etapa-02
```

## Passo a passo

1. `src/regras.js` nasce com seis funções: `calcularSubtotal`, `calcularTaxa`, `dentroDoHorario`, `calcularDesconto`, `calcularTotal` e `motivoDaRecusa`.
2. `src/testar-regras.js` confere cada regra com `console.assert`.
3. O PR [#11](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/11) tem um commit por passo: o esqueleto com os testes falhando, depois as funções de duas em duas.

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

```bash
node src/testar-regras.js
node src/calculo.js
```
O primeiro não mostra nenhum `Assertion failed`. O segundo continua dando os mesmos totais de antes.

## Para praticar

- Escreva uma função `calcularTroco(total, valorPago)` em centavos e dois `console.assert` para ela.
- Mude de propósito o valor de uma taxa e veja qual teste avisa. Depois desfaça.

## Comparar com a resposta

```bash
git diff etapa-02 etapa-03 --stat   # quais arquivos mudaram
git diff etapa-02 etapa-03          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](02-javascript-calculo.md) | [Próxima etapa](04-dados-e-classes.md)
