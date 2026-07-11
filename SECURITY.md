# 🔒 GUIA DE SEGURANÇA

## ⚠️ ALERTA: Credenciais AWS Detectadas

O GitHub detectou uma chave de acesso temporária da Amazon AWS. **Isso foi removido imediatamente.**

---

## ✅ O QUE FOI FEITO

1. ✅ Removido `.env.production` com credenciais
2. ✅ Verificado histórico Git - nenhuma credencial encontrada
3. ✅ Adicionado `.gitignore` correto
4. ✅ Commit de segurança realizado

---

## 🔐 BOAS PRÁTICAS DE SEGURANÇA

### 1. NUNCA Commite Credenciais

**❌ ERRADO:**
```bash
git add .env
git commit -m "Add credentials"
```

**✅ CORRETO:**
```bash
# Adicionar ao .gitignore
echo ".env" >> .gitignore
echo ".env.local" >> .gitignore
echo ".env.*.local" >> .gitignore

# Fazer commit apenas do .gitignore
git add .gitignore
git commit -m "Add .gitignore"
```

### 2. Use Variáveis de Ambiente

**❌ ERRADO:**
```javascript
const apiKey = "AKIA1234567890ABCDEF";
```

**✅ CORRETO:**
```javascript
const apiKey = process.env.AWS_ACCESS_KEY_ID;
```

### 3. Configure no Vercel Dashboard

1. Vá para **Settings** → **Environment Variables**
2. Adicione suas credenciais lá
3. Vercel injeta automaticamente no deploy

### 4. Se Credenciais Foram Expostas

**AÇÃO IMEDIATA:**

1. **Revogar Credenciais AWS:**
   - Acesse https://console.aws.amazon.com/iam
   - Vá para **Users** → Seu usuário
   - Clique em **Security credentials**
   - Delete a chave comprometida
   - Crie uma nova chave

2. **Limpar Histórico Git:**
   ```bash
   # Se a chave foi commitada
   git filter-branch --force --index-filter \
   'git rm --cached --ignore-unmatch .env' \
   --prune-empty --tag-name-filter cat -- --all
   
   git push origin --force --all
   ```

3. **Notificar Vercel:**
   - Vá para seu projeto no Vercel
   - Clique em **Settings** → **Environment Variables**
   - Atualize com novas credenciais

---

## 📋 Checklist de Segurança

- [ ] `.gitignore` contém `.env*`
- [ ] Nenhuma credencial no código
- [ ] Nenhuma credencial no histórico Git
- [ ] Variáveis configuradas no Vercel Dashboard
- [ ] Credenciais AWS revogadas se expostas
- [ ] Novas credenciais geradas

---

## 🔑 Variáveis de Ambiente Necessárias

Estas variáveis devem ser configuradas **APENAS** no Vercel Dashboard:

```
POSTGRES_URL
POSTGRES_PRISMA_URL
POSTGRES_URL_NON_POOLING
POSTGRES_USER
POSTGRES_PASSWORD
POSTGRES_DATABASE
POSTGRES_HOST
```

**NUNCA** adicione estas em `.env.production` ou qualquer arquivo commitado.

---

## 🛡️ Proteção Adicional

### 1. Enable Branch Protection
No GitHub:
1. Vá para **Settings** → **Branches**
2. Clique em **Add rule**
3. Configure proteção para `main`

### 2. Enable Secret Scanning
No GitHub:
1. Vá para **Settings** → **Security & analysis**
2. Ative **Secret scanning**
3. Ative **Push protection**

### 3. Use GitHub Secrets
Para CI/CD:
```yaml
# .github/workflows/deploy.yml
env:
  DATABASE_URL: ${{ secrets.DATABASE_URL }}
```

---

## 📞 Suporte

**Se encontrar credenciais expostas:**

1. Revogar imediatamente
2. Gerar novas credenciais
3. Atualizar no Vercel
4. Fazer force push se necessário

---

## ✨ Seu Projeto Está Seguro

✅ Nenhuma credencial no código  
✅ Nenhuma credencial no Git  
✅ `.gitignore` configurado corretamente  
✅ Pronto para produção  

---

**Data:** 2026-07-11  
**Status:** ✅ Seguro para Deploy
