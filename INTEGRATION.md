# Guia de Integração Frontend-API

## Visão Geral

O sistema foi adaptado para usar uma API backend (Vercel Functions) enquanto preserva 100% da identidade visual original. O frontend pode funcionar em dois modos:

1. **Modo API** (Produção): Comunica com Vercel Functions
2. **Modo Fallback** (Desenvolvimento): Usa localStorage como backup

---

## Estrutura de Integração

### Frontend (HTML Original)

O arquivo `client/public/sistema.html` contém:
- ✅ Interface original preservada
- ✅ Todas as funcionalidades
- ✅ Identidade visual intacta
- ✅ Temas dark/light
- ✅ Responsividade

### API Client (`client/public/api-client.js`)

Módulo que abstrai a comunicação com o backend:

```javascript
// Uso no frontend
const workers = await API.Trabalhador.listar();
const worker = await API.Trabalhador.obter(id);
await API.Trabalhador.criar(data);
await API.Trabalhador.atualizar(id, data);
await API.Trabalhador.deletar(id);
```

### Backend (Vercel Functions)

Endpoints em `/api/`:
- `api/trabalhadores.js` - CRUD de trabalhadores
- `api/maquinas.js` - CRUD de máquinas
- `api/frequencia.js` - Gestão de frequência (futuro)
- `api/atas.js` - Geração de ATAs (futuro)

---

## Como Integrar o Frontend

### Passo 1: Incluir API Client

No HTML (`sistema.html`), adicione antes do fechamento de `</body>`:

```html
<!-- API Client -->
<script src="api-client.js"></script>
```

### Passo 2: Substituir Chamadas de LocalStorage

**Antes (LocalStorage):**
```javascript
function saveWorker() {
  // ... validação ...
  state.workers.push(workerData);
  saveState(); // Salva no localStorage
}
```

**Depois (API):**
```javascript
async function saveWorker() {
  // ... validação ...
  try {
    const result = await API.Trabalhador.criar(workerData);
    state.workers.push(result);
    showToast('Trabalhador salvo com sucesso!', 'success');
  } catch (error) {
    showToast('Erro ao salvar: ' + error.message, 'error');
  }
}
```

### Passo 3: Adaptar Funções Principais

#### Listar Trabalhadores

**Antes:**
```javascript
function renderWorkersTable() {
  const workers = state.workers;
  // ... renderizar ...
}
```

**Depois:**
```javascript
async function renderWorkersTable() {
  try {
    const filters = {
      empresa: document.getElementById('filter-empresa').value,
      status: document.getElementById('filter-status').value,
      search: document.getElementById('search-workers').value,
    };
    
    const workers = await API.Trabalhador.listar(filters);
    state.workers = workers;
    // ... renderizar ...
  } catch (error) {
    showToast('Erro ao carregar: ' + error.message, 'error');
  }
}
```

#### Criar Trabalhador

**Antes:**
```javascript
function saveWorker() {
  const workerData = { /* ... */ };
  state.workers.push(workerData);
  saveState();
  showToast('Salvo!', 'success');
}
```

**Depois:**
```javascript
async function saveWorker() {
  const workerData = { /* ... */ };
  
  try {
    if (state.editingWorkerId) {
      await API.Trabalhador.atualizar(state.editingWorkerId, workerData);
      showToast('Atualizado com sucesso!', 'success');
    } else {
      const result = await API.Trabalhador.criar(workerData);
      state.workers.push(result);
      showToast('Criado com sucesso!', 'success');
    }
    
    closeModal('modal-add-worker');
    renderWorkersTable();
  } catch (error) {
    showToast('Erro: ' + error.message, 'error');
  }
}
```

#### Deletar Trabalhador

**Antes:**
```javascript
function deleteWorker(id) {
  if (!confirm('Tem certeza?')) return;
  state.workers = state.workers.filter(w => w.id !== id);
  saveState();
  showToast('Deletado!', 'info');
}
```

**Depois:**
```javascript
async function deleteWorker(id) {
  if (!confirm('Tem certeza?')) return;
  
  try {
    await API.Trabalhador.deletar(id);
    state.workers = state.workers.filter(w => w.id !== id);
    renderWorkersTable();
    showToast('Deletado com sucesso!', 'info');
  } catch (error) {
    showToast('Erro: ' + error.message, 'error');
  }
}
```

### Passo 4: Inicialização

**Antes:**
```javascript
document.addEventListener('DOMContentLoaded', () => {
  loadState();
  initSampleData();
  // ...
});
```

**Depois:**
```javascript
document.addEventListener('DOMContentLoaded', async () => {
  try {
    // Tentar carregar do servidor
    state.workers = await API.Trabalhador.listar();
    state.machines = await API.Maquina.listar();
  } catch (error) {
    console.warn('Usando dados locais:', error);
    loadState(); // Fallback para localStorage
  }
  
  initSampleData();
  // ...
});
```

---

## Modo Fallback

Se a API não estiver disponível, o sistema continua funcionando com localStorage:

```javascript
// Verificação automática
if (API.fallback.enabled) {
  console.log('Usando localStorage como fallback');
  // Continua usando saveState() e loadState()
}
```

---

## Tratamento de Erros

### Padrão Recomendado

```javascript
async function operacaoComAPI() {
  try {
    const resultado = await API.Trabalhador.listar();
    // Sucesso
    return resultado;
  } catch (error) {
    if (error.message.includes('404')) {
      showToast('Não encontrado', 'error');
    } else if (error.message.includes('500')) {
      showToast('Erro no servidor', 'error');
    } else {
      showToast('Erro: ' + error.message, 'error');
    }
    
    // Fallback para localStorage
    return loadState();
  }
}
```

---

## Sincronização de Dados

Para migrar dados existentes do localStorage para o banco:

```javascript
// Executar uma vez para sincronizar dados
await API.sincronizar();
```

Isso:
1. Lê dados do localStorage
2. Verifica se já existem no servidor
3. Envia novos dados para o servidor
4. Registra o progresso

---

## Performance

### Otimizações Implementadas

1. **Caching Local**: Dados em `state` são cacheados
2. **Lazy Loading**: Dados carregados sob demanda
3. **Filtros no Backend**: Reduz transferência de dados
4. **Índices no BD**: Queries otimizadas

### Boas Práticas

```javascript
// ❌ Ruim: Múltiplas requisições
for (let i = 0; i < 100; i++) {
  await API.Trabalhador.obter(i);
}

// ✅ Bom: Uma requisição com filtro
const workers = await API.Trabalhador.listar();
```

---

## Testes

### Testar API Localmente

```bash
# Terminal 1: Iniciar servidor
npm run dev

# Terminal 2: Testar com curl
curl http://localhost:3000/api/trabalhadores

# Ou usar Postman/Insomnia
```

### Testar Fallback

```javascript
// Desabilitar API para testar fallback
API.fallback.enabled = true;

// Agora usa localStorage
```

---

## Checklist de Integração

- [ ] API Client incluído no HTML
- [ ] Funções principais adaptadas para async/await
- [ ] Tratamento de erros implementado
- [ ] Fallback testado
- [ ] Sincronização de dados testada
- [ ] Performance verificada
- [ ] Testes em produção
- [ ] Documentação atualizada

---

## Próximos Passos

1. **Implementar endpoints restantes**:
   - `api/frequencia.js`
   - `api/atas.js`
   - `api/config.js`

2. **Adicionar autenticação**:
   - Login com JWT
   - Controle de sessão
   - Permissões por perfil

3. **Melhorar performance**:
   - Paginação
   - Lazy loading
   - Cache inteligente

4. **Adicionar features**:
   - Exportação em tempo real
   - Notificações
   - Webhooks

---

## Suporte

Para dúvidas sobre integração:

1. Consultar `api-client.js` para exemplos
2. Verificar logs do navegador (F12)
3. Testar com curl antes de integrar
4. Usar modo fallback para debug

---

**Última atualização:** 2026-07-10  
**Status:** ✅ Pronto para Integração
