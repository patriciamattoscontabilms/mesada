# Mesada da semana — como colocar no ar (Firebase + GitHub Pages)

O app funciona no navegador do tablet e do celular, sem o Claude. Os dados ficam no **Firebase**, um serviço gratuito do Google, e o app fica hospedado de graça no **GitHub Pages**.

Tempo: 20 a 30 minutos, uma vez só.

---

## Parte 1 — Firebase (onde ficam os dados)

1. **Criar o projeto**
   Entre em https://console.firebase.google.com com sua conta Google → **Adicionar projeto** → dê o nome `mesada` → pode desativar o Google Analytics → **Criar projeto**.

2. **Criar o banco de dados**
   No menu da esquerda: **Criação → Firestore Database → Criar banco de dados**.
   Local: `southamerica-east1 (São Paulo)`. Modo: **produção**. → **Criar**.

3. **Ligar o login por e-mail**
   Menu: **Criação → Authentication → Vamos começar → E-mail/senha** → ative a primeira chave → **Salvar**.

4. **Criar a conta da família**
   Ainda em Authentication, aba **Usuários → Adicionar usuário**.
   Coloque um e-mail seu e uma senha nova. É essa conta que você vai usar para entrar no tablet e no celular.

5. **Colar as regras de segurança**
   Em **Firestore Database → aba Regras**, apague tudo e cole o conteúdo do arquivo `firestore.rules`.
   Troque `SEU_EMAIL_AQUI@gmail.com` pelo e-mail do passo 4 → **Publicar**.
   Assim, só a conta da família consegue ler e gravar os dados.

6. **Pegar a configuração do app**
   Clique na engrenagem ⚙ ao lado de "Visão geral do projeto" → **Configurações do projeto**.
   Lá embaixo, em "Seus apps", clique no ícone **</>** (Web) → apelido `mesada` → **Registrar app**.
   Vai aparecer um bloco `firebaseConfig = { apiKey: ..., authDomain: ..., ... }`.
   Abra o arquivo `index.html` num editor de texto (Bloco de Notas serve), encontre o trecho **CONFIGURAÇÃO** no começo e troque cada `COLE_AQUI` pelo valor correspondente. Salve.

7. **Autorizar o endereço do GitHub** (faça depois da Parte 2)
   Em **Authentication → Configurações → Domínios autorizados → Adicionar domínio**, coloque `patriciamattoscontabilms.github.io`.

---

## Parte 2 — GitHub Pages (onde o app fica)

1. Entre em https://github.com → botão **+** no alto → **New repository**.
   Nome: `mesada`. Marque **Public**. → **Create repository**.
2. Na página do repositório, clique em **uploading an existing file**, arraste `index.html`, `firestore.rules` e `README.md` → **Commit changes**.
3. Vá em **Settings → Pages**. Em "Branch", escolha **main** e **/(root)** → **Save**.
4. Em 1 ou 2 minutos o app estará em:
   **https://patriciamattoscontabilms.github.io/mesada/**

> A configuração do Firebase fica visível no arquivo público. Isso é normal no Firebase: quem protege os dados são as regras do passo 5 e a senha da família.

---

## Parte 3 — Usar

**No seu celular:** abra o endereço → entre com o e-mail e a senha da família → **Mãe ou pai** → senha do painel **1234**.
- Em **Tarefas e valores**, toque em **Carregar as tarefas combinadas** (só na primeira vez).
- Em **Ajustes**, coloque o nome da sua filha e troque a senha do painel.
- No menu do navegador: **Adicionar à tela inicial**.

**No tablet dela:** abra o mesmo endereço → entre com o e-mail e a senha da família → **Sou eu, a filha** → adicione à tela inicial.

**Avisos:** quando ela marca uma tarefa, o painel dos pais mostra o aviso na hora (e vibra no Android), desde que o app esteja aberto no celular. O que vocês ainda não viram fica destacado como novo.
