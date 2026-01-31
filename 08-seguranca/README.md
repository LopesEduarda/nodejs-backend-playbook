# 🔐 Segurança

## Hash de Senha (bcrypt)

### ❌ Nunca Salvar Senha em Texto
```javascript
// ❌ ERRADO - senha em texto
await db.query(
  'INSERT INTO usuarios (email, senha) VALUES (?, ?)',
  [email, senha] // Senha em texto!
);
```

### ✅ Usar bcrypt
```javascript
const bcrypt = require('bcrypt');

// Ao criar usuário
async function criarUsuario(dados) {
  const saltRounds = 10;
  const senhaHash = await bcrypt.hash(dados.senha, saltRounds);

  await db.query(
    'INSERT INTO usuarios (email, senha) VALUES (?, ?)',
    [dados.email, senhaHash]
  );
}

// Ao verificar login
async function verificarSenha(email, senha) {
  const [usuarios] = await db.query(
    'SELECT * FROM usuarios WHERE email = ?',
    [email]
  );

  if (usuarios.length === 0) {
    return false;
  }

  const usuario = usuarios[0];
  const senhaValida = await bcrypt.compare(senha, usuario.senha);

  return senhaValida ? usuario : null;
}
```

## SQL Injection

### ❌ Vulnerável
```javascript
// ❌ ERRADO - concatenação de strings
const query = `SELECT * FROM usuarios WHERE email = '${email}'`;
db.query(query);
// Se email = "admin' OR '1'='1", quebra a query!
```

### ✅ Usar Prepared Statements
```javascript
// ✅ CORRETO - prepared statements
const [rows] = await db.query(
  'SELECT * FROM usuarios WHERE email = ?',
  [email] // Parâmetro seguro
);

// Múltiplos parâmetros
await db.query(
  'INSERT INTO usuarios (nome, email, senha) VALUES (?, ?, ?)',
  [nome, email, senhaHash]
);
```

## Rate Limiting

### express-rate-limit
```javascript
const rateLimit = require('express-rate-limit');

// Rate limit geral
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutos
  max: 100 // máximo 100 requests por IP
});

app.use('/api/', limiter);

// Rate limit específico (login)
const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5, // 5 tentativas de login
  message: 'Muitas tentativas de login, tente novamente em 15 minutos'
});

app.post('/login', loginLimiter, async (req, res) => {
  // ...
});
```

### Rate Limit com Redis
```javascript
const RedisStore = require('rate-limit-redis');
const redis = require('redis');

const client = redis.createClient();

const limiter = rateLimit({
  store: new RedisStore({
    client: client
  }),
  windowMs: 15 * 60 * 1000,
  max: 100
});
```

## XSS (Cross-Site Scripting)

### Sanitização de Input
```javascript
const validator = require('validator');
const xss = require('xss');

// Sanitizar input
function sanitizarInput(input) {
  // Remover HTML
  let sanitizado = validator.escape(input);

  // Ou usar biblioteca xss
  sanitizado = xss(sanitizado);

  return sanitizado;
}

// Usar
app.post('/comentarios', (req, res) => {
  const comentario = sanitizarInput(req.body.comentario);
  // Agora seguro para salvar
});
```

### Headers de Segurança
```javascript
const helmet = require('helmet');

app.use(helmet()); // Adiciona vários headers de segurança

// Headers adicionados:
// - X-Content-Type-Options: nosniff
// - X-Frame-Options: DENY
// - X-XSS-Protection: 1; mode=block
// - Strict-Transport-Security
```

## CORS

### Configuração Correta
```javascript
const cors = require('cors');

// ❌ ERRADO - permitir tudo
app.use(cors()); // Permite qualquer origem!

// ✅ CORRETO - configurar origens permitidas
app.use(cors({
  origin: process.env.ALLOWED_ORIGINS?.split(',') || ['http://localhost:3000'],
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization']
}));

// Ou por rota
app.use('/api/public', cors({
  origin: '*'
}));

app.use('/api/private', cors({
  origin: 'https://meusite.com'
}));
```

## Secrets

### ❌ Nunca Commitar Secrets
```javascript
// ❌ ERRADO - hardcoded
const JWT_SECRET = 'minha-senha-super-secreta';
const DB_PASSWORD = 'senha123';

// ❌ ERRADO - no código
const config = {
  secret: process.env.JWT_SECRET || 'fallback-secret' // Nunca fallback!
};
```

### ✅ Usar Variáveis de Ambiente
```javascript
// ✅ CORRETO
const config = {
  jwtSecret: process.env.JWT_SECRET, // Sem fallback
  dbPassword: process.env.DB_PASSWORD
};

// Validar que existem
function validarConfig() {
  const required = ['JWT_SECRET', 'DB_PASSWORD'];
  const missing = required.filter(key => !process.env[key]);

  if (missing.length > 0) {
    throw new Error(`Variáveis faltando: ${missing.join(', ')}`);
  }
}

validarConfig();
```

### .gitignore
```
.env
.env.local
.env.production
*.pem
*.key
secrets/
```

## Autenticação Segura

### JWT Seguro
```javascript
const jwt = require('jsonwebtoken');

// Gerar token com expiração curta
function gerarToken(usuario) {
  return jwt.sign(
    { id: usuario.id },
    process.env.JWT_SECRET,
    {
      expiresIn: '15m', // Curto
      issuer: 'minha-api',
      audience: 'meu-frontend'
    }
  );
}

// Verificar token
function verificarToken(token) {
  try {
    return jwt.verify(token, process.env.JWT_SECRET, {
      issuer: 'minha-api',
      audience: 'meu-frontend'
    });
  } catch (error) {
    throw new Error('Token inválido');
  }
}
```

### Refresh Token Seguro
```javascript
// Salvar refresh token no banco (não em cookie não-httpOnly)
async function salvarRefreshToken(usuarioId, token) {
  const hash = await bcrypt.hash(token, 10);
  await db.query(
    'INSERT INTO refresh_tokens (usuario_id, token_hash, expira_em) VALUES (?, ?, ?)',
    [usuarioId, hash, new Date(Date.now() + 7 * 24 * 60 * 60 * 1000)]
  );
}

// Verificar e invalidar após uso
async function usarRefreshToken(token) {
  const tokens = await db.query(
    'SELECT * FROM refresh_tokens WHERE expira_em > NOW()'
  );

  for (const tokenDb of tokens) {
    if (await bcrypt.compare(token, tokenDb.token_hash)) {
      // Invalidar token usado (one-time use)
      await db.query('DELETE FROM refresh_tokens WHERE id = ?', [tokenDb.id]);
      return tokenDb.usuario_id;
    }
  }

  throw new Error('Refresh token inválido');
}
```

## Validação de Input

```javascript
const { body, validationResult } = require('express-validator');

// Validação rigorosa
const validarRegistro = [
  body('email')
    .isEmail()
    .normalizeEmail()
    .withMessage('Email inválido'),

  body('senha')
    .isLength({ min: 8 })
    .matches(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/)
    .withMessage('Senha deve ter min 8 chars, 1 maiúscula, 1 número'),

  body('nome')
    .trim()
    .isLength({ min: 2, max: 50 })
    .escape()
    .withMessage('Nome inválido'),

  (req, res, next) => {
    const erros = validationResult(req);
    if (!erros.isEmpty()) {
      return res.status(400).json({ erros: erros.array() });
    }
    next();
  }
];
```

## HTTPS

```javascript
const https = require('https');
const fs = require('fs');

// Em produção, sempre usar HTTPS
if (process.env.NODE_ENV === 'production') {
  const options = {
    key: fs.readFileSync('path/to/private-key.pem'),
    cert: fs.readFileSync('path/to/certificate.pem')
  };

  https.createServer(options, app).listen(443);
} else {
  app.listen(3000);
}
```

## Checklist de Segurança

- [ ] Senhas sempre hasheadas (bcrypt)
- [ ] Prepared statements (sem SQL injection)
- [ ] Rate limiting configurado
- [ ] Input sanitizado (XSS)
- [ ] CORS configurado corretamente
- [ ] Secrets em variáveis de ambiente
- [ ] JWT com expiração curta
- [ ] Refresh tokens seguros
- [ ] HTTPS em produção
- [ ] Headers de segurança (helmet)
- [ ] Validação rigorosa de input
- [ ] Logs não expõem dados sensíveis

## 💡 Sinal de Pleno

Você pensa **"isso pode ser explorado?"** antes de subir.

### Exemplo: Pensamento de Segurança
```javascript
// ❌ Vulnerável
app.get('/usuarios/:id', async (req, res) => {
  const usuario = await db.query(
    `SELECT * FROM usuarios WHERE id = ${req.params.id}`
  );
  res.json(usuario); // Expõe senha hash!
});

// ✅ Seguro
app.get('/usuarios/:id', autenticar, async (req, res) => {
  // Validar que usuário só vê seus próprios dados
  if (req.usuario.id !== parseInt(req.params.id)) && req.usuario.role !== 'admin') {
    return res.status(403).json({ erro: 'Sem permissão' });
  }

  const [rows] = await db.query(
    'SELECT id, nome, email FROM usuarios WHERE id = ?',
    [req.params.id]
  );

  if (!rows[0]) {
    return res.status(404).json({ erro: 'Não encontrado' });
  }

  res.json(rows[0]); // Sem senha, sem dados sensíveis
});
```
