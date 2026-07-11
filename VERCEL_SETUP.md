# Guia: Configurar PostgreSQL no Vercel

## 🚀 Passo 1: Criar Banco de Dados

1. Acesse https://vercel.com/dashboard
2. Selecione seu projeto (ou crie um novo)
3. Vá para aba **Storage**
4. Clique em **Create Database** → **Postgres**
5. Escolha a região mais próxima
6. Clique em **Create**

## 📋 Passo 2: Obter Credenciais

Após criar o banco, o Vercel fornecerá automaticamente:

```
Host: seu-host.postgres.vercel-storage.com
Database: verceldb
User: default
Password: [sua-senha]
```

Você também receberá uma **Connection String** completa:

```
postgresql://default:[sua-senha]@seu-host.postgres.vercel-storage.com:5432/verceldb
```

## ⚙️ Passo 3: Configurar Variáveis de Ambiente

1. No dashboard do Vercel, vá para **Settings** → **Environment Variables**
2. Clique em **Add New**
3. Adicione as seguintes variáveis:

### Variável 1: POSTGRES_URL
- **Name**: `POSTGRES_URL`
- **Value**: `postgresql://default:[sua-senha]@seu-host.postgres.vercel-storage.com:5432/verceldb`

### Variável 2: POSTGRES_PRISMA_URL
- **Name**: `POSTGRES_PRISMA_URL`
- **Value**: `postgresql://default:[sua-senha]@seu-host.postgres.vercel-storage.com:5432/verceldb?schema=public`

### Variável 3: POSTGRES_URL_NON_POOLING
- **Name**: `POSTGRES_URL_NON_POOLING`
- **Value**: `postgresql://default:[sua-senha]@seu-host.postgres.vercel-storage.com:5432/verceldb`

### Variável 4: POSTGRES_USER
- **Name**: `POSTGRES_USER`
- **Value**: `default`

### Variável 5: POSTGRES_PASSWORD
- **Name**: `POSTGRES_PASSWORD`
- **Value**: `[sua-senha]`

### Variável 6: POSTGRES_DATABASE
- **Name**: `POSTGRES_DATABASE`
- **Value**: `verceldb`

### Variável 7: POSTGRES_HOST
- **Name**: `POSTGRES_HOST`
- **Value**: `seu-host.postgres.vercel-storage.com`

## 🔐 Passo 4: Aplicar Variáveis

1. Após adicionar todas as 7 variáveis, clique em **Save**
2. Você verá uma mensagem: "Environment variables updated"
3. Clique em **Redeploy** para aplicar as mudanças

## 🧪 Passo 5: Testar Conexão

Após o deploy, você pode testar a conexão:

```bash
# Via curl
curl https://seu-projeto.vercel.app/api/trabalhadores

# Deve retornar JSON com lista de trabalhadores (vazia se primeira vez)
```

## 📊 Passo 6: Executar Migrations

Após confirmar que a conexão funciona:

```bash
# Localmente
npm run migrate

# Ou via Vercel CLI
vercel env pull
npm run migrate
```

Isso criará todas as tabelas necessárias no banco.

## ✅ Verificar Status

No dashboard do Vercel:

1. Vá para **Storage** → seu banco PostgreSQL
2. Clique em **Query**
3. Execute:
   ```sql
   SELECT table_name FROM information_schema.tables 
   WHERE table_schema = 'public';
   ```

Deve listar todas as tabelas criadas.

## 🐛 Troubleshooting

### Erro: "Connection refused"
- Verificar se as variáveis estão corretas
- Verificar se o host é acessível
- Testar com `psql` localmente

### Erro: "Table does not exist"
- Executar migrations: `npm run migrate`
- Verificar se as migrations rodaram sem erro

### Erro: "Authentication failed"
- Verificar senha em `POSTGRES_PASSWORD`
- Verificar usuário em `POSTGRES_USER`
- Gerar nova senha no Vercel se necessário

## 📝 Notas Importantes

- ✅ Vercel fornece **SSL/TLS automático**
- ✅ **Backups automáticos** diários
- ✅ **Connection pooling** automático
- ✅ Dados isolados por projeto
- ⚠️ **Nunca** commite credenciais no Git
- ⚠️ Use variáveis de ambiente sempre

## 🔗 Links Úteis

- [Vercel Postgres Docs](https://vercel.com/docs/storage/postgres)
- [PostgreSQL Docs](https://www.postgresql.org/docs/)
- [Connection Strings](https://www.postgresql.org/docs/current/libpq-connect.html)

---

**Após completar estes passos, seu sistema estará pronto para produção! 🚀**
