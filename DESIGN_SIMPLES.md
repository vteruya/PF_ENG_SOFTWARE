# Design Simples - Análise do Backend

## Sobre o YAGNI

O princípio YAGNI (You Aren't Gonna Need It) propõe que devemos implementar apenas o necessário no momento, evitando adicionar complexidade sem necessidade.

---

## Pontos que seguem Design Simples

### 1. Funções diretas e com responsabilidade clara

O backend apresenta funções bem objetivas, cada uma responsável por uma tarefa específica, como:

* Listar perguntas
* Cadastrar perguntas
* Cadastrar respostas
* Buscar perguntas e respostas

Essa separação facilita o entendimento e manutenção do código.

---

### 2. Acesso simples ao banco de dados

O sistema utiliza consultas SQL diretas para interagir com o banco de dados:

* Queries simples
* Sem uso de frameworks ou abstrações complexas

Isso reduz a complexidade e torna o comportamento do sistema mais previsível.

---

### 3. Cálculo sob demanda

Algumas informações, como a quantidade de respostas de uma pergunta, são calculadas apenas quando necessário.

Isso evita armazenar dados redundantes e mantém o sistema mais simples.

---

## Pontos de melhoria

### 1. Performance em consultas

Em algumas situações, podem ocorrer múltiplas consultas ao banco para obter informações relacionadas.

Eu faria:

* Utilizar consultas mais otimizadas (ex: JOIN ou agrupamentos)

---

### 2. Reutilização de código

A lógica de acesso ao banco aparece distribuída em várias funções.

Eu faria:

* Criar uma camada intermediária (ex: services) para centralizar essa lógica

---

### 3. Validação de dados

O sistema não apresenta validações mais robustas para os dados recebidos.

Eu faria:

* Validar entradas do usuário
* Melhorar o tratamento de erros

---

### 4. Organização do código

A lógica do sistema pode ser melhor organizada separando responsabilidades.

Eu faria:

* Dividir melhor as camadas (rotas, serviços, acesso a dados)

---

## Conclusão

O backend segue bem o conceito de design simples, com código direto, de fácil entendimento e sem complexidade desnecessária.

Mesmo assim, existem oportunidades de melhoria principalmente em organização, reutilização de código e otimização de consultas.
