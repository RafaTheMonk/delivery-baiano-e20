# Glossário

Os termos que aparecem na trilha, em uma ou duas linhas. Entre parênteses, a etapa em que o termo aparece primeiro.

| Termo | O que é |
|---|---|
| **401** | "Não sei quem é você": falta o token ou ele é inválido. (12) |
| **403** | "Sei quem é você, mas você não pode": o perfil não tem permissão. (13) |
| **API** | Um programa que responde a outros programas, aqui em JSON pela web. (08) |
| **Anonimizar** | Apagar o que identifica a pessoa e manter o resto, como o valor do pedido para a contabilidade. (14) |
| **Auditoria** | O registro de quem acessou o quê e quando, num arquivo que só cresce. (14) |
| **bcrypt** | O jeito de guardar senha: um hash lento e com salt, que não se desfaz. (12) |
| **Branch** | Uma linha de trabalho separada no Git. Uma por tarefa, e ela entra na `main` por pull request. (01) |
| **Camadas** | Rota, controller, service e repository: cada arquivo com um trabalho só. Ver a [arquitetura](arquitetura.md). (10) |
| **Centavos** | O dinheiro fica em número inteiro de centavos (4600 é R$ 46,00), porque `0.1 + 0.2` não dá `0.3` no computador. (02) |
| **Chave estrangeira** | Coluna que aponta para outra tabela: o item do pedido aponta para o produto. (09) |
| **Commit** | Uma fotografia do projeto com uma mensagem no padrão `tipo: descrição`, como `feat: rota de pedidos`. (01) |
| **Consentimento** | A prova de que a pessoa aceitou o aviso de privacidade: qual versão e quando. (14) |
| **Consulta parametrizada** | SQL com `$1` no lugar do valor. O valor vai separado, o que impede SQL injection. (16) |
| **Container** | Um programa rodando isolado, com tudo de que precisa, igual em qualquer máquina. (17) |
| **Controller** | Lê a requisição, chama o service e responde com o status HTTP. (10) |
| **CSV** | Planilha em texto, uma linha por registro. Abre no Excel. (07) |
| **Docker Compose** | Sobe vários containers juntos a partir do `compose.yaml`. (17) |
| **`.env`** | Arquivo com os segredos da máquina (senha do banco, segredo do token). Nunca vai para o Git; o `.env.example` vai. (13) |
| **ES modules** | `import` e `export`, o jeito padrão de dividir o código em arquivos. (05) |
| **Express** | A biblioteca que monta o servidor HTTP da API. (08) |
| **Hash** | Uma "impressão digital" do texto, que não dá para desfazer. (12) |
| **HTTPS** | HTTP com criptografia. Aqui, o Nginx cuida dela. (17) |
| **JSON** | O formato de texto dos dados que a API recebe e devolve. (06) |
| **JWT** | O token do login. Leva o `id` e o perfil, assinado com o segredo do `.env`. (12) |
| **LGPD** | A lei que diz como tratar dados pessoais no Brasil. (14) |
| **Middleware** | Função que roda antes da rota: confere o token, o perfil, limpa o corpo. (08) |
| **Model** | Classe que representa uma coisa do negócio: `Produto`, `ItemPedido`, `Pedido`. (04) |
| **Nginx** | O servidor na porta da frente: recebe em HTTPS e repassa para a API. (17) |
| **npm** | O instalador de bibliotecas do Node e quem roda os scripts do `package.json`. (05) |
| **Pool** | Um conjunto de conexões com o banco reaproveitadas entre as requisições. (16) |
| **Pull request (PR)** | O pedido para juntar uma branch na `main`, com revisão de outra pessoa antes. (01) |
| **Repository** | O arquivo que só lê e grava os dados, no banco ou em arquivo. (06) |
| **Rota** | A ligação entre um endereço (`POST /pedidos`) e quem atende. (08) |
| **Salt** | Um valor aleatório misturado à senha antes do hash, para duas senhas iguais darem hashes diferentes. (12) |
| **Service** | Onde moram as regras do negócio, sem saber de HTTP. (10) |
| **SQL injection** | Ataque que cola comando SQL dentro de um valor. A consulta parametrizada impede. (16) |
| **Status HTTP** | O número da resposta: 200 ok, 201 criado, 400 dado inválido, 401, 403, 404 não existe, 500 erro do servidor. (08) |
| **Supabase** | Um PostgreSQL na nuvem, com painel para ver as tabelas. (16) |
| **Tag** | Um nome fixo para um commit, como `v1.1.0` ou `etapa-08`. (17) |
| **Teste automático** | Código que confere o código. Roda com `npm test`. (15) |
| **Versão semântica** | `MAIOR.MENOR.CORREÇÃO`: 1.0.0 para 1.1.0 é novidade que não quebra nada. (17) |
