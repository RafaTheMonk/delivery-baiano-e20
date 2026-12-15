# Etapa 15: Testes automáticos com node:test

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 27 a 29 | 4 | `etapa-15` | [#50](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/50) |

## Onde a gente quer chegar

Trocar a conferência na mão por testes que rodam sozinhos a cada mudança: as regras do pedido e as respostas da API.

## Conceitos

- `node:test` e `node:assert`: `test("nome", () => { ... })`, sem instalar nada.
- Teste de unidade (uma regra) e teste de API (o servidor numa porta livre, `app.listen(0)`).
- Testar o limite: 11h em ponto aceita, 22h em ponto recusa, exatamente o mínimo aceita.

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-15 etapa-14
```

## Passo a passo

1. `tests/regras.test.js` com os cenários das regras, `tests/api.test.js` com os status da API, e o `npm test` passa a ser `node --test` ([#50](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/50)). Os testes da API mandam só o que tem que ser recusado, então nada é gravado.

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

```bash
npm test
```
Todos os testes passam. Mude de propósito uma regra no `src/regras.js`, rode de novo e veja qual teste avisa. Depois desfaça.

## Para praticar

- Escreva um teste para `PATCH /pedidos/1/status` sem token (tem que dar 401).
- Escreva um teste de regra para um bairro que você acrescentou nas etapas anteriores.

## Comparar com a resposta

```bash
git diff etapa-14 etapa-15 --stat   # quais arquivos mudaram
git diff etapa-14 etapa-15          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](14-lgpd.md) | [Próxima etapa](16-banco-no-supabase.md)
