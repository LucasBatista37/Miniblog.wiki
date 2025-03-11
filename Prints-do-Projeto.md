# Principais Prints do Projeto

Esta página reúne todos os principais prints das telas da aplicação, com breves descrições de cada funcionalidade.

---

## Tela de Login

Nesta tela, o usuário insere **email** e **senha** para acessar o sistema.

![Tela de Login](https://github.com/user-attachments/assets/04a84d03-36fb-4470-a75a-185f88832154)

**Observações**:

- Caso as credenciais estejam incorretas, aparece uma mensagem de erro informando “senha incorreta”.
- Se o email estiver em formato incorreto, o sistema alerta o usuário para inserir um email válido.

---

## Tela de Cadastro

Aqui, o usuário pode criar uma nova conta preenchendo campos como **nome**, **email**, **senha** e **confirmação de senha**.

![Tela de Cadastro](https://github.com/user-attachments/assets/e8b85d2f-01dd-4291-839b-37ff8ec76b5d)

**Detalhes**:
- Após inserir os dados, o backend criptografa a senha e armazena no banco de dados.
- Todos os campos têm validação (confirmação de senha, campos vazios etc.).

---

## Tela Principal (Posts / Dashboard)

Ao fazer login, o usuário é direcionado para a tela **Posts** (ou **Dashboard**), onde pode ver postagens dele e de outros usuários.

![Tela Principal](https://github.com/user-attachments/assets/4a3f0848-26a3-4f1f-b0b2-a50d1758fffd)

**Recursos**:
- **Campo de pesquisa**: permite filtrar postagens.
- **Imagem e título** da publicação: identifica cada post.
- **Usuário que publicou** e **quantidade de Likes**: mostra autor e engajamento.
- **Botão “Ler”**: direciona para a tela onde o usuário pode ver todas as informações daquele post.

---

## Tela de Visualizar Post

Nesta tela, o usuário pode ver detalhes de um post específico. Ele chega aqui ao clicar em “Ver mais” na tela principal.

![Tela de Visualizar Post](https://github.com/user-attachments/assets/758112c7-625d-480b-8d80-6c5f43c4e3e8)

**Recursos**:
- **Imagem do post** em destaque.
- **Título**, **usuário que publicou**.
- **Descrição**: Descrição da postagem.

---

## Tela de Compartilhar Post

Nesta tela, o usuário publica novos posts e também pode visualizar, editar ou excluir os posts já criados por ele.

![Tela de Compartilhar Post](https://github.com/user-attachments/assets/7b8de85d-0eb7-4ffc-a95d-90d87a802926)

**Recursos**:
- **Inserir título** do post.
- **Adicionar link da imagem** para a publicação.
- **Tags**.
- **Conteúdo do post**.


---

## Tela de Editar Post

Nesta página, o usuário pode modificar o conteúdo de um post criado anteriormente.

![Tela de Editar Post](https://github.com/user-attachments/assets/3e77e8be-5e63-41ef-b5a8-1146e10dc6f1)

**Recursos**:
- **Editar título** e/ou texto do post.
- **Substituir a imagem**.
- **Conteúdo**.
- **Tags**.