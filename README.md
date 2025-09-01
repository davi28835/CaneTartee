# 🎨 CaneTarte - Loja de Materiais Escolares

Uma loja online moderna para materiais escolares, construída com tecnologias web atuais.

## 🚀 Deploy no GitHub Pages

### **Passos para funcionar no GitHub Pages:**

1. **Criar repositório no GitHub:**
   - Nome: `canetarte`
   - Público
   - Não inicializar com README

2. **Fazer push do código:**
   ```bash
   git init
   git add .
   git commit -m "Primeiro commit - CaneTarte"
   git branch -M main
   git remote add origin https://github.com/SEU_USUARIO/canetarte.git
   git push -u origin main
   ```

3. **Ativar GitHub Pages:**
   - Vá em Settings → Pages
   - Source: Deploy from a branch
   - Branch: main
   - Folder: / (root)
   - Salve

4. **Seu site estará em:**
   `https://SEU_USUARIO.github.io/canetarte`

### **⚠️ IMPORTANTE:**
- **Substitua `SEU_USUARIO` pelo seu nome de usuário do GitHub**
- O GitHub Pages só serve arquivos estáticos (HTML, CSS, JS)
- O servidor Node.js (`server.js`) NÃO funciona no GitHub Pages
- Use o arquivo `index.html` criado especificamente para isso

## 🌟 Outras Opções de Deploy

### **Vercel (Recomendado):**
```bash
npm install -g vercel
vercel login
vercel
```

### **Netlify:**
```bash
npm install -g netlify-cli
netlify login
netlify deploy
```

## 📁 Estrutura do Projeto

```
canetarte.base44.app/
├── index.html          # Página principal para GitHub Pages
├── 404.html           # Página 404 para SPA routing
├── _redirects          # Redirecionamentos para Netlify
├── vercel.json         # Configuração do Vercel
├── static/             # Arquivos estáticos (CSS, JS)
├── manifest.json       # PWA manifest
└── README.md           # Este arquivo
```

## 🔧 Tecnologias

- HTML5
- CSS3 (Tailwind CSS)
- JavaScript
- PWA (Progressive Web App)

## 📱 Funcionalidades

- Interface responsiva
- Design moderno
- PWA ready
- Otimizado para mobile

## 🚨 Solução de Problemas

### **Se não funcionar no GitHub Pages:**
1. Verifique se o repositório é público
2. Confirme se o GitHub Pages está ativado
3. Aguarde alguns minutos para o deploy
4. Verifique se todos os arquivos foram enviados

### **Para desenvolvimento local:**
```bash
npm start
# ou
node server.js
```

## 📞 Suporte

Se tiver problemas, verifique:
1. Console do navegador (F12)
2. Logs do GitHub Actions
3. Configurações do repositório

---

**Desenvolvido por Base44** 🚀

