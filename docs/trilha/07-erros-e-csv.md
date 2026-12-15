# Etapa 07: Erros com nome e planilhas CSV

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 15 | 2 | `etapa-07` | [#20](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/20), [#21](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/21), [#22](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/22) |

## Onde a gente quer chegar

Tratar o que dá errado com erros que dizem o tipo do problema, e conversar com o Excel da Dona Ju nos dois sentidos: o relatório sai em CSV e o cardápio entra por CSV.

## Conceitos

- Classes de erro: `class ErroValidacao extends Error`, `throw` e `try/catch`.
- CSV: separador ponto e vírgula, vírgula no decimal e BOM no começo para o Excel acertar os acentos.
- `await` solto num ES module, para ler o cardápio antes de o resto do código usar.

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-07 etapa-06
```

## Passo a passo

1. `src/erros.js` com `ErroValidacao` e `ErroNaoEncontrado`, usados nas três classes, e `src/testar-erros.js` ([#20](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/20)).
2. O pedido gravado ganha `criadoEm`, `status` e cliente, e `src/relatorios/exportarCsv.js` gera `data/relatorio-pedidos.csv` ([#21](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/21)).
3. O cardápio passa a vir de `src/dados/cardapio.csv`, lido por `src/dados/importarCardapio.js`, que converte o preço para centavos e diz a linha do erro ([#22](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/22)).

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

```bash
node src/testar-erros.js
node src/salvar-pedido.js
node src/relatorios/exportarCsv.js
```
Abra o `data/relatorio-pedidos.csv` no Excel: os acentos e os valores aparecem certos. Troque um preço do `cardapio.csv` por `R$ 10,00` e o `npm start` avisa `preço inválido na linha 3 do cardápio`.

## Para praticar

- Faça o `buscarProduto` lançar `ErroNaoEncontrado` quando o prato não existe, e trate no `testar-erros.js`.
- Acrescente ao relatório uma coluna com a quantidade de itens do pedido.

## Comparar com a resposta

```bash
git diff etapa-06 etapa-07 --stat   # quais arquivos mudaram
git diff etapa-06 etapa-07          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](06-pedidos-em-arquivo.md) | [Próxima etapa](08-api-express.md)
