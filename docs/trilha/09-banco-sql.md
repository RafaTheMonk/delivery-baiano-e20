# Etapa 09: O banco de dados em SQL

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 17 | 2 | `etapa-09` | [#26](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/26), [#27](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/27), [#28](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/28) |

## Onde a gente quer chegar

Desenhar o banco do Delivery no PostgreSQL: as tabelas, os dados de exemplo e as consultas do dia a dia da Dona Ju.

## Conceitos

- Tabela, coluna, tipo, chave primária e **chave estrangeira** (o item aponta para o pedido e para o produto).
- `CHECK` para limitar valores (os 5 status do pedido) e valores em centavos também no banco.
- `SELECT`, `WHERE`, `ORDER BY`, `JOIN`, `UPDATE` e por que prato com pedido não se apaga: desativa.

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-09 etapa-08
```

## Passo a passo

1. `db/schema.sql`: bairros, produtos, cupons, pedidos e itens_pedido. Pode rodar de novo: apaga e cria do zero ([#26](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/26)).
2. `db/seed.sql`: os 4 bairros, os 6 pratos na mesma ordem do CSV, o cupom e dois pedidos de exemplo ([#27](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/27)).
3. `db/consultas.sql`: as consultas da Dona Ju, inclusive uma que dá erro de propósito ([#28](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/28)).

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

Sem instalar nada: [db-fiddle.com](https://www.db-fiddle.com), PostgreSQL 17. Cole o `db/schema.sql` e, embaixo, o `db/seed.sql` no painel da esquerda, as consultas do `db/consultas.sql` no da direita, e clique em Run.

No pgAdmin: crie o banco `delivery`, abra o `schema.sql` no Query Tool e rode (F5), depois o `seed.sql`, depois as consultas uma por vez. A consulta 7 tem que dar `violates foreign key constraint`.

## Para praticar

- Escreva uma consulta com o total vendido por bairro (`GROUP BY`).
- Acrescente uma coluna `descricao` à tabela de produtos e preencha no seed.

## Comparar com a resposta

```bash
git diff etapa-08 etapa-09 --stat   # quais arquivos mudaram
git diff etapa-08 etapa-09          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](08-api-express.md) | [Próxima etapa](10-camadas.md)
