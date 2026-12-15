# Trilha: construa o Delivery do zero

Este repositório foi construído ao vivo, aula por aula, um pull request por passo. A trilha organiza esse caminho em 17 etapas. Cada etapa diz o que construir, os conceitos que aparecem, os PRs onde está a resposta e como conferir que funcionou.

## Como estudar

**1. Prepare o seu repositório.** Faça um fork deste repositório no seu GitHub e clone o **seu** fork. Se o fork é antigo e não tem as tags `etapa-01` a `etapa-17`, traga do original:

```bash
git remote add professor https://github.com/RafaTheMonk/delivery-baiano-e20.git
git fetch professor --tags
```

**2. Refaça uma etapa.** Cada etapa tem uma tag no ponto em que ela terminou. Para refazer a etapa 8, comece de onde a 7 terminou:

```bash
git switch -c minha-etapa-08 etapa-07
```

Leia o arquivo da etapa, escreva o código você mesmo, rode a conferência e faça os seus commits.

**3. Compare com a resposta.** Quando terminar, ou se travar:

```bash
git diff etapa-07 etapa-08 --stat   # quais arquivos mudaram
git diff etapa-07 etapa-08          # o que mudou, linha por linha
```

Ou abra os PRs da etapa no GitHub: a descrição de cada um explica o porquê.

**4. Volte para o projeto completo** com `git switch main`.

Não precisa fazer na ordem se você já sabe uma parte, mas cada etapa parte do código da anterior.

## As etapas

| Etapa | O que você constrói | Aulas | Tag |
|---|---|---|---|
| **Sprint 1: a base** | | | |
| [01](01-html-cardapio-e-pedido.md) | O cardápio e o pedido em HTML | 1 a 6 | `etapa-01` |
| [02](02-javascript-calculo.md) | O cálculo do pedido em JavaScript | 7 e 8 | `etapa-02` |
| [03](03-funcoes-e-regras.md) | As regras viram funções, com testes | 10 | `etapa-03` |
| **Sprint 2: o pedido de verdade** | | | |
| [04](04-dados-e-classes.md) | O cardápio como dados e as classes | 11 e 12 | `etapa-04` |
| [05](05-modulos-e-npm.md) | Módulos, npm e a primeira biblioteca | 13 | `etapa-05` |
| [06](06-pedidos-em-arquivo.md) | Os pedidos gravados em arquivo | 14 | `etapa-06` |
| [07](07-erros-e-csv.md) | Erros com nome e planilhas CSV | 15 | `etapa-07` |
| [08](08-api-express.md) | A API com Express | 16 | `etapa-08` |
| [09](09-banco-sql.md) | O banco de dados em SQL | 17 | `etapa-09` |
| **Sprint 3: o pedido seguro** | | | |
| [10](10-camadas.md) | O Delivery em camadas | 20 | `etapa-10` |
| [11](11-seguranca-no-papel.md) | Segurança no papel: perfis e política | 23 | `etapa-11` |
| [12](12-cadastro-e-login.md) | Cadastro e login com bcrypt e JWT | 24 | `etapa-12` |
| [13](13-env-perfis-e-validacao.md) | Segredo no `.env`, perfis e validação | 25 | `etapa-13` |
| [14](14-lgpd.md) | LGPD na prática | 26 | `etapa-14` |
| **Sprint 4: em produção** | | | |
| [15](15-testes-automaticos.md) | Testes automáticos com `node:test` | 27 a 29 | `etapa-15` |
| [16](16-banco-no-supabase.md) | A API no banco de verdade (Supabase) | 18 | `etapa-16` |
| [17](17-publicacao-docker.md) | Publicação com Docker, Nginx e HTTPS | 31 a 34 | `etapa-17` |

A etapa 16 é a Aula 18, que foi dada no fim do curso, depois dos testes: por isso ela vem nessa ordem aqui também.

## O que ajuda a ter aberto

- [Arquitetura](../arquitetura.md): as camadas e o caminho de um pedido.
- [Glossário](../glossario.md): os termos que aparecem na trilha, em uma linha cada.
- [Coleção de requisições](../requisicoes.md): as requisições de cada etapa da API, com o status esperado.

## As regras da Dona Ju

São elas que o código inteiro protege. Vale ter por perto:

| Regra | Valor |
|---|---|
| Horário | das 11h às 22h (11h em ponto aceita, 22h em ponto recusa) |
| Pedido mínimo | R$ 30,00 em itens, antes do desconto |
| Bairros e taxa | Rio Vermelho R$ 5,00, Barra R$ 6,00, Pituba R$ 7,00, Itapuã R$ 9,00. Fora deles, o pedido é recusado |
| Cupom | `PRIMEIRA10`: 10% nos itens, só na primeira compra, sem desconto na taxa |
| Dinheiro | sempre em centavos no código e no banco |
