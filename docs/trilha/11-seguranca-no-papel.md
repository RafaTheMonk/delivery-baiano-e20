# Etapa 11: Segurança no papel: perfis e política

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 23 | 3 | `etapa-11` | [#32](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/32), [#33](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/33), [#34](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/34) |

## Onde a gente quer chegar

Decidir quem pode o quê antes de escrever o login, e registrar as regras de segurança do Delivery.

## Conceitos

- Perfis (visitante, cliente, cozinha e admin) e a diferença entre **401** (não sei quem é você) e **403** (sei, mas você não pode).
- Senha nunca vai para o banco: só o hash.
- Política de segurança: regras que dá para conferir, não promessas.

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-11 etapa-10
```

## Passo a passo

1. `docs/matriz-permissoes.md`: cada rota com o que cada perfil pode ([#32](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/32)).
2. `db/usuarios.sql`: a tabela de usuários com e-mail único, `senha_hash`, perfil com `CHECK` e consentimento ([#33](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/33)).
3. `docs/politica-seguranca.md`: as 8 seções da política ([#34](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/34)).

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

Rode o `db/usuarios.sql` depois do schema e do seed. Um perfil `gerente` dá `violates check constraint`, e um e-mail repetido dá `violates unique constraint`.

## Para praticar

- Acrescente à matriz um perfil `entregador`: o que ele pode ver e mudar?
- Releia a política e ache uma regra que o código ainda não cumpre nesta etapa.

## Comparar com a resposta

```bash
git diff etapa-10 etapa-11 --stat   # quais arquivos mudaram
git diff etapa-10 etapa-11          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](10-camadas.md) | [Próxima etapa](12-cadastro-e-login.md)
