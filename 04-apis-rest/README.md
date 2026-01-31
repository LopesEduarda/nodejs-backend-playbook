# 🔌 APIs REST Bem Feitas

## Semântica HTTP

### Métodos HTTP
```javascript
// GET - Buscar recurso
app.get('/usuarios/:id', async (req, res) => {
  const usuario = await buscarUsuario(req.params.id);
  res.json(usuario);
});

// POST - Criar recurso
app.post('/usuarios', async (req, res) => {
  const usuario = await criarUsuario(req.body);
  res.status(201).json(usuario);
});

// PUT - Substituir recurso completo
app.put('/usuarios/:id', async (req, res) => {
  const usuario = await atualizarUsuario(req.params.id, req.body);
  res.json(usuario);
});

// PATCH - Atualizar parcialmente
app.patch('/usuarios/:id', async (req, res) => {
  const usuario = await atualizarParcialUsuario(req.params.id, req.body);
  res.json(usuario);
});

// DELETE - Remover recurso
app.delete('/usuarios/:id', async (req, res) => {
  await deletarUsuario(req.params.id);
  res.status(204).send();
});
```

### Status Codes
```javascript
// 2xx - Sucesso
res.status(200).json({ dados }); // OK
res.status(201).json({ dados }); // Criado
res.status(204).send(); // Sem conteúdo (DELETE)

// 4xx - Erro do cliente
res.status(400).json({ erro: 'Dados inválidos' }); // Bad Request
res.status(401).json({ erro: 'Não autenticado' }); // Unauthorized
res.status(403).json({ erro: 'Sem permissão' }); // Forbidden
res.status(404).json({ erro: 'Não encontrado' }); // Not Found
res.status(409).json({ erro: 'Conflito' }); // Conflict

// 5xx - Erro do servidor
res.status(500).json({ erro: 'Erro interno' }); // Internal Server Error
res.status(503).json({ erro: 'Serviço indisponível' }); // Service Unavailable
```

## Autenticação: JWT

```javascript
const jwt = require('jsonwebtoken');

// Gerar token
function gerarToken(usuario) {
  return jwt.sign(
    { id: usuario.id, email: usuario.email },
    process.env.JWT_SECRET,
    { expiresIn: '15m' }
  );
}

// Middleware de autenticação
function autenticar(req, res, next) {
  const token = req.headers.authorization?.split(' ')[1];

  if (!token) {
    return res.status(401).json({ erro: 'Token não fornecido' });
  }

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.usuario = decoded;
    next();
  } catch (error) {
    return res.status(401).json({ erro: 'Token inválido' });
  }
}

// Usar middleware
app.get('/perfil', autenticar, (req, res) => {
  res.json({ usuario: req.usuario });
});
```

## Refresh Token

```javascript
// Login retorna access token e refresh token
app.post('/login', async (req, res) => {
  const { email, senha } = req.body;
  const usuario = await validarCredenciais(email, senha);

  const accessToken = gerarToken(usuario, '15m');
  const refreshToken = gerarToken(usuario, '7d');

  // Salvar refresh token no banco
  await salvarRefreshToken(usuario.id, refreshToken);

  res.json({ accessToken, refreshToken });
});

// Endpoint para renovar token
app.post('/refresh', async (req, res) => {
  const { refreshToken } = req.body;

  try {
    const decoded = jwt.verify(refreshToken, process.env.JWT_SECRET);
    const tokenValido = await verificarRefreshToken(refreshToken);

    if (!tokenValido) {
      return res.status(401).json({ erro: 'Refresh token inválido' });
    }

    const novoAccessToken = gerarToken({ id: decoded.id }, '15m');
    res.json({ accessToken: novoAccessToken });
  } catch (error) {
    res.status(401).json({ erro: 'Token inválido' });
  }
});
```

## Autorização (Roles e Permissions)

```javascript
// Middleware de autorização
function autorizar(...roles) {
  return (req, res, next) => {
    if (!req.usuario) {
      return res.status(401).json({ erro: 'Não autenticado' });
    }

    if (!roles.includes(req.usuario.role)) {
      return res.status(403).json({ erro: 'Sem permissão' });
    }

    next();
  };
}

// Usar
app.delete('/usuarios/:id',
  autenticar,
  autorizar('admin'),
  async (req, res) => {
    await deletarUsuario(req.params.id);
    res.status(204).send();
  }
);

// Permissões mais granulares
function temPermissao(permissao) {
  return (req, res, next) => {
    const usuario = req.usuario;
    const temPerm = usuario.permissoes?.includes(permissao);

    if (!temPerm) {
      return res.status(403).json({ erro: 'Sem permissão' });
    }

    next();
  };
}
```

## Versionamento de API

```javascript
// Versão no path
app.use('/api/v1/usuarios', usuariosRouter);
app.use('/api/v2/usuarios', usuariosV2Router);

// Versão no header
app.use((req, res, next) => {
  const version = req.headers['api-version'] || 'v1';
  req.apiVersion = version;
  next();
});

// Usar versão
app.get('/usuarios', (req, res) => {
  if (req.apiVersion === 'v2') {
    return res.json({ usuarios: [], metadata: {} });
  }
  return res.json([]);
});
```

## Validação de Dados

```javascript
const { body, validationResult } = require('express-validator');

// Middleware de validação
const validarUsuario = [
  body('email').isEmail().withMessage('Email inválido'),
  body('senha').isLength({ min: 8 }).withMessage('Senha muito curta'),
  body('nome').notEmpty().withMessage('Nome obrigatório'),
  (req, res, next) => {
    const erros = validationResult(req);
    if (!erros.isEmpty()) {
      return res.status(400).json({ erros: erros.array() });
    }
    next();
  }
];

// Usar
app.post('/usuarios', validarUsuario, async (req, res) => {
  const usuario = await criarUsuario(req.body);
  res.status(201).json(usuario);
});
```

## Tratamento de Erros Consistente

```javascript
// Middleware de erro global
function tratarErro(error, req, res, next) {
  console.error(error);

  // Erro de validação
  if (error.name === 'ValidationError') {
    return res.status(400).json({
      erro: 'Dados inválidos',
      detalhes: error.message
    });
  }

  // Erro de autenticação
  if (error.name === 'UnauthorizedError') {
    return res.status(401).json({
      erro: 'Não autenticado'
    });
  }

  // Erro genérico
  res.status(500).json({
    erro: 'Erro interno do servidor',
    // Em produção, não expor detalhes
    ...(process.env.NODE_ENV === 'development' && { stack: error.stack })
  });
}

// Usar
app.use(tratarErro);

// Lançar erros customizados
class ErroNegocio extends Error {
  constructor(mensagem, statusCode = 400) {
    super(mensagem);
    this.statusCode = statusCode;
    this.name = 'ErroNegocio';
  }
}

// Usar
if (!usuario) {
  throw new ErroNegocio('Usuário não encontrado', 404);
}
```

## Documentação (Swagger/OpenAPI)

```javascript
const swaggerJsdoc = require('swagger-jsdoc');
const swaggerUi = require('swagger-ui-express');

const swaggerOptions = {
  definition: {
    openapi: '3.0.0',
    info: {
      title: 'API de Usuários',
      version: '1.0.0',
    },
    servers: [
      {
        url: 'http://localhost:3000',
      },
    ],
  },
  apis: ['./routes/*.js'],
};

const swaggerSpec = swaggerJsdoc(swaggerOptions);
app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(swaggerSpec));

// Documentar endpoint
/**
 * @swagger
 * /usuarios:
 *   get:
 *     summary: Lista todos os usuários
 *     tags: [Usuários]
 *     responses:
 *       200:
 *         description: Lista de usuários
 */
app.get('/usuarios', async (req, res) => {
  // ...
});
```

## 💡 Sinal de Pleno

Sua API é **previsível, clara e fácil de consumir**.

### Exemplo: API Bem Estruturada
```javascript
// Estrutura consistente de resposta
{
  "dados": [...],
  "meta": {
    "total": 100,
    "pagina": 1,
    "porPagina": 10
  },
  "links": {
    "self": "/api/v1/usuarios?pagina=1",
    "next": "/api/v1/usuarios?pagina=2"
  }
}

// Tratamento de erros consistente
{
  "erro": {
    "codigo": "USUARIO_NAO_ENCONTRADO",
    "mensagem": "Usuário não encontrado",
    "detalhes": {}
  }
}
```
