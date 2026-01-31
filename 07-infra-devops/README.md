# ⚙️ Infra & DevOps

## Docker

### Dockerfile
```dockerfile
# Dockerfile
FROM node:18-alpine

WORKDIR /app

# Copiar arquivos de dependências
COPY package*.json ./

# Instalar dependências
RUN npm ci --only=production

# Copiar código
COPY . .

# Expor porta
EXPOSE 3000

# Comando para iniciar
CMD ["node", "src/index.js"]
```

### .dockerignore
```
node_modules
npm-debug.log
.env
.git
.gitignore
README.md
```

### Docker Compose
```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DB_HOST=db
      - DB_PASSWORD=senha123
    depends_on:
      - db
    volumes:
      - ./logs:/app/logs

  db:
    image: mysql:8.0
    environment:
      - MYSQL_ROOT_PASSWORD=senha123
      - MYSQL_DATABASE=meudb
    volumes:
      - db_data:/var/lib/mysql
    ports:
      - "3306:3306"

volumes:
  db_data:
```

### Comandos Úteis
```bash
# Build
docker build -t minha-app .

# Run
docker run -p 3000:3000 minha-app

# Compose
docker-compose up -d
docker-compose down
docker-compose logs -f app
```

## Variáveis de Ambiente

### .env
```env
NODE_ENV=production
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=senha123
DB_NAME=meudb
JWT_SECRET=seu-secret-super-seguro
REDIS_URL=redis://localhost:6379
```

### .env.example
```env
NODE_ENV=development
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=meudb
JWT_SECRET=
REDIS_URL=redis://localhost:6379
```

### Uso no Código
```javascript
require('dotenv').config();

const config = {
  port: process.env.PORT || 3000,
  db: {
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME
  },
  jwt: {
    secret: process.env.JWT_SECRET
  }
};
```

## Logs Estruturados

### Winston
```javascript
const winston = require('winston');

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' })
  ]
});

// Em produção, adicionar console também
if (process.env.NODE_ENV !== 'production') {
  logger.add(new winston.transports.Console({
    format: winston.format.simple()
  }));
}

// Usar
logger.info('Usuário criado', { userId: 123, email: 'joao@email.com' });
logger.error('Erro ao processar', { error: error.message, stack: error.stack });
```

### Pino (Mais Performático)
```javascript
const pino = require('pino');

const logger = pino({
  level: process.env.LOG_LEVEL || 'info',
  transport: {
    target: 'pino-pretty',
    options: {
      colorize: true
    }
  }
});

// Usar
logger.info({ userId: 123 }, 'Usuário criado');
logger.error({ err: error }, 'Erro ao processar');
```

## Monitoramento Básico

### Health Check
```javascript
// routes/health.js
app.get('/health', (req, res) => {
  res.json({
    status: 'ok',
    timestamp: new Date().toISOString(),
    uptime: process.uptime()
  });
});

// Health check com dependências
app.get('/health/ready', async (req, res) => {
  try {
    // Verificar banco
    await db.query('SELECT 1');

    // Verificar Redis
    await redis.ping();

    res.json({ status: 'ready' });
  } catch (error) {
    res.status(503).json({ status: 'not ready', error: error.message });
  }
});
```

### Métricas Básicas
```javascript
// middleware/metrics.js
function metrics(req, res, next) {
  const start = Date.now();

  res.on('finish', () => {
    const duration = Date.now() - start;
    console.log(JSON.stringify({
      method: req.method,
      path: req.path,
      status: res.statusCode,
      duration: `${duration}ms`
    }));
  });

  next();
}

app.use(metrics);
```

## CI/CD

### GitHub Actions
```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      mysql:
        image: mysql:8.0
        env:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: testdb
        ports:
          - 3306:3306

    steps:
      - uses: actions/checkout@v2

      - name: Setup Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '18'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
        env:
          DB_HOST: localhost
          DB_PASSWORD: root
          DB_NAME: testdb

      - name: Build
        run: npm run build
```

### Deploy
```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2

      - name: Deploy to server
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.HOST }}
          username: ${{ secrets.USERNAME }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            cd /app
            git pull
            npm ci --only=production
            pm2 restart app
```

## AWS - Conceitos Básicos

### EC2 (Servidor Virtual)
```bash
# Conectar via SSH
ssh -i chave.pem ubuntu@ec2-xxx.amazonaws.com

# Instalar Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Instalar PM2
sudo npm install -g pm2

# Iniciar app
pm2 start src/index.js --name app
pm2 save
pm2 startup
```

### S3 (Armazenamento)
```javascript
const AWS = require('aws-sdk');
const s3 = new AWS.S3();

// Upload
async function uploadArquivo(buffer, nome) {
  const params = {
    Bucket: 'meu-bucket',
    Key: nome,
    Body: buffer
  };
  return s3.upload(params).promise();
}

// Download
async function downloadArquivo(nome) {
  const params = {
    Bucket: 'meu-bucket',
    Key: nome
  };
  return s3.getObject(params).promise();
}
```

### RDS (Banco de Dados Gerenciado)
```javascript
// Conectar ao RDS (mesmo código, só muda o host)
const db = mysql.createConnection({
  host: process.env.RDS_HOSTNAME,
  user: process.env.RDS_USERNAME,
  password: process.env.RDS_PASSWORD,
  database: process.env.RDS_DB_NAME,
  port: process.env.RDS_PORT
});
```

### IAM (Gerenciamento de Acesso)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::meu-bucket/*"
    }
  ]
}
```

## PM2 (Gerenciador de Processos)

```javascript
// ecosystem.config.js
module.exports = {
  apps: [{
    name: 'app',
    script: 'src/index.js',
    instances: 2, // Cluster mode
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production'
    },
    error_file: './logs/err.log',
    out_file: './logs/out.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z'
  }]
};
```

```bash
# Comandos
pm2 start ecosystem.config.js
pm2 list
pm2 logs app
pm2 restart app
pm2 stop app
pm2 delete app
```

## 💡 Sinal de Pleno

Você entende como seu código **roda em produção**.

### Checklist de Produção
- [ ] Variáveis de ambiente configuradas
- [ ] Logs estruturados
- [ ] Health checks implementados
- [ ] Tratamento de erros global
- [ ] Graceful shutdown
- [ ] Monitoramento básico
- [ ] Backup de banco de dados
- [ ] Rate limiting configurado
- [ ] HTTPS habilitado
- [ ] CORS configurado corretamente
