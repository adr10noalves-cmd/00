# Configuração do Vercel Postgres

## Variáveis de Ambiente Necessárias

O Vercel fornece automaticamente as seguintes variáveis quando você conecta um banco PostgreSQL:

```
POSTGRES_URL
POSTGRES_PRISMA_URL
POSTGRES_URL_NON_POOLING
POSTGRES_USER
POSTGRES_PASSWORD
POSTGRES_DATABASE
POSTGRES_HOST
```

## Como Configurar no Vercel

### 1. Criar Banco de Dados

1. Acesse https://vercel.com/dashboard
2. Selecione seu projeto
3. Vá para **Storage** → **Create Database** → **Postgres**
4. Siga o assistente de criação

### 2. Conectar Variáveis

As variáveis são injetadas automaticamente. Para verificar:

1. Vá para **Settings** → **Environment Variables**
2. Procure por variáveis que começam com `POSTGRES_`
3. Elas já estarão configuradas

### 3. Deploy

```bash
git push origin main
```

O Vercel fará deploy automaticamente com as variáveis configuradas.

## Desenvolvimento Local

Para testar localmente com PostgreSQL:

1. Instale PostgreSQL localmente
2. Crie um banco de dados
3. Configure `.env.local` com suas credenciais locais
4. Execute `npm run migrate`
5. Inicie o servidor com `npm run dev`

## Migrations

Após conectar o banco:

```bash
npm run migrate
```

Isso executará `database/schema.sql` e criará todas as tabelas necessárias.

## Verificar Conexão

```bash
# Testar conexão
psql $POSTGRES_URL

# Ou via Node.js
npm run migrate
```

## Troubleshooting

### "Database connection failed"

- Verificar se o banco foi criado no Vercel
- Verificar se as variáveis estão configuradas
- Executar `npm run migrate` novamente

### "Table does not exist"

- Executar `npm run migrate` para criar as tabelas
- Verificar logs: `vercel logs`

### Performance

- Vercel Postgres fornece conexão pooling automático
- Índices já estão criados no schema
- Para queries complexas, usar `EXPLAIN ANALYZE`

## Backup

Vercel fornece backups automáticos. Para exportar dados:

```bash
# Exportar dump
pg_dump $POSTGRES_URL > backup.sql

# Importar dump
psql $POSTGRES_URL < backup.sql
```

## Segurança

- ✅ Conexão SSL/TLS automática
- ✅ Credenciais gerenciadas pelo Vercel
- ✅ Backups automáticos
- ✅ Isolamento de banco por projeto
- ✅ Acesso restrito por IP (configurável)

## Documentação Oficial

- Vercel Postgres: https://vercel.com/docs/storage/postgres
- PostgreSQL: https://www.postgresql.org/docs/
