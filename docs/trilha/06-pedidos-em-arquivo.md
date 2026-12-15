# Etapa 06: Os pedidos gravados em arquivo

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 14 | 2 | `etapa-06` | [#17](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/17), [#18](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/18), [#19](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/19) |

## Onde a gente quer chegar

Fazer o pedido sobreviver ao fim do programa: gravar num arquivo JSON e ler de volta.

## Conceitos

- `node:fs/promises` com `async` e `await`: `readFile` e `writeFile`.
- `JSON.stringify` e `JSON.parse`, e por que o campo privado `#itens` não aparece no JSON (daí o `paraObjeto()`).
- O padrão **repository**: um arquivo que só lê e grava, para o resto do código não saber onde os dados moram.
- Teste manual registrado: o que fiz, o que esperava e o que aconteceu.

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-06 etapa-05
```

## Passo a passo

1. `src/repositories/pedidoArquivoRepository.js` com `salvar`, `listar` e `buscarPorId`, gravando em `data/pedidos.json` ([#17](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/17)). Sem o arquivo, a lista vem vazia.
2. `paraObjeto()` no `Pedido` e `src/salvar-pedido.js` ([#18](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/18)).
3. `src/listar-pedidos.js`, `data/` no `.gitignore` e a tabela de testes manuais ([#19](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/19)).

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

```bash
node src/listar-pedidos.js     # 0 pedido(s) no arquivo
node src/salvar-pedido.js      # Pedido 1 gravado: 3 pratos, R$ 46,00
node src/salvar-pedido.js      # Pedido 2 gravado
node src/listar-pedidos.js     # os 2 pedidos; o 99 não existe
```
Os testes manuais que fizemos na aula:

| # | O que fiz | Esperado |
|---|---|---|
| 1 | Apaguei a pasta data e rodei `node src/listar-pedidos.js` | 0 pedido(s) no arquivo |
| 2 | `node src/salvar-pedido.js` | Pedido 1 gravado: 3 pratos, R$ 46,00 |
| 3 | `node src/salvar-pedido.js` de novo | Pedido 2 gravado |
| 4 | Fechei o terminal, abri outro e listei | 2 pedido(s) no arquivo, #1 e #2 |
| 5 | Busquei o pedido 99 | O pedido 99 não existe |

## Para praticar

- Acrescente ao repositório uma função `listarPorBairro(bairro)`.
- Abra o `data/pedidos.json` no VS Code e compare com o que o `paraObjeto()` monta.

## Comparar com a resposta

```bash
git diff etapa-05 etapa-06 --stat   # quais arquivos mudaram
git diff etapa-05 etapa-06          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](05-modulos-e-npm.md) | [Próxima etapa](07-erros-e-csv.md)
