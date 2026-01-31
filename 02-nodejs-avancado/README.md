# 🧱 Node.js de Verdade

## Como o Node Funciona Internamente

### Arquitetura
```
┌─────────────────┐
│   JavaScript    │
│   (V8 Engine)   │
└────────┬────────┘
         │
┌────────▼────────┐
│   Node.js API   │
│  (fs, http, etc)│
└────────┬────────┘
         │
┌────────▼────────┐
│  libuv (C++)    │
│  - Event Loop   │
│  - Thread Pool  │
└─────────────────┘
```

## Event Loop

### Fases do Event Loop
```javascript
// 1. Timers (setTimeout, setInterval)
setTimeout(() => console.log('Timer'), 0);

// 2. Pending callbacks (I/O callbacks adiados)

// 3. Idle, prepare (interno)

// 4. Poll (busca novos eventos I/O)

// 5. Check (setImmediate callbacks)
setImmediate(() => console.log('Immediate'));

// 6. Close callbacks (socket.on('close'))
```

### Ordem de Execução
```javascript
console.log('1');

setTimeout(() => console.log('2'), 0);
setImmediate(() => console.log('3'));

process.nextTick(() => console.log('4'));

Promise.resolve().then(() => console.log('5'));

console.log('6');

// Saída: 1, 6, 4, 5, 2, 3
// nextTick > Promises > Timers > setImmediate
```

## Thread Pool (libuv)

```javascript
const fs = require('fs');
const crypto = require('crypto');

// Operações que usam Thread Pool (por padrão, 4 threads):
// - fs.* (exceto fs.FSWatcher)
// - crypto.* (alguns métodos)
// - dns.lookup()

// Exemplo: múltiplas operações de I/O
for (let i = 0; i < 10; i++) {
  fs.readFile(`arquivo${i}.txt`, (err, data) => {
    console.log(`Arquivo ${i} lido`);
  });
}
// Executa em paralelo (limitado pelo thread pool)
```

### Ajustar Thread Pool
```javascript
// Aumentar tamanho do thread pool
process.env.UV_THREADPOOL_SIZE = 8;
```

## Streams

### Quando Usar Streams
```javascript
const fs = require('fs');

// ❌ Carregar arquivo inteiro na memória
const dados = fs.readFileSync('arquivo-grande.txt');
processar(dados);

// ✅ Usar stream (processa em chunks)
const stream = fs.createReadStream('arquivo-grande.txt');

stream.on('data', (chunk) => {
  processarChunk(chunk); // Processa aos poucos
});

stream.on('end', () => {
  console.log('Arquivo processado');
});
```

### Tipos de Streams
```javascript
// Readable (leitura)
const readable = fs.createReadStream('input.txt');

// Writable (escrita)
const writable = fs.createWriteStream('output.txt');

// Transform (transforma dados)
const { Transform } = require('stream');
const upperCase = new Transform({
  transform(chunk, encoding, callback) {
    callback(null, chunk.toString().toUpperCase());
  }
});

// Pipe (encadeia streams)
readable.pipe(upperCase).pipe(writable);
```

## Tratamento Global de Erros

```javascript
// Erros não capturados em Promises
process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Rejection:', reason);
  // Fazer log, fechar conexões, etc.
});

// Erros não capturados em código síncrono
process.on('uncaughtException', (error) => {
  console.error('Uncaught Exception:', error);
  // Fechar servidor graciosamente
  server.close(() => {
    process.exit(1);
  });
});

// Exemplo de uso
Promise.reject(new Error('Erro não tratado'));
// Dispara 'unhandledRejection'
```

## Processos e Sinais

### Sinais do Sistema
```javascript
// SIGTERM - pedido de encerramento (graceful)
process.on('SIGTERM', () => {
  console.log('Recebido SIGTERM, fechando servidor...');
  server.close(() => {
    console.log('Servidor fechado');
    process.exit(0);
  });
});

// SIGINT - Ctrl+C
process.on('SIGINT', () => {
  console.log('Recebido SIGINT');
  // Mesma lógica de encerramento
});

// Exemplo de graceful shutdown
const server = require('http').createServer();

server.listen(3000);

process.on('SIGTERM', () => {
  server.close(() => {
    console.log('Processo finalizado');
    process.exit(0);
  });
});
```

## Variáveis de Ambiente

### dotenv
```javascript
// .env
PORT=3000
DB_HOST=localhost
DB_PASSWORD=secret123
NODE_ENV=production

// app.js
require('dotenv').config();

const port = process.env.PORT || 3000;
const dbHost = process.env.DB_HOST;
const dbPassword = process.env.DB_PASSWORD;

// Nunca commitar .env no git!
// Usar .env.example como template
```

### process.env
```javascript
// Acessar variáveis
const nodeEnv = process.env.NODE_ENV;

// Definir variáveis
process.env.MINHA_VAR = 'valor';

// Verificar se existe
if (process.env.DEBUG) {
  console.log('Modo debug ativado');
}
```

## Diferenças: nextTick, setImmediate, setTimeout

```javascript
console.log('Início');

// process.nextTick - executa ANTES de tudo (microtask)
process.nextTick(() => {
  console.log('nextTick');
});

// setImmediate - executa na fase "check" do Event Loop
setImmediate(() => {
  console.log('setImmediate');
});

// setTimeout - executa na fase "timers" do Event Loop
setTimeout(() => {
  console.log('setTimeout');
}, 0);

console.log('Fim');

// Saída: Início, Fim, nextTick, setTimeout, setImmediate
```

### Quando Usar Cada Um
```javascript
// nextTick - quando precisa executar algo ANTES do próximo tick
function processarDados(dados, callback) {
  dados.processado = true;
  process.nextTick(callback); // Garante que callback roda depois
}

// setImmediate - para I/O pesado, não bloquear
setImmediate(() => {
  processarArquivoGrande();
});

// setTimeout - quando precisa de delay específico
setTimeout(() => {
  fazerAlgo();
}, 1000);
```

## 💡 Sinal de Pleno

Você consegue pensar em **impacto de performance** antes de escrever o código.

### Exemplo: Performance
```javascript
// ❌ Carrega tudo na memória
const arquivos = fs.readdirSync('./dados');
arquivos.forEach(arquivo => {
  const dados = fs.readFileSync(arquivo);
  processar(dados);
});

// ✅ Usa streams e processa em paralelo
const arquivos = await fs.promises.readdir('./dados');
await Promise.all(
  arquivos.map(arquivo => {
    return new Promise((resolve) => {
      const stream = fs.createReadStream(arquivo);
      stream.on('data', processarChunk);
      stream.on('end', resolve);
    });
  })
);
```
