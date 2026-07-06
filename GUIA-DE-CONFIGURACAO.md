# Fynancer + WhatsApp — Guia de configuração

Este pacote tem o app completo (frontend) e o "cérebro" que recebe suas mensagens do WhatsApp (backend), tudo pronto pra rodar no Netlify. Siga na ordem.

---

## Parte 1 — Subir o projeto no GitHub

1. Crie uma conta em **github.com** (se ainda não tiver)
2. Clique no **+** no canto superior direito → **New repository**
3. Nome: `fynancer` → deixe **Public** ou **Private** (tanto faz) → **Create repository**
4. Na página do repositório vazio, clique em **"uploading an existing file"**
5. Arraste TODOS os arquivos e pastas deste pacote (mantendo a estrutura de pastas) para dentro
6. Clique em **Commit changes**

## Parte 2 — Conectar ao Netlify

1. Acesse **app.netlify.com** e crie a conta (pode usar "Sign up with GitHub", fica mais fácil)
2. Clique em **"Add new site"** → **"Import an existing project"**
3. Escolha **GitHub** e autorize o acesso
4. Selecione o repositório `fynancer`
5. Confirme as configurações (o Netlify vai detectar sozinho o `netlify.toml`) → **Deploy site**
6. Espere o deploy terminar (1-2 minutos). Você vai receber uma URL tipo `https://algumnome.netlify.app` — **guarde essa URL**, você vai precisar dela no próximo passo

## Parte 3 — Criar o app no Meta for Developers (WhatsApp)

1. Acesse **developers.facebook.com** → crie a conta com seu Facebook (ou crie um Facebook novo só pra isso, se preferir)
2. Vá em **"My Apps"** → **"Create App"**
3. Escolha o tipo **"Business"** → dê um nome (ex: Fynancer) → Create app
4. No painel do app, procure o produto **WhatsApp** e clique em **Set up**
5. Isso te dá um **número de teste do WhatsApp** gratuito e um **Access Token temporário** — copie esse token
6. Ainda nessa tela, anote também o **Phone Number ID** (aparece ao lado do número de teste)
7. Vá em **WhatsApp → Configuration**. Em **Webhook**, clique em **Edit**:
   - **Callback URL**: `https://SEU-SITE.netlify.app/.netlify/functions/webhook` (troque pela sua URL do Netlify)
   - **Verify token**: invente uma senha qualquer, ex: `fynancer2026` (guarde ela, vai usar no próximo passo)
   - Clique em **Verify and save**
8. Em **Webhook fields**, marque **messages** para receber as mensagens

## Parte 4 — Configurar as chaves secretas no Netlify

1. No painel do Netlify, vá em **Site configuration → Environment variables**
2. Adicione estas 3 variáveis:
   - `WHATSAPP_VERIFY_TOKEN` → a senha que você inventou no passo anterior (ex: `fynancer2026`)
   - `WHATSAPP_TOKEN` → o Access Token que a Meta te deu
   - `WHATSAPP_PHONE_ID` → o Phone Number ID que você anotou
3. Vá em **Deploys** → **Trigger deploy** → **Deploy site** (pra aplicar as novas variáveis)

## Parte 5 — Testar

1. No painel da Meta, em **WhatsApp → API Setup**, tem uma lista de "números de teste" — adicione seu próprio número de celular ali (ele te manda um código de verificação)
2. Pelo seu WhatsApp de verdade, mande uma mensagem pro número de teste da Meta, tipo: `Mercado 85`
3. Você deve receber uma resposta automática confirmando, e o gasto aparece no seu app Fynancer

---

### Como o app entende sua mensagem
- **"Mercado 85"** → gasto de R$85 em Alimentação
- **"Uber 23,50"** → gasto de R$23,50 em Transporte
- **"Recebi salario 3000"** → receita de R$3000
- Palavras como aluguel, farmácia, netflix, uber etc. já são reconhecidas automaticamente por categoria. Outras vão para "Outros".

### Se algo não funcionar
- A tela do Meta mostra o histórico de mensagens recebidas em **WhatsApp → Configuration → Webhook** — dá pra ver se a mensagem chegou
- No Netlify, em **Functions**, dá pra ver os logs de erro da função `webhook`
- O número de teste da Meta expira o Access Token a cada 24h no plano gratuito — se parar de responder, é só gerar um token novo e atualizar a variável `WHATSAPP_TOKEN` no Netlify
