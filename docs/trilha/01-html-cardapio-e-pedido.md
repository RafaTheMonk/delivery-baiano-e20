# Etapa 01: O cardápio e o pedido em HTML

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 1 a 6 | 1 | `etapa-01` | [#3](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/3), [#4](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/4), [#5](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/5), [#6](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/6), [#7](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/7), [#8](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/8) |

## Onde a gente quer chegar

Ter as duas primeiras páginas da Dona Ju: o cardápio com os preços e a taxa de cada bairro, e o formulário de pedido. Ainda sem programação: só a estrutura.

## Conceitos

- Levantamento de requisitos: o que a Dona Ju precisa, em frases que dá para conferir.
- Git em equipe: uma branch por tarefa (`feat/cardapio-base`), commit no padrão `tipo: descrição` e pull request revisado antes de entrar na `main`.
- HTML semântico: títulos, listas, links, tabelas (`<table>`) e formulários (`<form>`, `<input>`, `<select>`).

## Ponto de partida

Esta é a primeira etapa: comece com um repositório vazio no GitHub, clonado na sua máquina.

## Passo a passo

1. `public/index.html` ganha a estrutura do cardápio ([#3](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/3)) e os pratos ([#4](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/4)).
2. `public/pedido.html` nasce com a estrutura do pedido ([#5](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/5)), e o cardápio ganha a tabela de preços e de taxas ([#6](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/6)).
3. O pedido ganha os itens e a forma de pagamento ([#7](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/7)).
4. Uma correção organiza o cardápio e as tabelas ([#8](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/8)): correção também é um PR, com `fix:`.

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

Abra o `public/index.html` e o `public/pedido.html` no navegador (duplo clique). Os links entre as páginas funcionam e as tabelas mostram os preços e as taxas.

## Para praticar

- Acrescente um prato ao cardápio e à tabela de preços, numa branch `feat/prato-novo`, e abra um PR.
- No formulário, marque os campos obrigatórios com `required` e confira que o navegador não deixa enviar sem eles.

## Comparar com a resposta

```bash
git switch --detach etapa-01
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Próxima etapa](02-javascript-calculo.md)
