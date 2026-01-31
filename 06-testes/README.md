# 🧪 Testes

## Testes Unitários

### Exemplo Básico
```javascript
// utils/calculadora.js
function somar(a, b) {
  return a + b;
}

// utils/calculadora.test.js
const { somar } = require('./calculadora');

describe('Calculadora', () => {
  test('deve somar dois números', () => {
    expect(somar(2, 3)).toBe(5);
  });

  test('deve somar números negativos', () => {
    expect(somar(-1, -2)).toBe(-3);
  });
});
```

### Testando Services
```javascript
// services/UsuarioService.js
class UsuarioService {
  constructor(usuarioRepository) {
    this.repository = usuarioRepository;
  }

  async criar(dados) {
    if (await this.repository.existeEmail(dados.email)) {
      throw new Error('Email já existe');
    }
    return this.repository.criar(dados);
  }
}

// services/UsuarioService.test.js
describe('UsuarioService', () => {
  let service;
  let mockRepository;

  beforeEach(() => {
    mockRepository = {
      existeEmail: jest.fn(),
      criar: jest.fn()
    };
    service = new UsuarioService(mockRepository);
  });

  test('deve criar usuário quando email não existe', async () => {
    mockRepository.existeEmail.mockResolvedValue(false);
    mockRepository.criar.mockResolvedValue({ id: 1, nome: 'João' });

    const resultado = await service.criar({ nome: 'João', email: 'joao@email.com' });

    expect(resultado).toEqual({ id: 1, nome: 'João' });
    expect(mockRepository.criar).toHaveBeenCalled();
  });

  test('deve lançar erro quando email já existe', async () => {
    mockRepository.existeEmail.mockResolvedValue(true);

    await expect(
      service.criar({ nome: 'João', email: 'joao@email.com' })
    ).rejects.toThrow('Email já existe');

    expect(mockRepository.criar).not.toHaveBeenCalled();
  });
});
```

## Testes de Integração

```javascript
// tests/integration/usuario.test.js
const request = require('supertest');
const app = require('../../app');
const db = require('../../database');

describe('API de Usuários', () => {
  beforeEach(async () => {
    // Limpar banco antes de cada teste
    await db.query('DELETE FROM usuarios');
  });

  afterAll(async () => {
    await db.end();
  });

  test('POST /usuarios deve criar usuário', async () => {
    const resposta = await request(app)
      .post('/usuarios')
      .send({
        nome: 'João',
        email: 'joao@email.com',
        senha: 'senha123'
      })
      .expect(201);

    expect(resposta.body).toHaveProperty('id');
    expect(resposta.body.email).toBe('joao@email.com');
  });

  test('GET /usuarios/:id deve retornar usuário', async () => {
    // Criar usuário primeiro
    const [result] = await db.query(
      'INSERT INTO usuarios (nome, email, senha) VALUES (?, ?, ?)',
      ['João', 'joao@email.com', 'hash123']
    );

    const resposta = await request(app)
      .get(`/usuarios/${result.insertId}`)
      .expect(200);

    expect(resposta.body.nome).toBe('João');
  });
});
```

## Mocks e Stubs

### Mock de Dependências
```javascript
// Mock de módulo externo
jest.mock('../../services/EmailService', () => ({
  EmailService: jest.fn().mockImplementation(() => ({
    enviar: jest.fn().mockResolvedValue(true)
  }))
}));

// Mock de função
const bcrypt = require('bcrypt');
jest.spyOn(bcrypt, 'hash').mockResolvedValue('hash123');

// Mock de requisição HTTP
const axios = require('axios');
jest.mock('axios');
axios.get.mockResolvedValue({ data: { resultado: 'ok' } });
```

### Stub de Banco de Dados
```javascript
// Criar stub do repository
const criarStubRepository = () => ({
  buscarPorId: jest.fn(),
  criar: jest.fn(),
  listar: jest.fn()
});

// Usar no teste
test('deve buscar usuário', async () => {
  const stubRepo = criarStubRepository();
  stubRepo.buscarPorId.mockResolvedValue({ id: 1, nome: 'João' });

  const service = new UsuarioService(stubRepo);
  const usuario = await service.buscarPorId(1);

  expect(usuario.nome).toBe('João');
});
```

## O Que Testar e O Que Não Testar

### ✅ Testar
- **Regras de negócio**: validações, cálculos, transformações
- **Lógica complexa**: algoritmos, condições
- **Integrações críticas**: pagamento, autenticação
- **Casos de erro**: tratamento de exceções

```javascript
// ✅ Testar regra de negócio
test('não deve permitir desconto maior que 50%', () => {
  expect(() => aplicarDesconto(100, 60)).toThrow();
});

// ✅ Testar lógica complexa
test('deve calcular frete corretamente', () => {
  expect(calcularFrete(100, 'SP')).toBe(10);
  expect(calcularFrete(100, 'AC')).toBe(25);
});
```

### ❌ Não Testar
- **Código de framework**: Express, bibliotecas externas
- **Getters/Setters simples**: sem lógica
- **Código trivial**: funções muito simples
- **Implementações de terceiros**: não testar bibliotecas

```javascript
// ❌ Não testar - muito trivial
test('getter retorna valor', () => {
  const obj = { nome: 'João' };
  expect(obj.nome).toBe('João');
});

// ❌ Não testar - código de framework
test('Express retorna JSON', () => {
  // Não testar comportamento do Express
});
```

## Teste de Regra de Negócio vs Infraestrutura

### Regra de Negócio (Domain)
```javascript
// domain/Desconto.js - Teste puro, sem dependências
class Desconto {
  calcular(valor, percentual) {
    if (percentual > 50) {
      throw new Error('Desconto máximo é 50%');
    }
    return valor * (percentual / 100);
  }
}

// domain/Desconto.test.js
describe('Desconto', () => {
  test('deve calcular desconto corretamente', () => {
    const desconto = new Desconto();
    expect(desconto.calcular(100, 10)).toBe(10);
  });

  test('não deve permitir desconto maior que 50%', () => {
    const desconto = new Desconto();
    expect(() => desconto.calcular(100, 60)).toThrow();
  });
});
```

### Infraestrutura (Integration)
```javascript
// Testa integração com banco, APIs externas
describe('UsuarioRepository - Integração', () => {
  test('deve salvar e buscar usuário no banco', async () => {
    const repo = new UsuarioRepository(db);

    const usuario = await repo.criar({
      nome: 'João',
      email: 'joao@email.com'
    });

    const encontrado = await repo.buscarPorId(usuario.id);
    expect(encontrado.nome).toBe('João');
  });
});
```

## Estrutura de Testes

```
tests/
├── unit/              # Testes unitários
│   ├── services/
│   └── utils/
├── integration/       # Testes de integração
│   ├── api/
│   └── database/
└── helpers/           # Funções auxiliares
    └── factories.js
```

### Helpers e Factories
```javascript
// tests/helpers/factories.js
function criarUsuario(dados = {}) {
  return {
    nome: dados.nome || 'João',
    email: dados.email || 'joao@email.com',
    senha: dados.senha || 'senha123',
    ...dados
  };
}

// Usar nos testes
test('deve criar usuário', async () => {
  const dadosUsuario = criarUsuario({ nome: 'Maria' });
  const usuario = await service.criar(dadosUsuario);
  expect(usuario.nome).toBe('Maria');
});
```

## Configuração de Testes

```javascript
// jest.config.js
module.exports = {
  testEnvironment: 'node',
  coverageDirectory: 'coverage',
  collectCoverageFrom: [
    'src/**/*.js',
    '!src/**/*.test.js'
  ],
  testMatch: ['**/__tests__/**/*.js', '**/?(*.)+(spec|test).js']
};

// package.json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  }
}
```

## 💡 Sinal de Pleno

Você escreve código pensando se ele é **testável**.

### Exemplo: Código Testável
```javascript
// ✅ Testável - dependências injetadas
class PedidoService {
  constructor(pedidoRepository, estoqueService, notificacaoService) {
    this.repository = pedidoRepository;
    this.estoque = estoqueService;
    this.notificacao = notificacaoService;
  }

  async criar(dados) {
    await this.estoque.reservar(dados.produtoId);
    const pedido = await this.repository.criar(dados);
    await this.notificacao.enviar(pedido);
    return pedido;
  }
}

// ❌ Não testável - dependências hardcoded
class PedidoService {
  async criar(dados) {
    const estoque = new EstoqueService(); // Acoplado
    const notificacao = new NotificacaoService(); // Acoplado
    // ...
  }
}
```
