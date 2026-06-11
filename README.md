# Bolao Copa 2026

Aplicacao web de bolao para a Copa do Mundo FIFA 2026 (EUA, Canada, Mexico).
Single-page app em HTML/JS puro + Firebase Firestore e Authentication.

---

## Setup rapido (5 passos)

### 1. Firebase - Banco de dados e autenticacao

1. Acesse https://console.firebase.google.com
2. Adicionar projeto, siga o assistente
3. Build > Firestore Database > Criar banco de dados > Modo de teste
4. Build > Authentication > Comecar > E-mail/Senha > Ativar
5. Configuracoes do projeto > Geral > Seus apps > Adicionar app Web
   Copie o objeto firebaseConfig

### 2. Configurar o arquivo

Abra index.html num editor de texto e substitua o bloco:

    const FIREBASE_CONFIG = {
      apiKey: "",
      authDomain: "",
      projectId: "",
      storageBucket: "",
      messagingSenderId: "",
      appId: ""
    };

Opcional: altere o codigo admin (padrao: copa2026admin):
    const ADMIN_CODE = 'copa2026admin';

### 3. Hospedar no GitHub Pages

1. Crie um repositorio publico no GitHub
2. Renomeie o arquivo para index.html e faca upload
3. Settings > Pages > Source: main / root > Save
4. URL: https://SEU_USUARIO.github.io/NOME_DO_REPO

### 4. Autorizar o dominio no Firebase

No Firebase Console:
Authentication > Settings > Authorized domains > Add domain
Adicione SEU_USUARIO.github.io

### 5. Inicializar o bolao

1. Acesse a URL publica e crie sua conta usando o codigo admin
2. Va em Admin > Inicializar Jogos Demo
3. Compartilhe o link com os amigos!

---

## Arquivos

- index.html: Aplicacao completa
- README.md: Este guia
- bolao-copa-2026-documentacao.pdf: Documentacao tecnica

---

## Tecnologias

- Frontend: HTML5, CSS3, JavaScript ES2022
- Banco de dados: Firebase Firestore (NoSQL)
- Autenticacao: Firebase Authentication (Email/Senha)
- Hospedagem: GitHub Pages / Netlify
- Firebase SDK: v10.7.1 (CDN)

---

## Regras de pontuacao

### Rotina 1 - Placares
- Placar exato: 5 pts
- Resultado correto (vencedor/empate): 3 pts
- Gols de um dos times corretos: 1 pt

### Rotina 2 - Eventos por rodada
Apostas: cartoes amarelos, expulsoes, escanteios, gols de penalti, artilheiro
- Todos os 5 eventos corretos: 5 pts
- 2 a 4 eventos corretos: 3 pts
- 1 evento correto: 1 pt

---

## Seguranca

- O codigo admin (ADMIN_CODE) deve ser alterado antes de publicar
- As regras do Firestore em Modo de Teste expiram em 30 dias

---

## Suporte

Para duvidas tecnicas, consulte bolao-copa-2026-documentacao.pdf
