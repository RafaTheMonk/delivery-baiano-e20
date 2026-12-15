# Etapa 14: LGPD na prática

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 26 | 3 | `etapa-14` | [#46](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/46), [#47](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/47), [#48](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/48), [#49](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/49) |

## Onde a gente quer chegar

Tratar os dados das pessoas como a lei pede: consentimento com prova, direito de apagar a conta e registro de quem acessou o quê.

## Conceitos

- Consentimento: guardar qual versão do aviso a pessoa aceitou, e quando.
- Excluir a conta sem quebrar a contabilidade: **anonimizar** (some o nome, fica o valor do pedido).
- Auditoria: uma linha por acesso, num arquivo que só cresce.

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-14 etapa-13
```

## Passo a passo

1. Cadastro só com `"aceitouPrivacidade": true` e o aviso em `public/privacidade.html` ([#46](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/46)).
2. `DELETE /auth/conta`, com `anonimizar` nos repositories de usuários e de pedidos ([#47](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/47)).
3. `src/middlewares/auditar.js` grava em `data/auditoria.log` ([#48](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/48)).
4. A seção "LGPD" da coleção, com L1 a L12 ([#49](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/49)).

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

Com a API ligada, rode a seção "LGPD (Aula 26)" do [`docs/requisicoes.md`](../requisicoes.md). Depois abra o `data/auditoria.log`: cada acesso a conta, pedidos e relatórios está lá, sem senha e sem token.

## Para praticar

- Crie `GET /auth/meus-dados`, que devolve tudo o que o sistema guarda sobre a pessoa logada (direito de acesso).
- Leia o `public/privacidade.html` e confira se cada promessa dele está no código.

## Comparar com a resposta

```bash
git diff etapa-13 etapa-14 --stat   # quais arquivos mudaram
git diff etapa-13 etapa-14          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](13-env-perfis-e-validacao.md) | [Próxima etapa](15-testes-automaticos.md)
