# Meu Primeiro Filho(a)

App para acompanhar os filhos do nascimento aos 2 anos: dados do bebê com foto, vacinas, agenda, diário, álbuns de fotos (1 a 12 meses e aniversários de 1 e 2 anos, até 20 fotos cada) e dicas de cuidados. Aceita vários filhos. Funciona no GitHub Pages, pode ser instalado no celular e funciona sem internet.

## Já usava a versão anterior com a nuvem? Atualize as regras

Esta versão guarda também as **fotos** na nuvem. Abra no Firebase **Firestore Database → Regras**, apague tudo, cole o conteúdo novo do arquivo `firestore.rules` e clique em **Publicar**. Sem isso, os dados sobem, mas as fotos aparecem com o erro `permission-denied`.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro |
| `manifest.webmanifest` | Nome, cores e ícone do app instalado |
| `sw.js` | Faz o app funcionar sem internet |
| `firebase-config.js` | Liga a opção "Salvar na nuvem" (veja abaixo) |
| `firestore.rules` | Regras de segurança da nuvem: cada pessoa só vê os próprios dados |
| `icons/` | O ícone em vários tamanhos |

## Ligar a opção "Salvar na nuvem" (uma vez só, uns 10 minutos)

Sem esta configuração o app funciona normalmente e salva só no aparelho. A opção de nuvem fica escondida.

1. **Criar o projeto**
   Acesse https://console.firebase.google.com, entre com sua conta Google e clique em **Criar um projeto**. Dê um nome, por exemplo `meu-primeiro-filho`. Pode desativar o Google Analytics. O plano gratuito (Spark) é suficiente.

2. **Ativar o login com Google**
   No menu à esquerda, abra **Criação → Authentication → Vamos começar**. Em **Método de login**, escolha **Google**, ative, informe seu e-mail de suporte e clique em **Salvar**.

3. **Autorizar o endereço do seu site**
   Ainda em Authentication, abra **Configurações → Domínios autorizados → Adicionar domínio** e digite `SEU-USUARIO.github.io`, trocando pelo seu usuário do GitHub.

4. **Criar o banco de dados**
   Abra **Criação → Firestore Database → Criar banco de dados**. Escolha o local `southamerica-east1 (São Paulo)` e o **modo de produção**.
   Depois abra a aba **Regras**, apague o que estiver lá, cole todo o conteúdo do arquivo `firestore.rules` e clique em **Publicar**.

5. **Pegar a configuração**
   Clique na engrenagem → **Configurações do projeto**. Em **Seus apps**, clique no ícone **`</>`** (Web), dê um apelido e clique em **Registrar app**.
   O Firebase mostra um bloco `const firebaseConfig = { ... }`. Copie só a parte entre chaves `{ ... }`.

6. **Colar no app**
   Abra o `firebase-config.js` e troque a última linha:
   ```js
   window.FIREBASE_CONFIG = null;
   ```
   por:
   ```js
   window.FIREBASE_CONFIG = { apiKey: "...", authDomain: "...", projectId: "...", storageBucket: "...", messagingSenderId: "...", appId: "..." };
   ```
   Pode editar direto no GitHub: abra o arquivo, clique no lápis, cole e depois clique em **Commit changes**.

A `apiKey` do Firebase não é uma senha: ela pode ficar pública no site. Quem protege os dados são as regras do passo 4.

## Como usar a nuvem

- No topo do app, toque em **Nuvem e backup → Entrar com Google**.
- Dados, agenda, diário e fotos de todos os filhos vão para a nuvem automaticamente.
- O app salva sozinho, inclusive as fotos (guardadas no próprio aparelho).
- Em outro celular, entre com a mesma conta Google e os dados aparecem.
- Se o aparelho e a nuvem tiverem dados diferentes, o app pergunta quais você quer manter.
- Para os dois responsáveis acompanharem juntos, os dois precisam entrar com a **mesma conta Google**.
