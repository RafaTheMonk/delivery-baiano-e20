# Etapa 10: O Delivery em camadas

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 20 | 3 | `etapa-10` | [#29](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/29), [#30](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/30), [#31](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/31) |

## Onde a gente quer chegar

Separar a API em camadas, para cada arquivo ter um trabalho só e a regra do pedido poder ser testada sem ligar o servidor.

## Conceitos

- Rota, controller, service e repository: quem faz o quê está em [`docs/arquitetura.md`](../arquitetura.md).
- O service não conhece `req` nem `res`: recebe dados e devolve dados.
- Refatorar sem mudar o comportamento: as mesmas requisições, antes e depois, têm que dar a mesma resposta.

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-10 etapa-09
```

## Passo a passo

1. `src/services/pedidoService.js` com as regras que estavam na rota, e `src/testar-servico.js` ([#29](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/29)).
2. `src/controllers/pedidoController.js`: lê a requisição, chama o service e responde ([#30](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/30)).
3. `src/rotas/pedidos.js` vira só o mapa dos endereços ([#31](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/31)).

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

```bash
node src/testar-servico.js
npm run api
```
O `testar-servico.js` mostra `criado: 1 total: 4200` e `esperado: pedido 999 não existe`. As 11 requisições da etapa 8 dão o mesmo status e o mesmo corpo de antes.

## Para praticar

- O `src/rotas/produtos.js` ainda tem a lógica dentro da rota: passe para um `produtoController` e um `produtoService`.
- Chame `criarPedido` do service direto num script, sem servidor, com um pedido abaixo do mínimo.

## Comparar com a resposta

```bash
git diff etapa-09 etapa-10 --stat   # quais arquivos mudaram
git diff etapa-09 etapa-10          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](09-banco-sql.md) | [Próxima etapa](11-seguranca-no-papel.md)
