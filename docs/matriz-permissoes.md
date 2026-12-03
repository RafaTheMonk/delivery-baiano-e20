# Matriz de permissões do Delivery

Quem pode usar cada rota da API. "sim" pode, "não" não pode, "só o seu" vê só o que é dele.

Quem não entrou e tenta uma rota protegida recebe **401**.
Quem entrou e o perfil não pode recebe **403**.

| Rota | Visitante | Cliente | Cozinha | Admin |
|---|---|---|---|---|
| GET /produtos e GET /produtos/:id | sim | sim | sim | sim |
| GET /bairros | sim | sim | sim | sim |
| POST /auth/cadastro e POST /auth/login | sim | sim | sim | sim |
| POST /pedidos | não | sim | não | não |
| GET /pedidos/:id | não | só o seu | sim | sim |
| GET /pedidos (a fila) | não | não | sim | sim |
| PATCH /pedidos/:id/status | não | não | sim | sim |
| POST, PUT e DELETE /produtos | não | não | não | sim |
| GET /relatorios/pedidos.csv | não | não | não | sim |

## Perfis

- **Visitante:** ainda não entrou. Vê o cardápio e os bairros e cria a conta.
- **Cliente:** faz pedido e acompanha os próprios pedidos. Quem se cadastra pelo site nasce cliente.
- **Cozinha:** vê a fila e muda o status do pedido.
- **Admin (Dona Ju):** cuida do cardápio, dos preços e dos relatórios, e também vê a fila.

## Decisões da equipe

- Seguimos a especificação.
- Rotas da tabela que ainda não existem no código: GET /bairros, GET /pedidos (a fila) e POST, PUT e DELETE /produtos. As de /auth chegam na Aula 24 e o relatório na Aula 25. Elas ficam na tabela porque a matriz é o plano.
