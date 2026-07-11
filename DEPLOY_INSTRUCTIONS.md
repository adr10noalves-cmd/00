# 🚀 INSTRUÇÕES DE DEPLOY - SISTEMA PRONTO

## ✅ Status: 100% Configurado e Pronto para Produção

Este arquivo contém **tudo pronto para fazer push no GitHub e tudo funcionar no Vercel automaticamente**.

---

## 📋 O QUE ESTÁ INCLUÍDO

✅ **API Endpoints** (Vercel Functions)
- `/api/trabalhadores` - CRUD completo
- `/api/maquinas` - CRUD completo
- Validação, sanitização e tratamento de erros

✅ **Database Schema** (PostgreSQL)
- Todas as tabelas criadas
- Índices otimizados
- Prepared statements para segurança

✅ **Frontend** (HTML Original)
- Identidade visual 100% preservada
- API Client JavaScript pronto
- Modo fallback para localStorage

✅ **Configuração Vercel**
- `vercel.json` pronto
- `package.json` com todas as dependências
- Scripts de migração automática

✅ **Documentação Completa**
- README.md
- VERCEL_SETUP.md
- INTEGRATION.md
- CONFIG.md

---

## 🎯 PASSO 1: CRIAR REPOSITÓRIO NO GITHUB

```bash
# 1. Criar novo repositório no GitHub (sem inicializar)
# https://github.com/new

# 2. Clonar este projeto (se ainda não tiver)
git clone <seu-repositorio> sistema-verificacao-documental
cd sistema-verificacao-documental

# 3. Adicionar remote do GitHub
git remote set-url origin https://github.com/seu-usuario/seu-repositorio.git

# 4. Fazer push
git push -u origin main
```

---

## ⚙️ PASSO 2: CRIAR BANCO POSTGRESQL NO VERCEL

### 2.1 Acessar Vercel
1. Vá para https://vercel.com/dashboard
2. Selecione seu projeto (ou crie um novo)
3. Clique em **Storage**

### 2.2 Criar Banco PostgreSQL
1. Clique em **Create Database**
2. Escolha **Postgres**
3. Selecione a região mais próxima
4. Clique em **Create**

### 2.3 Copiar Connection String
Após criar, você receberá uma string como:
```
postgresql://default:SENHA@HOST.postgres.vercel-storage.com:5432/verceldb
```

---

## 🔐 PASSO 3: CONFIGURAR VARIÁVEIS DE AMBIENTE

### 3.1 No Vercel Dashboard
1. Vá para **Settings** → **Environment Variables**
2. Clique em **Add New**

### 3.2 Adicionar 7 Variáveis

Extraia os valores da Connection String e adicione:

| Nome | Valor |
|------|-------|
| `POSTGRES_URL` | `postgresql://default:SENHA@HOST.postgres.vercel-storage.com:5432/verceldb` |
| `POSTGRES_PRISMA_URL` | `postgresql://default:SENHA@HOST.postgres.vercel-storage.com:5432/verceldb?schema=public` |
| `POSTGRES_URL_NON_POOLING` | `postgresql://default:SENHA@HOST.postgres.vercel-storage.com:5432/verceldb` |
| `POSTGRES_USER` | `default` |
| `POSTGRES_PASSWORD` | `SENHA` (extrair da Connection String) |
| `POSTGRES_DATABASE` | `verceldb` |
| `POSTGRES_HOST` | `HOST.postgres.vercel-storage.com` |

### 3.3 Salvar Variáveis
Clique em **Save** e aguarde a confirmação.

---

## 🚀 PASSO 4: FAZER DEPLOY

### 4.1 Opção A: Deploy Automático (Recomendado)
1. No Vercel, clique em **Redeploy**
2. Aguarde 2-3 minutos
3. Seu site estará em `https://seu-projeto.vercel.app`

### 4.2 Opção B: Deploy via GitHub
1. Conecte seu repositório GitHub ao Vercel
2. Cada push para `main` fará deploy automático

---

## ✅ PASSO 5: VERIFICAR SE FUNCIONOU

### 5.1 Testar API
```bash
curl https://seu-projeto.vercel.app/api/trabalhadores
```

Deve retornar:
```json
{
  "success": true,
  "data": []
}
```

### 5.2 Testar Frontend
Acesse `https://seu-projeto.vercel.app/sistema.html`

Você verá a interface original do sistema.

---

## 🧪 PASSO 6: EXECUTAR MIGRATIONS (Opcional)

Se as tabelas não forem criadas automaticamente:

```bash
# Localmente
npm run migrate

# Ou via Vercel CLI
vercel env pull
npm run migrate
```

---

## 📊 VERIFICAR BANCO DE DADOS

No Vercel Dashboard:
1. Vá para **Storage** → seu banco PostgreSQL
2. Clique em **Query**
3. Execute:
```sql
SELECT table_name FROM information_schema.tables 
WHERE table_schema = 'public';
```

Deve listar todas as tabelas.

---

## 🐛 TROUBLESHOOTING

### Erro: "Table does not exist"
```bash
npm run migrate
```

### Erro: "Connection refused"
- Verificar se as 7 variáveis estão corretas
- Verificar se o banco foi criado
- Testar com `psql` localmente

### Erro: "API not found"
- Verificar se o deploy foi bem-sucedido
- Verificar logs: https://vercel.com/dashboard → seu projeto → Deployments

### Erro: "Environment variable not set"
- Verificar se as variáveis foram salvas
- Fazer Redeploy após adicionar variáveis

---

## 📝 ESTRUTURA DO PROJETO

```
├── api/                      # Vercel Functions
│   ├── trabalhadores.js      # CRUD trabalhadores
│   └── maquinas.js           # CRUD máquinas
├── client/                   # Frontend
│   ├── public/
│   │   ├── sistema.html      # Interface original
│   │   └── api-client.js     # Cliente HTTP
│   └── src/
├── database/
│   └── schema.sql            # Schema PostgreSQL
├── lib/
│   └── db.js                 # Conexão com banco
├── scripts/
│   └── migrate.mjs           # Script de migração
├── vercel.json               # Config Vercel
├── package.json              # Dependências
└── README.md                 # Documentação
```

---

## 🔒 SEGURANÇA

✅ **Implementado:**
- Prepared statements (SQL Injection prevention)
- Validação de entrada
- Sanitização de dados
- CORS configurado
- Logs de auditoria
- Variáveis de ambiente seguras

⚠️ **Importante:**
- **Nunca** commite `.env` com credenciais
- **Sempre** use variáveis de ambiente
- **Revogue** chaves comprometidas imediatamente

---

## 📞 SUPORTE

- **Vercel Docs**: https://vercel.com/docs
- **PostgreSQL Docs**: https://www.postgresql.org/docs/
- **Projeto README**: Veja `README.md`

---

## ✨ PRONTO!

Seu sistema está **100% pronto para produção**. 

Basta seguir os 6 passos acima e tudo funcionará automaticamente! 🎉

**Tempo estimado: 10 minutos**

---

**Última atualização:** 2026-07-11  
**Status:** ✅ Pronto para Deploy  
**Versão:** 1.0.0
