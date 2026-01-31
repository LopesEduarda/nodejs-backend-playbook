# 🧩 Arquitetura e Organização de Código

## Separação de Responsabilidades

### Estrutura de Pastas
```
src/
├── controllers/    # Recebe requisições, valida, chama services
├── services/       # Lógica de negócio
├── repositories/   # Acesso a dados
├── models/         # Modelos de dados
├── middlewares/    # Middlewares reutilizáveis
├── utils/          # Funções auxiliares
└── routes/         # Definição de rotas
```

## Controllers, Services, Repositories

### Controller (Camada de Apresentação)
```javascript
// controllers/UsuarioController.js
class UsuarioController {
  constructor(usuarioService) {
    this.usuarioService = usuarioService;
  }

  async criar(req, res, next) {
    try {
      const dados = req.body;
      const usuario = await this.usuarioService.criar(dados);
      res.status(201).json(usuario);
    } catch (error) {
      next(error);
    }
  }

  async buscarPorId(req, res, next) {
    try {
      const { id } = req.params;
      const usuario = await this.usuarioService.buscarPorId(id);
      res.json(usuario);
    } catch (error) {
      next(error);
    }
  }
}
```

### Service (Lógica de Negócio)
```javascript
// services/UsuarioService.js
class UsuarioService {
  constructor(usuarioRepository, emailService) {
    this.usuarioRepository = usuarioRepository;
    this.emailService = emailService;
  }

  async criar(dados) {
    // Validações de negócio
    if (await this.usuarioRepository.existeEmail(dados.email)) {
      throw new Error('Email já cadastrado');
    }

    // Hash de senha
    dados.senha = await bcrypt.hash(dados.senha, 10);

    // Criar usuário
    const usuario = await this.usuarioRepository.criar(dados);

    // Enviar email de boas-vindas
    await this.emailService.enviarBoasVindas(usuario.email);

    return usuario;
  }

  async buscarPorId(id) {
    const usuario = await this.usuarioRepository.buscarPorId(id);
    if (!usuario) {
      throw new Error('Usuário não encontrado');
    }
    return usuario;
  }
}
```

### Repository (Acesso a Dados)
```javascript
// repositories/UsuarioRepository.js
class UsuarioRepository {
  constructor(db) {
    this.db = db;
  }

  async criar(dados) {
    const [result] = await this.db.query(
      'INSERT INTO usuarios (nome, email, senha) VALUES (?, ?, ?)',
      [dados.nome, dados.email, dados.senha]
    );
    return this.buscarPorId(result.insertId);
  }

  async buscarPorId(id) {
    const [rows] = await this.db.query(
      'SELECT * FROM usuarios WHERE id = ?',
      [id]
    );
    return rows[0] || null;
  }

  async existeEmail(email) {
    const [rows] = await this.db.query(
      'SELECT COUNT(*) as count FROM usuarios WHERE email = ?',
      [email]
    );
    return rows[0].count > 0;
  }
}
```

## SOLID

### Single Responsibility Principle (SRP)
```javascript
// ❌ Classe com múltiplas responsabilidades
class Usuario {
  criar() { /* ... */ }
  enviarEmail() { /* ... */ }
  validar() { /* ... */ }
  salvarNoBanco() { /* ... */ }
}

// ✅ Cada classe com uma responsabilidade
class UsuarioService {
  criar() { /* ... */ }
}

class EmailService {
  enviar() { /* ... */ }
}

class UsuarioValidator {
  validar() { /* ... */ }
}

class UsuarioRepository {
  salvar() { /* ... */ }
}
```

### Dependency Inversion Principle (DIP)
```javascript
// ❌ Dependência direta de implementação
class UsuarioService {
  constructor() {
    this.repository = new UsuarioRepository(); // Acoplado
  }
}

// ✅ Dependência de abstração (interface)
class UsuarioService {
  constructor(usuarioRepository) { // Injeção de dependência
    this.repository = usuarioRepository;
  }
}

// Uso
const repository = new UsuarioRepository(db);
const service = new UsuarioService(repository);
```

## Dependency Injection

```javascript
// container.js - Container de dependências
class Container {
  constructor() {
    this.services = {};
  }

  register(name, factory) {
    this.services[name] = factory;
  }

  get(name) {
    if (!this.services[name]) {
      throw new Error(`Serviço ${name} não registrado`);
    }
    return this.services[name](this);
  }
}

// Configurar dependências
const container = new Container();

container.register('db', () => mysql.createConnection(config));
container.register('usuarioRepository', (c) =>
  new UsuarioRepository(c.get('db'))
);
container.register('emailService', () => new EmailService());
container.register('usuarioService', (c) =>
  new UsuarioService(
    c.get('usuarioRepository'),
    c.get('emailService')
  )
);

// Usar
const usuarioService = container.get('usuarioService');
```

## Clean Architecture (Prática)

```
src/
├── domain/           # Entidades e regras de negócio puras
│   └── Usuario.js
├── application/      # Casos de uso (services)
│   └── CriarUsuario.js
├── infrastructure/   # Implementações (banco, email, etc)
│   ├── database/
│   └── email/
└── presentation/     # Controllers, rotas
    └── controllers/
```

### Exemplo
```javascript
// domain/Usuario.js - Entidade pura
class Usuario {
  constructor(nome, email, senha) {
    this.nome = nome;
    this.email = email;
    this.senha = senha;
  }

  validar() {
    if (!this.email.includes('@')) {
      throw new Error('Email inválido');
    }
  }
}

// application/CriarUsuario.js - Caso de uso
class CriarUsuario {
  constructor(usuarioRepository, emailService) {
    this.repository = usuarioRepository;
    this.emailService = emailService;
  }

  async executar(dados) {
    const usuario = new Usuario(dados.nome, dados.email, dados.senha);
    usuario.validar();

    const criado = await this.repository.salvar(usuario);
    await this.emailService.enviarBoasVindas(criado.email);

    return criado;
  }
}
```

## Design Patterns

### Factory
```javascript
// factories/EmailServiceFactory.js
class EmailServiceFactory {
  static criar(tipo) {
    switch (tipo) {
      case 'smtp':
        return new SMTPEmailService();
      case 'sendgrid':
        return new SendGridEmailService();
      default:
        throw new Error('Tipo de email service inválido');
    }
  }
}

// Uso
const emailService = EmailServiceFactory.criar(process.env.EMAIL_TYPE);
```

### Strategy
```javascript
// strategies/PagamentoStrategy.js
class PagamentoStrategy {
  processar(valor) {
    throw new Error('Método deve ser implementado');
  }
}

class PagamentoCartao extends PagamentoStrategy {
  processar(valor) {
    // Lógica de pagamento com cartão
  }
}

class PagamentoBoleto extends PagamentoStrategy {
  processar(valor) {
    // Lógica de pagamento com boleto
  }
}

// Uso
class ProcessadorPagamento {
  constructor(strategy) {
    this.strategy = strategy;
  }

  processar(valor) {
    return this.strategy.processar(valor);
  }
}

const processador = new ProcessadorPagamento(new PagamentoCartao());
```

### Repository
```javascript
// repositories/BaseRepository.js
class BaseRepository {
  constructor(db, tabela) {
    this.db = db;
    this.tabela = tabela;
  }

  async buscarPorId(id) {
    const [rows] = await this.db.query(
      `SELECT * FROM ${this.tabela} WHERE id = ?`,
      [id]
    );
    return rows[0];
  }

  async listar() {
    const [rows] = await this.db.query(`SELECT * FROM ${this.tabela}`);
    return rows;
  }
}

// Usar
class UsuarioRepository extends BaseRepository {
  constructor(db) {
    super(db, 'usuarios');
  }

  async buscarPorEmail(email) {
    // Método específico
  }
}
```

### Adapter
```javascript
// adapters/EmailAdapter.js
// Adapta diferentes serviços de email para mesma interface
class EmailAdapter {
  enviar(destino, assunto, corpo) {
    throw new Error('Método deve ser implementado');
  }
}

class SendGridAdapter extends EmailAdapter {
  constructor(sendGridClient) {
    super();
    this.client = sendGridClient;
  }

  async enviar(destino, assunto, corpo) {
    return this.client.send({
      to: destino,
      subject: assunto,
      text: corpo
    });
  }
}

// Uso - código não precisa saber qual serviço está sendo usado
const emailService = new SendGridAdapter(sendGridClient);
await emailService.enviar('user@email.com', 'Assunto', 'Corpo');
```

## 💡 Sinal de Pleno

Você pensa na **evolução do código**, não só na feature atual.

### Exemplo: Código Evolutivo
```javascript
// ✅ Preparado para mudanças
class NotificacaoService {
  constructor(notificadores) { // Array de notificadores
    this.notificadores = notificadores;
  }

  async notificar(usuario, mensagem) {
    // Fácil adicionar novos tipos de notificação
    await Promise.all(
      this.notificadores.map(n => n.enviar(usuario, mensagem))
    );
  }
}

// Adicionar novo tipo é só injetar
const notificacaoService = new NotificacaoService([
  new EmailNotificador(),
  new SMSNotificador(),
  new PushNotificador() // Novo, sem quebrar código existente
]);
```
