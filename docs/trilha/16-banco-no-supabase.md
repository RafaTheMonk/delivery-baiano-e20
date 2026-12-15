# Etapa 16: A API no banco de verdade (Supabase)

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 18 | 4 | `etapa-16` | [#51](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/51), [#52](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/52), [#53](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/53) |

## Onde a gente quer chegar

Trocar os arquivos de `data/` pelo PostgreSQL no Supabase, mudando só os repositories.

## Conceitos

- Pool de conexões com o `pg` e SSL, e a URL do banco no `.env` (`DATABASE_URL`).
- Consulta parametrizada (`$1`): o valor nunca é colado no SQL, e isso impede SQL injection.
- Trocar o repository sem mexer na regra: os services mudam só a linha do import.

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-16 etapa-15
```

## Passo a passo

1. `db/supabase.sql` (tabelas com RLS ligado), o `pg`, `src/db.js` e `src/testar-banco.js` ([#51](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/51)).
2. `src/repositories/usuarioPgRepository.js`, com as mesmas funções do repository em arquivo ([#52](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/52)).
3. `src/repositories/pedidoPgRepository.js`: os itens vão numa coluna `jsonb` ([#53](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/53)).

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

1. Crie um projeto no [Supabase](https://supabase.com) e rode o `db/supabase.sql` no SQL Editor.
2. Em Connect, copie a URI do **Session pooler** para o `DATABASE_URL` do `.env`.
3. Rode:
```bash
node src/testar-banco.js
node src/criar-usuario.js admin "Dona Ju" ju@delivery.com senha-da-ju-123
npm run api
```
O `testar-banco.js` mostra `conectou no banco` e a lista das tabelas. Um pedido feito pela API aparece no Table Editor do Supabase.

## Para praticar

- Compare o `pedidoArquivoRepository.js` com o `pedidoPgRepository.js`, função por função: o que mudou e o que ficou igual?
- Desafio: leve também o cardápio para o banco, com um `produtoPgRepository.js`.

## Comparar com a resposta

```bash
git diff etapa-15 etapa-16 --stat   # quais arquivos mudaram
git diff etapa-15 etapa-16          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](15-testes-automaticos.md) | [Próxima etapa](17-publicacao-docker.md)
