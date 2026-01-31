# 🧠 Base Sólida de JavaScript

## Escopo, Closures e Hoisting

### Escopo
```javascript
// Escopo Global
var global = "sou global";

function exemplo() {
  // Escopo de Função
  var local = "sou local";
  console.log(global); // ✅ acessa
  console.log(local);  // ✅ acessa
}

console.log(local); // ❌ ReferenceError

// Escopo de Bloco (let/const)
if (true) {
  let bloco = "sou de bloco";
  const constante = "também sou";
}
console.log(bloco); // ❌ ReferenceError
```

### Closures
```javascript
function criarContador() {
  let contador = 0; // Variável privada

  return function() {
    contador++;
    return contador;
  };
}

const contador = criarContador();
console.log(contador()); // 1
console.log(contador()); // 2
// contador não pode ser acessado diretamente de fora
```

### Hoisting
```javascript
// var é "elevada" mas não inicializada
console.log(x); // undefined (não dá erro)
var x = 5;

// let/const não são hoisted da mesma forma
console.log(y); // ❌ ReferenceError
let y = 5;

// Funções são hoisted completamente
digaOi(); // ✅ funciona
function digaOi() {
  console.log("Oi!");
}
```

## Event Loop

```javascript
// Ordem de execução
console.log('1');

setTimeout(() => console.log('2'), 0);

Promise.resolve().then(() => console.log('3'));

console.log('4');

// Saída: 1, 4, 3, 2
// Por quê?
// 1. Código síncrono executa primeiro
// 2. Promises (microtask) têm prioridade sobre setTimeout (macrotask)
// 3. setTimeout vai para o final da fila
```

## Promises, async/await

### Promises
```javascript
// Criando uma Promise
const buscarDados = () => {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      const sucesso = true;
      if (sucesso) {
        resolve({ dados: "sucesso!" });
      } else {
        reject(new Error("Falhou!"));
      }
    }, 1000);
  });
};

// Usando .then()
buscarDados()
  .then(dados => console.log(dados))
  .catch(erro => console.error(erro));
```

### async/await
```javascript
// Mesma função com async/await
async function processarDados() {
  try {
    const dados = await buscarDados();
    console.log(dados);
  } catch (erro) {
    console.error(erro);
  }
}

// Múltiplas promises
async function buscarMultiplos() {
  const [dados1, dados2] = await Promise.all([
    buscarDados(),
    buscarDados()
  ]);
  return { dados1, dados2 };
}
```

## Síncrono vs Assíncrono

### Síncrono (bloqueante)
```javascript
// Bloqueia a thread até terminar
function calcularPesado() {
  let soma = 0;
  for (let i = 0; i < 1000000000; i++) {
    soma += i;
  }
  return soma;
}

console.log("Antes");
const resultado = calcularPesado(); // Bloqueia aqui
console.log("Depois"); // Só executa depois
```

### Assíncrono (não bloqueante)
```javascript
// Não bloqueia, continua executando
console.log("Antes");

setTimeout(() => {
  console.log("Dentro do timeout");
}, 1000);

console.log("Depois"); // Executa imediatamente

// Saída: Antes, Depois, Dentro do timeout
```

## I/O Bound vs CPU Bound

### I/O Bound (espera por recursos externos)
```javascript
// Espera por rede, disco, banco de dados
async function buscarAPI() {
  const resposta = await fetch('https://api.exemplo.com/dados');
  return resposta.json();
}
// Node.js é ótimo para isso (não bloqueia)
```

### CPU Bound (processamento pesado)
```javascript
// Processamento intensivo de CPU
function calcularHash(dados) {
  // Cálculos pesados
  let hash = 0;
  for (let i = 0; i < dados.length; i++) {
    hash = ((hash << 5) - hash) + dados.charCodeAt(i);
  }
  return hash;
}
// Pode bloquear o Event Loop
// Solução: Worker Threads ou dividir em chunks
```

## Mutabilidade vs Imutabilidade

### Mutável (mudança direta)
```javascript
const array = [1, 2, 3];
array.push(4); // Modifica o original
console.log(array); // [1, 2, 3, 4]

const obj = { nome: "João" };
obj.idade = 30; // Modifica o original
```

### Imutável (cria novo)
```javascript
// Arrays
const original = [1, 2, 3];
const novo = [...original, 4]; // Cria novo array
console.log(original); // [1, 2, 3] (inalterado)

// Objetos
const originalObj = { nome: "João" };
const novoObj = { ...originalObj, idade: 30 }; // Cria novo objeto
console.log(originalObj); // { nome: "João" } (inalterado)

// Métodos imutáveis
const numeros = [1, 2, 3];
const dobrados = numeros.map(n => n * 2); // Novo array
const filtrados = numeros.filter(n => n > 1); // Novo array
```

## Manipulação de Arrays e Objetos

### Arrays - Métodos úteis
```javascript
const usuarios = [
  { id: 1, nome: "João", ativo: true },
  { id: 2, nome: "Maria", ativo: false },
  { id: 3, nome: "Pedro", ativo: true }
];

// map - transforma cada elemento
const nomes = usuarios.map(u => u.nome);

// filter - filtra elementos
const ativos = usuarios.filter(u => u.ativo);

// find - encontra primeiro
const joao = usuarios.find(u => u.nome === "João");

// reduce - reduz a um valor
const totalIds = usuarios.reduce((acc, u) => acc + u.id, 0);

// some - verifica se algum atende
const temInativo = usuarios.some(u => !u.ativo);

// every - verifica se todos atendem
const todosAtivos = usuarios.every(u => u.ativo);
```

### Objetos - Desestruturação e Spread
```javascript
const usuario = {
  nome: "João",
  idade: 30,
  email: "joao@email.com"
};

// Desestruturação
const { nome, idade } = usuario;

// Spread operator
const usuarioCompleto = {
  ...usuario,
  telefone: "123456789"
};

// Desestruturação com renomeação
const { nome: nomeUsuario } = usuario;
```

## 💡 Sinal de Pleno

Você sabe explicar **por que** um bug assíncrono aconteceu, não só "arrumar".

### Exemplo: Bug Assíncrono Comum
```javascript
// ❌ ERRADO - array vazio
const usuarios = [];
dados.forEach(id => {
  buscarUsuario(id).then(user => {
    usuarios.push(user);
  });
});
console.log(usuarios); // [] - vazio porque ainda não terminou

// ✅ CORRETO
async function buscarTodos() {
  const usuarios = await Promise.all(
    dados.map(id => buscarUsuario(id))
  );
  console.log(usuarios); // Array completo
}
```
