# 🗄️ Banco de Dados

## Modelagem de Dados

### Normalização
```sql
-- ❌ Tabela desnormalizada
CREATE TABLE pedidos (
  id INT PRIMARY KEY,
  cliente_nome VARCHAR(100),
  cliente_email VARCHAR(100),
  produto_nome VARCHAR(100),
  produto_preco DECIMAL(10,2),
  quantidade INT
);

-- ✅ Normalizada (3NF)
CREATE TABLE clientes (
  id INT PRIMARY KEY,
  nome VARCHAR(100),
  email VARCHAR(100)
);

CREATE TABLE produtos (
  id INT PRIMARY KEY,
  nome VARCHAR(100),
  preco DECIMAL(10,2)
);

CREATE TABLE pedidos (
  id INT PRIMARY KEY,
  cliente_id INT,
  produto_id INT,
  quantidade INT,
  FOREIGN KEY (cliente_id) REFERENCES clientes(id),
  FOREIGN KEY (produto_id) REFERENCES produtos(id)
);
```

## Índices

### Quando Criar Índices
```sql
-- ✅ Criar em colunas usadas em WHERE, JOIN, ORDER BY
CREATE INDEX idx_email ON usuarios(email);
CREATE INDEX idx_cliente_id ON pedidos(cliente_id);

-- ✅ Índices compostos para queries específicas
CREATE INDEX idx_status_data ON pedidos(status, data_criacao);

-- ❌ NÃO criar em:
-- - Tabelas pequenas (< 1000 registros)
-- - Colunas com pouca seletividade (ex: boolean)
-- - Colunas raramente usadas em queries
```

### Verificar Uso de Índices
```sql
-- MySQL
EXPLAIN SELECT * FROM usuarios WHERE email = 'teste@email.com';

-- PostgreSQL
EXPLAIN ANALYZE SELECT * FROM usuarios WHERE email = 'teste@email.com';
```

## Joins e Performance

### Tipos de Join
```sql
-- INNER JOIN (apenas registros que existem em ambas)
SELECT u.nome, p.total
FROM usuarios u
INNER JOIN pedidos p ON u.id = p.usuario_id;

-- LEFT JOIN (todos da esquerda, mesmo sem match)
SELECT u.nome, p.total
FROM usuarios u
LEFT JOIN pedidos p ON u.id = p.usuario_id;

-- RIGHT JOIN (todos da direita)
SELECT u.nome, p.total
FROM usuarios u
RIGHT JOIN pedidos p ON u.id = p.usuario_id;
```

### Impacto de Performance
```sql
-- ❌ Join sem índice (lento)
SELECT * FROM usuarios u
JOIN pedidos p ON u.id = p.usuario_id; -- Sem índice em p.usuario_id

-- ✅ Join com índice (rápido)
CREATE INDEX idx_usuario_id ON pedidos(usuario_id);
SELECT * FROM usuarios u
JOIN pedidos p ON u.id = p.usuario_id;
```

## Transações

```javascript
// MySQL com mysql2
const connection = await mysql.createConnection(config);

try {
  await connection.beginTransaction();

  await connection.query('INSERT INTO usuarios (nome) VALUES (?)', ['João']);
  await connection.query('INSERT INTO pedidos (usuario_id) VALUES (?)', [userId]);

  await connection.commit();
  console.log('Transação concluída');
} catch (error) {
  await connection.rollback();
  console.error('Erro, rollback executado:', error);
} finally {
  await connection.end();
}
```

### ACID
- **Atomicity**: Tudo ou nada
- **Consistency**: Dados sempre válidos
- **Isolation**: Transações não interferem
- **Durability**: Mudanças persistem

## Locks e Concorrência

### Tipos de Lock
```sql
-- Lock de leitura (compartilhado)
SELECT * FROM usuarios WHERE id = 1 LOCK IN SHARE MODE;

-- Lock de escrita (exclusivo)
SELECT * FROM usuarios WHERE id = 1 FOR UPDATE;

-- Lock de tabela
LOCK TABLES usuarios WRITE;
-- ... operações ...
UNLOCK TABLES;
```

### Deadlocks
```javascript
// Evitar deadlocks: sempre adquirir locks na mesma ordem
async function transferir(conta1, conta2, valor) {
  // Sempre lock na conta com menor ID primeiro
  const [menor, maior] = [conta1, conta2].sort((a, b) => a.id - b.id);

  await connection.query('SELECT * FROM contas WHERE id = ? FOR UPDATE', [menor.id]);
  await connection.query('SELECT * FROM contas WHERE id = ? FOR UPDATE', [maior.id]);

  // ... transferência ...
}
```

## Paginação Correta

### ❌ Offset Pagination (lento em grandes volumes)
```sql
-- Não escala bem
SELECT * FROM produtos
ORDER BY id
LIMIT 10 OFFSET 1000; -- Lento, precisa pular 1000 registros
```

### ✅ Cursor Pagination (melhor performance)
```sql
-- Usa índice, muito mais rápido
SELECT * FROM produtos
WHERE id > 1000
ORDER BY id
LIMIT 10;
```

### Implementação em Node.js
```javascript
// Cursor pagination
async function listarProdutos(cursor, limit = 10) {
  const query = cursor
    ? 'SELECT * FROM produtos WHERE id > ? ORDER BY id LIMIT ?'
    : 'SELECT * FROM produtos ORDER BY id LIMIT ?';

  const params = cursor ? [cursor, limit] : [limit];
  const produtos = await db.query(query, params);

  return {
    produtos,
    nextCursor: produtos.length === limit ? produtos[produtos.length - 1].id : null
  };
}
```

## Query Lenta: Identificar e Resolver

### Identificar
```sql
-- MySQL: Slow Query Log
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1; -- Log queries > 1 segundo

-- PostgreSQL
SELECT * FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

### Resolver
```javascript
// 1. Verificar EXPLAIN
// 2. Adicionar índices
// 3. Otimizar query
// 4. Usar cache (Redis)

// Exemplo: Query otimizada
async function buscarPedidosUsuario(userId) {
  // ❌ N+1 queries
  const pedidos = await db.query('SELECT * FROM pedidos WHERE usuario_id = ?', [userId]);
  for (const pedido of pedidos) {
    pedido.itens = await db.query('SELECT * FROM itens WHERE pedido_id = ?', [pedido.id]);
  }

  // ✅ 1 query com JOIN
  const pedidos = await db.query(`
    SELECT p.*, i.*
    FROM pedidos p
    LEFT JOIN itens i ON p.id = i.pedido_id
    WHERE p.usuario_id = ?
  `, [userId]);

  return agruparItens(pedidos);
}
```

## Escolhendo o Banco

### MySQL
- ✅ Relacionamentos complexos
- ✅ Transações ACID
- ✅ Dados estruturados
- ❌ Escalabilidade horizontal limitada

### PostgreSQL
- ✅ Mais recursos (JSON, arrays, etc)
- ✅ Melhor para dados complexos
- ✅ Open source robusto

### Redis
- ✅ Cache
- ✅ Sessões
- ✅ Filas
- ✅ Dados temporários

### MongoDB
- ✅ Dados não estruturados
- ✅ Escalabilidade horizontal
- ✅ Desenvolvimento rápido
- ❌ Menos consistência

## 💡 Sinal de Pleno

Você escolhe o banco pela **natureza do problema**, não por costume.

### Exemplo de Decisão
```javascript
// Sistema de e-commerce
// MySQL/PostgreSQL: produtos, pedidos, clientes (relacionamentos)

// Redis: cache de produtos mais vendidos
await redis.setex(`produto:${id}`, 3600, JSON.stringify(produto));

// MongoDB: logs de navegação do usuário (dados não estruturados)
await mongo.collection('logs').insertOne({
  usuario_id: userId,
  eventos: [...], // Array dinâmico
  timestamp: new Date()
});
```
