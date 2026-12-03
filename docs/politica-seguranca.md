# Política de segurança do Delivery

Equipe e20 (repositório do professor) - versão de 03/12/2026

## 1. Objetivo

- Estas regras valem para quem mexe no código do Delivery (a equipe) e para quem usa o sistema na loja (a Dona Ju e a cozinha).
- Toda regra aqui dá para conferir: no repositório, no banco ou na tela do sistema.

## 2. Perfis e permissões

- Existem três perfis com conta: cliente, cozinha e admin. Quem ainda não entrou é visitante.
- Quem se cadastra pelo site nasce cliente. O perfil nunca vem do formulário de cadastro.
- Só a admin cria contas de cozinha e de admin.
- A matriz completa está em [matriz-permissoes.md](matriz-permissoes.md). Rota nova só entra no código depois de ganhar uma linha na matriz.

## 3. Senhas

- Senha com no mínimo 8 caracteres.
- A senha é guardada só como hash (bcrypt), nunca como texto e nunca criptografada.
- Ninguém vê a senha de ninguém, nem a admin. Quem esquece cria uma nova.
- O login responde a mesma mensagem para e-mail errado e para senha errada.

## 4. Segredos

- Senha do banco e segredo do token nunca vão para o Git. Eles moram no `.env`, que entra no `.gitignore` antes do primeiro commit, e o repositório leva só o `.env.example`, sem os valores. O segredo do token fica no código só até a Aula 25.
- `git status` antes de todo commit, para ver o que vai subir.
- Na máquina compartilhada do laboratório, apagar a credencial do GitHub ao sair: `cmdkey /delete:git:https://github.com`.
- Senha não vai em print, em issue nem em grupo de WhatsApp.

## 5. Dados dos clientes

- Telefone e endereço do cliente só aparecem para a cozinha e para a admin.
- Print da fila com telefone não vai para grupo de WhatsApp nem para rede social.
- Nos testes, só dados inventados. Dado de cliente de verdade não entra no repositório, e a pasta `data/` fica fora do Git.
- O cliente pode pedir para ver e para apagar os dados dele (LGPD, Aula 26).

## 6. Cópias de segurança

- O código tem cópia no GitHub a cada push. Nada fica só na máquina do laboratório.
- Cópia do banco uma vez por dia, guardada fora do servidor (detalhada na Aula 33).
- Uma vez por mês, testar se a cópia volta.

## 7. Se algo der errado

- Senha ou segredo foi para o GitHub: trocar na hora e avisar a Dona Ju. Apagar o commit não basta, porque o histórico guarda.
- Conta invadida: a admin bloqueia a conta e a pessoa cria uma senha nova.
- Site fora do ar: avisar os clientes no WhatsApp da loja e registrar numa issue o dia, a hora e o que aconteceu.

## 8. Quem revisa e quando

- O Scrum Master revisa este documento no fim de cada sprint.
- Mudança nesta política entra por pull request, com revisão de outra pessoa.
- Toda rota nova confere a matriz antes do merge.
