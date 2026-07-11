# Sistema de Verificação Documental de Obras

**Versão:** 1.0.0  
**Plataforma:** Vercel + PostgreSQL  
**Linguagem:** JavaScript/Node.js  
**Status:** Pronto para Produção

---

## 📋 Visão Geral

Sistema completo de verificação documental para obras, com suporte a:

- ✅ Gestão de trabalhadores e documentação
- ✅ Gestão de máquinas e equipamentos
- ✅ Controle de frequência
- ✅ Geração de ATAs
- ✅ Relatórios e exportação
- ✅ Auditoria e logs
- ✅ Múltiplos perfis de usuário (Admin, Gestor, Operador)

---

## 🚀 Início Rápido

### Pré-requisitos

- Node.js 18+
- npm ou pnpm
- Conta Vercel com PostgreSQL configurado
- Git

### Instalação Local

```bash
# Clonar repositório
git clone <seu-repositorio> sistema-verificacao-documental
cd sistema-verificacao-documental

# Instalar dependências
npm install

# Configurar variáveis de ambiente
cp .env.example .env.local

# Executar migrations
npm run migrate

# Iniciar servidor de desenvolvimento
npm run dev
```

O sistema estará disponível em `http://localhost:3000`

---

## 🔧 Configuração

### Variáveis de Ambiente

O Vercel fornece automaticamente as seguintes variáveis:

```env
POSTGRES_URL=postgresql://user:password@host:5432/database
POSTGRES_PRISMA_URL=postgresql://user:password@host:5432/database?schema=public
POSTGRES_URL_NON_POOLING=postgresql://user:password@host:5432/database
POSTGRES_USER=user
POSTGRES_PASSWORD=password
POSTGRES_DATABASE=database
POSTGRES_HOST=host
```

**Não é necessário configurar credenciais manualmente** - o Vercel injeta automaticamente.

### Configuração do PostgreSQL no Vercel

1. Acesse o dashboard do Vercel
2. Vá para **Settings** → **Environment Variables**
3. As variáveis do Postgres já estarão disponíveis após criar um banco
4. Clique em **Deploy** para aplicar as mudanças

---

## 📁 Estrutura do Projeto

```
sistema-verificacao-documental/
├── api/                          # Vercel Functions (API endpoints)
│   ├── trabalhadores.js         # CRUD de trabalhadores
│   ├── maquinas.js              # CRUD de máquinas
│   ├── frequencia.js            # Gestão de frequência
│   └── atas.js                  # Geração de ATAs
├── client/                       # Frontend (React)
│   ├── public/
│   │   ├── sistema.html         # HTML original (identidade visual preservada)
│   │   └── index.html           # Entry point
│   └── src/
│       ├── pages/
│       ├── components/
│       └── App.tsx
├── database/
│   └── schema.sql               # Schema PostgreSQL
├── lib/
│   └── db.js                    # Conexão e utilitários de banco
├── scripts/
│   └── migrate.mjs              # Script de migração
├── vercel.json                  # Configuração Vercel
├── package.json                 # Dependências
└── README.md                    # Este arquivo
```

---

## 🗄️ Banco de Dados

### Schema

O sistema utiliza as seguintes tabelas principais:

#### `usuarios`
- Autenticação e controle de acesso
- Perfis: admin, gestor, operador

#### `trabalhadores`
- Dados dos trabalhadores
- Documentação associada
- Status de conformidade

#### `maquinas`
- Equipamentos e máquinas
- Documentação técnica
- Status de conformidade

#### `frequencia`
- Registro de presença/ausência
- Histórico de alterações
- Observações

#### `atas`
- ATAs geradas
- Hash de integridade
- Rastreabilidade

#### `logs`
- Auditoria completa
- Rastreamento de todas as operações
- Usuário, ação, timestamp

### Migrations

Executar migrations:

```bash
npm run migrate
```

O script executará automaticamente o `database/schema.sql`.

---

## 🔌 API Endpoints

### Trabalhadores

```
GET    /api/trabalhadores              # Listar todos
GET    /api/trabalhadores?id=123       # Obter por ID
POST   /api/trabalhadores              # Criar novo
PUT    /api/trabalhadores?id=123       # Atualizar
DELETE /api/trabalhadores?id=123       # Deletar
```

**Query Parameters (GET):**
- `empresa`: Filtrar por empresa
- `status`: Filtrar por status (Regular, Pendente, Irregular)
- `search`: Buscar por nome ou empresa

**Body (POST/PUT):**
```json
{
  "nome": "João Silva",
  "empresa": "Empresa XYZ",
  "funcao": "Pedreiro",
  "data_analise": "2026-07-10",
  "obs": "Observações",
  "status": "Regular",
  "docs": {
    "aso": "OK",
    "os": "P",
    "nr18": "OK"
  }
}
```

### Máquinas

```
GET    /api/maquinas                   # Listar todas
GET    /api/maquinas?id=123            # Obter por ID
POST   /api/maquinas                   # Criar nova
PUT    /api/maquinas?id=123            # Atualizar
DELETE /api/maquinas?id=123            # Deletar
```

**Query Parameters (GET):**
- `empresa`: Filtrar por empresa
- `status`: Filtrar por status
- `search`: Buscar por equipamento ou empresa

**Body (POST/PUT):**
```json
{
  "equipamento": "Escavadeira",
  "empresa": "Empresa XYZ",
  "serie": "ABC123",
  "placa": "XYZ-1234",
  "fornecedor": "Fornecedor",
  "data_analise": "2026-07-10",
  "obs": "Observações",
  "status": "Regular",
  "docs": {
    "checklist_inicial": "OK",
    "laudo_tecnico": "P"
  }
}
```

---

## 🔐 Segurança

### Implementado

- ✅ **Prepared Statements**: Proteção contra SQL Injection
- ✅ **Validação de Entrada**: Todos os campos validados
- ✅ **Sanitização**: Limpeza de inputs
- ✅ **CORS**: Configurado para Vercel
- ✅ **Tratamento de Erros**: Logs detalhados
- ✅ **Autenticação**: Sessão com timeout
- ✅ **Autorização**: Controle por perfil

### Boas Práticas

1. **Nunca** commitar `.env` com credenciais
2. **Sempre** usar variáveis de ambiente
3. **Validar** todos os inputs no backend
4. **Logar** todas as operações críticas
5. **Usar** HTTPS em produção (Vercel fornece)

---

## 📊 Relatórios e Exportação

### Relatórios Disponíveis

- Relatório Geral de Trabalhadores
- Trabalhadores Regulares
- Trabalhadores Pendentes
- Trabalhadores Irregulares
- Relatório de Máquinas e Equipamentos

### Exportação

- **CSV**: Todos os relatórios
- **PDF**: ATAs e documentação
- **Backup**: Exportar/importar dados completos

---

## 🚀 Deploy no Vercel

### Pré-requisitos

1. Repositório GitHub
2. Conta Vercel conectada ao GitHub
3. PostgreSQL configurado no Vercel

### Passos

1. **Push para GitHub:**
```bash
git add .
git commit -m "Preparar para deploy"
git push origin main
```

2. **Conectar ao Vercel:**
   - Acesse https://vercel.com
   - Clique em "New Project"
   - Selecione seu repositório
   - Vercel detectará automaticamente a configuração

3. **Configurar Variáveis de Ambiente:**
   - Vá para **Settings** → **Environment Variables**
   - As variáveis do Postgres já estarão disponíveis
   - Adicione outras conforme necessário

4. **Deploy:**
   - Clique em "Deploy"
   - Aguarde a conclusão
   - Seu site estará em `https://<seu-projeto>.vercel.app`

### Deploy Automático

Após configurar, cada push para `main` fará deploy automático.

---

## 📝 Logs e Monitoramento

### Logs Disponíveis

- **Server Logs**: Vercel Dashboard → Deployments → Logs
- **Database Logs**: Vercel Postgres Dashboard
- **Application Logs**: Console do navegador (F12)

### Auditoria

Todas as operações são registradas na tabela `logs`:

```sql
SELECT * FROM logs 
WHERE usuario = 'admin' 
AND data_hora > NOW() - INTERVAL '1 day'
ORDER BY data_hora DESC;
```

---

## 🔄 Atualização Futura

### Adicionar Nova Funcionalidade

1. **Criar API endpoint:**
```bash
# api/nova-funcionalidade.js
```

2. **Atualizar schema (se necessário):**
```bash
# database/schema.sql
```

3. **Executar migrations:**
```bash
npm run migrate
```

4. **Deploy:**
```bash
git push origin main
```

---

## 🐛 Troubleshooting

### Erro: "Database connection failed"

```bash
# Verificar variáveis de ambiente
echo $POSTGRES_URL

# Testar conexão
npm run migrate
```

### Erro: "Table does not exist"

```bash
# Executar migrations novamente
npm run migrate
```

### Erro: "CORS error"

- Verificar `vercel.json` - CORS headers configurados
- Testar com `curl` antes de usar frontend

### Performance Lenta

- Verificar índices do banco: `\d+ tabela_name`
- Usar `EXPLAIN ANALYZE` para queries lentas
- Aumentar `maxDuration` em `vercel.json` se necessário

---

## 📞 Suporte

Para problemas:

1. Verificar logs: `vercel logs`
2. Consultar documentação: https://vercel.com/docs
3. PostgreSQL: https://www.postgresql.org/docs/

---

## 📄 Licença

MIT

---

## ✅ Checklist de Deploy

- [ ] Variáveis de ambiente configuradas
- [ ] Migrations executadas com sucesso
- [ ] Testes locais passando
- [ ] `.env` não commitado
- [ ] `vercel.json` configurado
- [ ] GitHub conectado ao Vercel
- [ ] Deploy realizado
- [ ] Testar em produção
- [ ] Configurar domínio customizado (opcional)

---

**Última atualização:** 2026-07-10  
**Versão:** 1.0.0  
**Status:** ✅ Pronto para Produção
