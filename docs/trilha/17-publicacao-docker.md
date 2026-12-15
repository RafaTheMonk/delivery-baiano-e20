# Etapa 17: Publicação com Docker, Nginx e HTTPS

| Aulas | Sprint | Tag | Pull requests |
|---|---|---|---|
| 31 a 34 | 4 | `etapa-17` | [#54](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/54), [#55](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/55), [#56](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/56), [#57](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/57) |

## Onde a gente quer chegar

Deixar o Delivery pronto para rodar em qualquer máquina: em containers, atrás de um Nginx com HTTPS, com uma rota que diz se está tudo de pé, backup e versão marcada.

## Conceitos

- Imagem e container: o `Dockerfile` é a receita, o `compose.yaml` liga os containers.
- Proxy reverso: o Nginx recebe em HTTPS e repassa para a API. Certificado autoassinado para o teste.
- Teste de fumaça (`GET /saude`), backup com teste de restauração e versão semântica (1.0.0 para 1.1.0).

## Ponto de partida

Para refazer esta etapa a partir de onde a anterior terminou:

```bash
git switch -c minha-etapa-17 etapa-16
```

## Passo a passo

1. `Dockerfile`, `.dockerignore`, `compose.yaml` e `nginx/default.conf` ([#54](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/54)).
2. `GET /saude`: a versão e se o banco responde ([#55](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/55)).
3. `npm run backup` e `npm run restaurar` ([#56](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/56)).
4. A versão 1.1.0 no `package.json` ([#57](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/57)).

Leia cada PR na ordem: a descrição explica o porquê, e a aba **Files changed** mostra o código linha por linha.

## Como conferir

Com o `.env` preenchido, gere o certificado e suba (no Git Bash do Windows, comece o `openssl` com `MSYS_NO_PATHCONV=1`):
```bash
mkdir -p nginx/certs
openssl req -x509 -nodes -newkey rsa:2048 -days 30 \
  -keyout nginx/certs/chave.pem -out nginx/certs/certificado.pem -subj "/CN=localhost"
docker compose up --build
```
Abra `https://localhost:8443/saude` (o navegador avisa do certificado autoassinado: é esperado). A resposta traz `"versao":"1.1.0"` e `"banco":"ok"`.

## Para praticar

- Escreva um `CHANGELOG.md` com as versões 1.0.0 e 1.1.0 e crie a tag `v1.1.0`.
- Pare o banco (troque a senha no `.env`) e veja a `/saude` responder 503.

## Comparar com a resposta

```bash
git diff etapa-16 etapa-17 --stat   # quais arquivos mudaram
git diff etapa-16 etapa-17          # o que mudou em cada um
```

Para voltar ao projeto completo: `git switch main`.

---

[Índice da trilha](README.md) | [Etapa anterior](16-banco-no-supabase.md)
