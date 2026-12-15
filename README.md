# Delivery Baiano da Dona Ju

Uma API de pedidos para o delivery de comida baiana da Dona Ju, construída do zero e ao vivo nas aulas de Codificação para Back-End (curso Programador Full-Stack, turma 105117, 2026).

Este é um **repositório didático**: o código é o projeto completo, e a pasta [`docs/trilha/`](docs/trilha/README.md) mostra como chegar até ele, passo a passo, a partir de um repositório vazio.

## O que o sistema faz

- Mostra o cardápio e recebe pedidos pela web, com as regras da Dona Ju: horário, pedido mínimo, taxa por bairro e cupom de primeira compra.
- Cadastro e login com senha guardada em hash (bcrypt) e token (JWT), com três perfis: cliente, cozinha e admin.
- A cozinha vê a fila e muda o status do pedido. A admin baixa o relatório em CSV.
- Cuida dos dados pessoais conforme a LGPD: consentimento, exclusão da conta e auditoria de acessos.
- Grava no PostgreSQL (Supabase), tem testes automáticos e sobe com Docker atrás de um Nginx com HTTPS.

## O que você aprende construindo

| Bloco | Na prática |
|---|---|
| HTML | as páginas do cardápio e do pedido |
| JavaScript | cálculo em centavos, funções, objetos, classes e módulos |
| Node.js e npm | scripts, bibliotecas, arquivos e `async`/`await` |
| API REST | Express, rotas, status HTTP, middlewares e central de erros |
| Banco de dados | modelagem em SQL e PostgreSQL no Supabase |
| Arquitetura | rotas, controllers, services e repositories |
| Segurança | bcrypt, JWT, perfis, validação, `.env` e LGPD |
| Qualidade | testes com `node:test`, pull requests e revisão de código |
| Implantação | Docker, Nginx, HTTPS, backup e versão semântica |

## Como estudar por aqui

1. **Siga a trilha.** São [17 etapas](docs/trilha/README.md), da página HTML à publicação com Docker. Cada uma tem o objetivo, os conceitos, o passo a passo, como conferir e exercícios.
2. **Volte no tempo.** Cada etapa tem uma tag (`etapa-01` a `etapa-17`). Para ver o projeto como ele estava no fim da etapa 8:
   ```bash
   git switch --detach etapa-08
   git switch main      # para voltar
   ```
3. **Leia os pull requests.** O projeto cresceu um PR por passo, do [#3](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/3) ao [#57](https://github.com/RafaTheMonk/delivery-baiano-e20/pull/57). A descrição de cada um explica o porquê e como foi conferido.

Para entender as peças antes de mexer, leia a [arquitetura](docs/arquitetura.md). Os termos novos estão no [glossário](docs/glossario.md).

## Rodar o projeto completo

### Precisa ter

- [Node.js 24](https://nodejs.org) (o 22 também serve para rodar local)
- Uma conta no [Supabase](https://supabase.com), para o banco
- [Docker](https://www.docker.com), só para subir com HTTPS

### Primeira vez

```bash
npm install
cp .env.example .env
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

No `.env`:

- cole o resultado do último comando no `JWT_SEGREDO`;
- no `DATABASE_URL`, ponha a URI do **Session pooler** do seu projeto no Supabase (botão Connect).

No SQL Editor do Supabase, rode o [`db/supabase.sql`](db/supabase.sql). Depois, crie a conta da admin pelo terminal:

```bash
node src/criar-usuario.js admin "Dona Ju" ju@delivery.com uma-senha-forte
```

Sem o `.env`, a API não liga e avisa o que falta.

### Ligar a API

```bash
npm run api
```

Ela fica em `http://localhost:3000`. O site abre na raiz, e as requisições prontas para o Thunder Client estão em [`docs/requisicoes.md`](docs/requisicoes.md).

### Testes

```bash
npm test                          # tudo: regras e API (a API precisa do .env)
node --test tests/regras.test.js  # só as regras, sem .env nem banco
```

### Com Docker e HTTPS

```bash
mkdir -p nginx/certs
openssl req -x509 -nodes -newkey rsa:2048 -days 30 \
  -keyout nginx/certs/chave.pem -out nginx/certs/certificado.pem -subj "/CN=localhost"
docker compose up --build
```

No Git Bash do Windows, comece o `openssl` com `MSYS_NO_PATHCONV=1`. Depois abra `https://localhost:8443/saude`: o navegador avisa do certificado autoassinado, o que é esperado. A resposta traz a versão e `"banco":"ok"`.

## Scripts

| Comando | O que faz |
|---|---|
| `npm run api` | liga a API e reinicia a cada arquivo salvo |
| `npm test` | roda os testes automáticos |
| `npm start` | monta dois pedidos com as classes, sem servidor (etapa 4) |
| `npm run backup` | copia usuários e pedidos do banco para `backups/` |
| `npm run restaurar -- <arquivo>` | confere se um backup restaura, numa cópia, sem mexer nos dados |
| `node src/testar-*.js` | as conferências rápidas de cada etapa, uma peça por vez |

## Organização

```
public/   as páginas
src/      a API: rotas, middlewares, controllers, services, repositories e models
tests/    os testes automáticos
db/       o SQL
docs/     documentação, trilha e glossário
nginx/    o HTTPS
```

O caminho de uma requisição por dentro está na [arquitetura](docs/arquitetura.md).

## Documentação

| Documento | Para quê |
|---|---|
| [Trilha](docs/trilha/README.md) | construir o projeto do zero, etapa por etapa |
| [Arquitetura](docs/arquitetura.md) | as camadas e o caminho de um pedido |
| [Glossário](docs/glossario.md) | os termos em uma linha cada |
| [Requisições](docs/requisicoes.md) | as requisições de cada rota, com o status esperado |
| [Matriz de permissões](docs/matriz-permissoes.md) | o que cada perfil pode fazer |
| [Política de segurança](docs/politica-seguranca.md) | as regras de senha, segredo e dados |

## Bibliotecas

| Biblioteca | Versão | Para quê | Licença |
|---|---|---|---|
| express | 5.3.0 | o servidor HTTP e as rotas | MIT |
| pg | 8.23.1 | a conexão com o PostgreSQL | MIT |
| bcryptjs | 3.0.3 | o hash da senha | BSD-3-Clause |
| jsonwebtoken | 9.0.3 | o token do login | MIT |
| dayjs | 1.11.23 | data e hora do pedido em português | MIT |

`npm audit` em 15/12/2026: `found 0 vulnerabilities`.
