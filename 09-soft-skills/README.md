# 🧠 Soft Skills Técnicas

## Saber Explicar Decisões Técnicas

### Estrutura de Explicação
```
1. Contexto: Qual o problema?
2. Opções: Quais alternativas existem?
3. Decisão: O que escolhemos e por quê?
4. Trade-offs: O que ganhamos/perdemos?
```

### Exemplo
```markdown
**Decisão: Usar PostgreSQL ao invés de MySQL**

**Contexto:**
Precisamos armazenar dados JSON complexos e fazer queries neles.

**Opções:**
1. MySQL com JSON (suporte limitado)
2. PostgreSQL (suporte nativo robusto)
3. MongoDB (mudança grande de stack)

**Decisão:**
PostgreSQL porque:
- Suporte nativo a JSON/JSONB
- Queries eficientes em JSON
- Mantém ACID e relacionamentos
- Não requer mudança completa de stack

**Trade-offs:**
✅ Ganhamos: Performance em queries JSON, flexibilidade
❌ Perdemos: Conhecimento da equipe (precisa aprender)
```

## Saber Dizer "Não" e Propor Alternativa

### Estrutura
```
1. Reconhecer a necessidade
2. Explicar por que não é viável agora
3. Propor alternativa viável
4. Sugerir quando seria possível
```

### Exemplo
```markdown
**Pedido:** "Vamos adicionar Redis para cache de tudo?"

**Resposta:**
"Entendo que queremos melhorar performance. Porém, adicionar Redis agora:
- Aumenta complexidade de infra
- Requer monitoramento adicional
- Não temos evidência de que é necessário

**Alternativa:**
1. Implementar cache em memória (Node.js) primeiro
2. Medir impacto real
3. Se necessário, aí sim considerar Redis

**Quando considerar Redis:**
- Quando cache em memória não for suficiente
- Quando precisarmos compartilhar cache entre instâncias
- Quando tivermos métricas comprovando necessidade"
```

## Ler Código Legado sem Pânico

### Estratégia
```
1. Entender o que faz (não como)
2. Mapear fluxo principal
3. Identificar dependências
4. Documentar o que descobrir
5. Refatorar gradualmente
```

### Checklist
```markdown
- [ ] Encontrar ponto de entrada
- [ ] Seguir fluxo principal
- [ ] Identificar responsabilidades
- [ ] Mapear dependências
- [ ] Entender dados que fluem
- [ ] Documentar descobertas
- [ ] Criar testes antes de refatorar
```

### Exemplo Prático
```javascript
// Código legado (confuso)
function processar(d) {
  let r = [];
  for (let i = 0; i < d.length; i++) {
    if (d[i].a > 10) {
      r.push(d[i].b * 2);
    }
  }
  return r;
}

// Passo 1: Entender o que faz
// Filtra itens onde 'a' > 10 e retorna 'b' * 2

// Passo 2: Refatorar gradualmente
function processar(dados) {
  return dados
    .filter(item => item.a > 10)
    .map(item => item.b * 2);
}

// Passo 3: Adicionar contexto
function calcularValorDobrado(dados) {
  // Filtra itens com valor acima de 10
  // Retorna o dobro do campo 'b'
  return dados
    .filter(item => item.valor > 10)
    .map(item => item.campoB * 2);
}
```

## Pedir Ajuda com Contexto

### ❌ Pedido Ruim
```
"Meu código não funciona, ajuda?"
```

### ✅ Pedido Bom
```markdown
**Contexto:**
Estou implementando autenticação JWT no endpoint /login.

**O que tentei:**
- Implementei geração de token
- Adicionei middleware de autenticação
- Testei localmente e funcionou

**Problema:**
Em produção, tokens são rejeitados com "Token inválido"

**Erro específico:**
```
Error: invalid signature
    at jwt.verify
```

**O que já verifiquei:**
- JWT_SECRET está definido
- Mesmo secret em dev e prod
- Tokens são gerados corretamente

**Código relevante:**
[link ou snippet]

**O que preciso:**
Entender por que assinatura está inválida em produção
```

### Template
```
**Contexto:** [O que você está fazendo]
**Objetivo:** [O que quer alcançar]
**O que tentei:** [Soluções já testadas]
**Problema:** [O que não está funcionando]
**Erro:** [Mensagem de erro específica]
**Código:** [Snippet relevante]
**Ambiente:** [Dev/Prod, versões, etc]
```

## Dar Feedback Técnico

### Estrutura de Feedback Construtivo
```
1. Reconhecer o que está bom
2. Apontar o que pode melhorar (específico)
3. Explicar o impacto
4. Sugerir como melhorar
```

### Exemplo
```markdown
**Feedback sobre PR de autenticação:**

✅ **Pontos positivos:**
- Estrutura de código clara
- Validações bem implementadas
- Testes cobrindo casos principais

💡 **Sugestões:**

1. **Segurança:**
   - Adicionar rate limiting no endpoint de login
   - Considerar expiração mais curta para access token (15min)

2. **Tratamento de erro:**
   - Mensagens de erro muito genéricas ("Erro ao autenticar")
   - Sugestão: diferenciar "credenciais inválidas" de "erro interno"

3. **Código:**
   - Função `validarCredenciais` está fazendo duas coisas (buscar + validar)
   - Sugestão: separar em `buscarUsuario` e `verificarSenha`

**Impacto:**
Essas mudanças melhoram segurança e manutenibilidade.

**Posso ajudar a implementar se quiser!**
```

### Regras de Ouro
- Seja específico (não "código ruim", mas "função muito longa")
- Seja construtivo (sugira solução, não só problema)
- Reconheça o que está bom
- Ofereça ajuda
- Foque no código, não na pessoa

## Comunicação Técnica Eficaz

### Em Reuniões
```markdown
**Antes:**
- Preparar pontos principais
- Ter dados/métricas se possível
- Pensar em alternativas

**Durante:**
- Falar em termos de impacto de negócio
- Usar exemplos concretos
- Escutar antes de responder

**Depois:**
- Resumir decisões
- Documentar próximos passos
```

### Em Documentação
```markdown
# Exemplo: Documentar Decisão Arquitetural

## Decisão: Usar Repository Pattern

**Status:** Aceito

**Contexto:**
Precisamos trocar banco de dados no futuro sem quebrar código.

**Decisão:**
Implementar Repository Pattern para abstrair acesso a dados.

**Consequências:**
- ✅ Código mais testável (mock de repository)
- ✅ Fácil trocar implementação de banco
- ❌ Mais camadas (pode parecer over-engineering)
- ❌ Requer disciplina da equipe

**Alternativas consideradas:**
- Active Record: mais simples, mas acopla código ao banco
- DAO: similar, mas Repository é mais semântico para domínio
```

## 💡 Sinal de Pleno

Você **destrava o time**, não só a task.

### Exemplos de Destravar o Time
- Documentar padrões que a equipe pode seguir
- Criar exemplos reutilizáveis
- Explicar decisões técnicas para todos entenderem
- Identificar e resolver bloqueios antes que afetem outros
- Compartilhar conhecimento (pair programming, code review)
- Simplificar processos complexos

### Checklist de Pleno
- [ ] Explico decisões técnicas claramente
- [ ] Sei quando dizer "não" e propor alternativas
- [ ] Leio código legado sem desespero
- [ ] Peço ajuda com contexto completo
- [ ] Dou feedback construtivo
- [ ] Documento o que aprendo
- [ ] Compartilho conhecimento
- [ ] Penso no impacto no time, não só na task
