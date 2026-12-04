# Requisições da API (Aula 16)

Conferido de novo em 03/12/2026, depois das camadas (Aula 20): as 11 deram o mesmo resultado.

Ligar o servidor: `npm run api`. Testar em outro terminal, no Git Bash.

| # | Requisição | Esperado | Deu certo? |
|---|---|---|---|
| 1 | `curl -i localhost:3000/produtos` | 200, os 5 pratos ativos | sim |
| 2 | `curl -i localhost:3000/produtos/3` | 200, a moqueca | sim |
| 3 | `curl -i localhost:3000/produtos/50` | 404, prato 50 não existe | sim |
| 4 | `POST /pedidos` com 3 acarajés para a Barra às 12h | 201, total 4200 | sim |
| 5 | `POST /pedidos` para Liberdade | 400, não entregamos em Liberdade | sim |
| 6 | `POST /pedidos` com o prato 99 | 400, prato 99 não existe | sim |
| 7 | `curl -i localhost:3000/pedidos/1` | 200, o pedido 1 | sim |
| 8 | `curl -i localhost:3000/pedidos/999` | 404, pedido 999 não existe | sim |
| 9 | `PATCH /pedidos/1/status` com "saiu para entrega" | 200, o pedido com o status novo | sim |
| 10 | `PATCH /pedidos/1/status` com "voando" | 400, status inválido | sim |
| 11 | `PATCH /pedidos/999/status` com "entregue" | 404, pedido 999 não existe | sim |

## Os comandos completos

```bash
curl -i -X POST localhost:3000/pedidos \
  -H "Content-Type: application/json" \
  -d '{"cliente":"Joana","bairro":"Barra","hora":12,"itens":[{"id":1,"qtd":3}]}'
curl -i -X PATCH localhost:3000/pedidos/1/status \
  -H "Content-Type: application/json" \
  -d '{"status":"saiu para entrega"}'
```

## Login (Aula 24)

| # | Requisição | Esperado | Deu certo? |
|---|---|---|---|
| L1 | POST /auth/cadastro com Joana, senha acaraje123 | 201, perfil cliente, sem senha | sim |
| L2 | o mesmo cadastro de novo | 400, e-mail já cadastrado | sim |
| L3 | cadastro com "perfil": "admin" no corpo | 201, perfil cliente | sim |
| L4 | cadastro com a senha 123 | 400, pelo menos 8 caracteres | sim |
| L5 | POST /auth/login com a senha certa | 200, token | sim |
| L6 | POST /auth/login com a senha errada | 401, e-mail ou senha inválidos | sim |
| L7 | GET /auth/eu sem token | 401, faça login para continuar | sim |
| L8 | GET /auth/eu com o token | 200, Joana sem a senha | sim |

```bash
curl -i -X POST localhost:3000/auth/cadastro \
  -H "Content-Type: application/json" \
  -d '{"nome":"Joana","email":"joana@email.com","telefone":"71999990000","senha":"acaraje123"}'
curl -i -X POST localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"joana@email.com","senha":"acaraje123"}'
TOKEN=cole-aqui-o-token
curl -i localhost:3000/auth/eu -H "Authorization: Bearer $TOKEN"
curl -i localhost:3000/auth/eu
```

No `data/usuarios.json` (fora do Git), o `senhaHash` começa com `$2b$10$` e a senha de verdade não aparece em lugar nenhum.

## Perfis e ataques (Aula 25)

As 11 da Aula 16 agora precisam de token: cliente para criar e ver o pedido,
cozinha ou admin para mudar o status.

| # | Requisição | Esperado | Deu certo? |
|---|---|---|---|
| P1 | POST /pedidos sem token | 401, faça login para continuar | sim |
| P2 | POST /pedidos com o token da Joana | 201, o pedido com o usuarioId da Joana | sim |
| P3 | POST /pedidos com o token da cozinha | 403, seu perfil não tem permissão | sim |
| P4 | GET /pedidos/meus com o token da Joana | 200, só os pedidos dela | sim |
| P5 | GET /pedidos/1 com o token do Carlos | 403, esse pedido não é seu | sim |
| P6 | GET /pedidos/1 com o token da cozinha | 200, o pedido 1 | sim |
| P7 | GET /pedidos (a fila) com o token da Joana | 403 | sim |
| P8 | GET /pedidos (a fila) com o token da cozinha | 200, a fila | sim |
| P9 | PATCH /pedidos/1/status com o token da Joana | 403 | sim |
| P10 | PATCH /pedidos/1/status com o token da cozinha, "em preparo" | 200, status novo | sim |
| P11 | GET /relatorios/pedidos.csv com o token da cozinha | 403 | sim |
| P12 | GET /relatorios/pedidos.csv com o token da Ju | 200, a planilha | sim |
| A1 | login com e-mail e senha ' OR '1'='1 | 401, e-mail ou senha inválidos | sim |
| A2 | cadastro com nome <script>alert(1)</script> | 400, nome inválido | sim |
| A3 | cadastro com o e-mail beto-sem-arroba | 400, e-mail inválido | sim |
| A4 | pedido com "itens": [null] (antes dava 500) | 400, item inválido | sim |
| A5 | pedido com "qtd": "3", em texto | 400, item inválido | sim |
| A6 | cadastro com "perfil": "admin" no corpo | 201, perfil cliente | sim |
| A7 | login com "email": {"$ne": null} | 401, e-mail ou senha inválidos | sim |
| A8 | pedido com cliente =HYPERLINK("x") | 400, nome do cliente inválido | sim |

Tokens para testar no Git Bash (a cozinha e a admin vêm do `node src/criar-usuario.js`):

```bash
login() {
  curl -s -X POST localhost:3000/auth/login -H "Content-Type: application/json" \
    -d "{\"email\":\"$1\",\"senha\":\"$2\"}" | sed -E 's/.*"token":"([^"]*)".*/\1/'
}
JOANA=$(login joana@email.com acaraje123)
COZINHA=$(login cozinha@delivery.com senha-da-cozinha-1)
curl -i localhost:3000/pedidos -H "Authorization: Bearer $COZINHA"
```

Sobre os ataques:

- **A1 e A7 (injeção):** aqui não tem SQL, então o `' OR '1'='1` é só um e-mail que não existe. Quando o banco chegar, a proteção é a mesma da Aula 17: o valor vai separado do comando, no lugar do `$1`, e nunca colado no texto do SQL.
- **A2 (XSS):** se esse nome fosse aceito e depois aparecesse numa página com `innerHTML`, o navegador rodaria o script. A defesa tem duas pontas: validar na entrada (Aula 25) e mostrar com `textContent`, nunca com `innerHTML`.
- **A8 (fórmula no CSV):** um nome começando com `=` vira fórmula quando a Dona Ju abre a planilha no Excel. A lista de permitidos já barra.

## LGPD (Aula 26)

A partir daqui, todo cadastro precisa de `"aceitouPrivacidade": true` no corpo,
inclusive os das seções anteriores (login da Aula 24, A2, A3 e A6 da Aula 25).
Com ele, dão o mesmo resultado de antes.

| # | Requisição | Esperado | Deu certo? |
|---|---|---|---|
| L1 | cadastro sem aceitouPrivacidade | 400, aceite o aviso de privacidade | sim |
| L2 | cadastro com "aceitouPrivacidade": "sim" (texto) | 400 | sim |
| L3 | cadastro com "aceitouPrivacidade": true | 201, consentimento com versão e data | sim |
| L4 | GET /privacidade.html no navegador | 200, o aviso | sim |
| L5 | DELETE /auth/conta sem token | 401 | sim |
| L6 | DELETE /auth/conta com o token da cozinha | 403 | sim |
| L7 | DELETE /auth/conta com o token da Joana | 200, conta excluída, 1 pedido anonimizado | sim |
| L8 | login com o e-mail e a senha da Joana | 401, e-mail ou senha inválidos | sim |
| L9 | GET /auth/eu com o token antigo da Joana | 401, usuário não existe mais | sim |
| L10 | GET /pedidos/1 com o token da cozinha | 200, cliente "Cliente removido", total igual | sim |
| L11 | cadastro de novo com joana@email.com | 201, o e-mail ficou livre | sim |
| L12 | procurar "senha" e "eyJ" (token) no data/auditoria.log | nenhuma linha | sim |

```bash
curl -s -X POST localhost:3000/auth/cadastro -H "Content-Type: application/json" \
  -d '{"nome":"Joana","email":"joana@email.com","senha":"acaraje123","aceitouPrivacidade":true}'
JOANA=$(login joana@email.com acaraje123)
curl -i -X DELETE localhost:3000/auth/conta -H "Authorization: Bearer $JOANA"
tail -n 5 data/auditoria.log
```

A auditoria fica em `data/auditoria.log` (fora do Git), uma linha por acesso a
`/auth`, `/pedidos` e `/relatorios`, com quando, quem, o quê, o status e o IP.
Senha, token e corpo da requisição nunca entram.
