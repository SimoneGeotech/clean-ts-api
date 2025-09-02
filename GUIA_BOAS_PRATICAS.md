# 🚀 Guia de Boas Práticas - Clean Node API

Este guia apresenta todas as boas práticas identificadas no projeto **Clean Node API**, um exemplo de arquitetura limpa e bem estruturada para APIs Node.js com TypeScript.

## 📋 Índice

- [🏗️ Arquitetura e Estrutura](#️-arquitetura-e-estrutura)
- [📁 Organização de Diretórios](#-organização-de-diretórios)
- [⚙️ Configurações de Projeto](#️-configurações-de-projeto)
- [🧪 Estratégia de Testes](#-estratégia-de-testes)
- [🔧 Ferramentas e Automação](#-ferramentas-e-automação)
- [💻 Padrões de Código](#-padrões-de-código)
- [🐳 Containerização](#-containerização)
- [📖 Documentação](#-documentação)
- [🔄 CI/CD e Qualidade](#-cicd-e-qualidade)

## 🏗️ Arquitetura e Estrutura

### Clean Architecture
O projeto segue rigorosamente os princípios da **Clean Architecture**, organizando o código em camadas bem definidas:

```
src/
├── domain/          # Camada de Domínio (Entities + Use Cases)
├── data/            # Camada de Dados (Use Cases Implementation)
├── infra/           # Camada de Infraestrutura (External Interfaces)
├── presentation/    # Camada de Apresentação (Controllers + Protocols)
├── validation/      # Validações
└── main/           # Composition Root (Dependency Injection)
```

### Princípios SOLID Aplicados

**✅ Práticas Implementadas:**

1. **Single Responsibility Principle (SRP)**: Cada classe tem uma única responsabilidade
2. **Open/Closed Principle (OCP)**: Extensível sem modificar código existente
3. **Liskov Substitution Principle (LSP)**: Subtipos substituíveis por seus tipos base
4. **Interface Segregation Principle (ISP)**: Interfaces específicas e focadas
5. **Dependency Inversion Principle (DIP)**: Dependências abstraídas por interfaces

### Design Patterns Utilizados

- **Factory Pattern**: Para criação de instâncias (pasta `factories/`)
- **Adapter Pattern**: Para integração com bibliotecas externas
- **Decorator Pattern**: Para funcionalidades adicionais
- **Dependency Injection**: Através do Composition Root
- **Repository Pattern**: Para abstração de dados
- **Builder Pattern**: Para construção de objetos complexos

## 📁 Organização de Diretórios

### Estrutura de Domínio
```typescript
// src/domain/models/survey.ts
export type SurveyModel = {
  id: string
  question: string
  answers: SurveyAnswerModel[]
  date: Date
  didAnswer?: boolean
}
```

### Casos de Uso (Use Cases)
```typescript
// src/domain/usecases/add-account.ts
export interface AddAccount {
  add: (account: AddAccount.Params) => Promise<AddAccount.Result>
}

export namespace AddAccount {
  export type Params = {
    name: string
    email: string
    password: string
  }
  export type Result = boolean
}
```

### Controladores
```typescript
// Exemplo de controlador bem estruturado
export class SignUpController implements Controller {
  constructor (
    private readonly addAccount: AddAccount,
    private readonly validation: Validation,
    private readonly authentication: Authentication
  ) {}

  async handle (request: SignUpController.Request): Promise<HttpResponse> {
    try {
      const error = this.validation.validate(request)
      if (error) return badRequest(error)
      
      // Lógica do controlador...
      
      return ok(authenticationModel)
    } catch (error) {
      return serverError(error)
    }
  }
}
```

### Factories (Dependency Injection)
```typescript
// src/main/factories/usecases/add-account-factory.ts
export const makeDbAddAccount = (): AddAccount => {
  const salt = 12
  const bcryptAdapter = new BcryptAdapter(salt)
  const accountMongoRepository = new AccountMongoRepository()
  return new DbAddAccount(bcryptAdapter, accountMongoRepository, accountMongoRepository)
}
```

## ⚙️ Configurações de Projeto

### TypeScript Configuration
```json
// tsconfig.json
{
  "compilerOptions": {
    "outDir": "dist",
    "module": "commonjs",
    "target": "es2019",
    "esModuleInterop": true,
    "sourceMap": true,
    "rootDirs": ["src", "tests"],
    "baseUrl": "src",
    "paths": {
      "@/tests/*": ["../tests/*"],
      "@/*": ["*"]
    }
  }
}
```

**✅ Boas Práticas:**
- **Path Mapping**: Uso de `@/` para imports limpos
- **Source Maps**: Para debugging eficiente
- **Target ES2019**: Compatibilidade moderna
- **Root Dirs**: Inclui src e tests

### ESLint Configuration
```json
// .eslintrc.json
{
  "extends": "standard-with-typescript",
  "parserOptions": {
    "project": "./tsconfig.json"
  },
  "rules": {
    "@typescript-eslint/strict-boolean-expressions": "off",
    "@typescript-eslint/consistent-type-definitions": "off"
    // Regras customizadas específicas do projeto
  }
}
```

**✅ Boas Práticas:**
- **Standard with TypeScript**: Base sólida de regras
- **Regras Customizadas**: Ajustadas para necessidades específicas
- **Integração com TypeScript**: Parser configurado corretamente

## 🧪 Estratégia de Testes

### Separação de Testes
```javascript
// jest-unit-config.js
const config = require('./jest.config')
config.testMatch = ['**/*.spec.ts']  // Testes unitários

// jest-integration-config.js  
const config = require('./jest.config')
config.testMatch = ['**/*.test.ts']  // Testes de integração
```

### Estrutura de Testes
```typescript
// Exemplo de teste unitário bem estruturado
const mockRequest = (): SignUpController.Request => {
  const password = faker.internet.password()
  return {
    name: faker.name.findName(),
    email: faker.internet.email(),
    password,
    passwordConfirmation: password
  }
}

type SutTypes = {
  sut: SignUpController
  addAccountSpy: AddAccountSpy
  validationSpy: ValidationSpy
  authenticationSpy: AuthenticationSpy
}

const makeSut = (): SutTypes => {
  const authenticationSpy = new AuthenticationSpy()
  const addAccountSpy = new AddAccountSpy()
  const validationSpy = new ValidationSpy()
  const sut = new SignUpController(addAccountSpy, validationSpy, authenticationSpy)
  return { sut, addAccountSpy, validationSpy, authenticationSpy }
}
```

**✅ Boas Práticas de Teste:**
- **Nomenclatura Clara**: `.spec.ts` para unitários, `.test.ts` para integração
- **Factory Functions**: `makeSut()` para criar sistema sob teste
- **Mock Data**: Uso do Faker para dados realistas
- **Test Doubles**: Spies, Stubs, Mocks bem organizados
- **Estrutura AAA**: Arrange, Act, Assert

### Scripts de Teste
```json
{
  "scripts": {
    "test": "jest --passWithNoTests --runInBand --no-cache",
    "test:unit": "npm test -- --watch -c jest-unit-config.js",
    "test:integration": "npm test -- --watch -c jest-integration-config.js",
    "test:staged": "npm test -- --findRelatedTests",
    "test:ci": "npm test -- --coverage"
  }
}
```

## 🔧 Ferramentas e Automação

### Git Hooks com Husky
```json
// .husky/pre-commit
npx lint-staged

// .husky/pre-push  
npm run test:ci
```

### Lint-Staged Configuration
```json
// .lintstagedrc.json
{
  "*.ts": [
    "eslint . --fix",
    "npm run test:staged"
  ]
}
```

**✅ Boas Práticas:**
- **Pre-commit**: Lint e testes dos arquivos modificados
- **Pre-push**: Execução de todos os testes com coverage
- **Automação**: Previne commits/pushes com problemas

### Scripts NPM Organizados
```json
{
  "scripts": {
    // Desenvolvimento
    "start": "node dist/main/server.js",
    "debug": "nodemon -L --watch ./dist --inspect=0.0.0.0:9222 --nolazy ./dist/main/server.js",
    
    // Build
    "build": "rimraf dist && tsc -p tsconfig-build.json",
    "build:watch": "rimraf dist && tsc -p tsconfig-build.json -w",
    "postbuild": "copyfiles -u 1 public/**/* dist/static",
    
    // Docker
    "up": "npm run build && docker-compose up -d",
    "down": "docker-compose down",
    
    // Utilitários
    "check": "npm-check -s -u",
    "prepare": "husky install"
  }
}
```

## 💻 Padrões de Código

### Nomenclatura e Convenções
- **Interfaces**: PascalCase (`AddAccount`, `Controller`)
- **Classes**: PascalCase (`SignUpController`, `DbAddAccount`)
- **Arquivos**: kebab-case (`add-account-factory.ts`, `signup-controller.ts`)
- **Métodos**: camelCase (`handle`, `validate`)
- **Constantes**: UPPER_SNAKE_CASE quando apropriado

### Estrutura de Namespaces
```typescript
export interface AddAccount {
  add: (account: AddAccount.Params) => Promise<AddAccount.Result>
}

export namespace AddAccount {
  export type Params = {
    name: string
    email: string
    password: string
  }
  export type Result = boolean
}
```

### Error Handling
```typescript
async handle (request: SignUpController.Request): Promise<HttpResponse> {
  try {
    // Lógica principal
    return ok(result)
  } catch (error) {
    return serverError(error)
  }
}
```

### Dependency Injection Pattern
```typescript
// Constructor injection com readonly
constructor (
  private readonly addAccount: AddAccount,
  private readonly validation: Validation,
  private readonly authentication: Authentication
) {}
```

## 🐳 Containerização

### Docker Compose Structure
```yaml
version: "3"
services:
  mongo:
    container_name: mongo-container
    image: mongo:3
    restart: always
    volumes:
      - ./data:/data/db
    ports:
      - "27017:27017"
      
  api:
    container_name: api-container
    image: node:12
    working_dir: /usr/src/clean-node-api
    restart: always
    command: bash -c "npm install --only=prod && npm run debug"
    environment:
      - MONGO_URL=mongodb://mongo:27017/clean-node-api
    volumes:
      - ./dist/:/usr/src/clean-node-api/dist/
      - ./package.json:/usr/src/clean-node-api/package.json
    ports:
      - "5050:5050"
      - "9222:9222"
    links:
      - mongo
```

**✅ Boas Práticas Docker:**
- **Multi-stage**: Separação clara entre dev e prod
- **Volume Mapping**: Código e dados persistentes
- **Environment Variables**: Configuração flexível
- **Health Checks**: Monitoramento de containers
- **Restart Policies**: Resiliência automática

## 📖 Documentação

### README Estruturado
- **Badges**: Status de build, coverage, vulnerabilidades
- **Descrição Clara**: Propósito e objetivos
- **Tecnologias**: Lista completa de ferramentas
- **Arquitetura**: Princípios e patterns aplicados
- **APIs**: Links para documentação detalhada

### Requirements Documentation
```
requirements/
├── add-survey.md
├── login.md
├── load-surveys.md
├── save-survey-result.md
└── signup.md
```

**✅ Boas Práticas de Documentação:**
- **Requisitos Separados**: Um arquivo por funcionalidade
- **Formato Markdown**: Fácil leitura e manutenção
- **Swagger Integration**: API docs automáticas
- **Badges Informativos**: Status visual do projeto

## 🔄 CI/CD e Qualidade

### Travis CI Integration
```yaml
# .travis.yml
language: node_js
node_js:
  - 12
script:
  - npm run test:ci
```

### Coverage e Quality Gates
```json
{
  "scripts": {
    "test:ci": "npm test -- --coverage",
    "test:coveralls": "npm run test:ci && coveralls < coverage/lcov.info"
  }
}
```

### Dependencies Management
```json
{
  "engines": {
    "node": "16.x"
  },
  "_moduleAliases": {
    "@": "dist"
  }
}
```

**✅ Boas Práticas CI/CD:**
- **Node Version Lock**: Versão específica para consistência
- **Coverage Reports**: Coveralls integration
- **Quality Gates**: Testes obrigatórios antes merge
- **Automated Deployment**: Pipeline completo

## 🎯 Checklist para Novos Desenvolvedores

### ✅ Setup Inicial
- [ ] Node.js 16.x instalado
- [ ] MongoDB configurado
- [ ] Docker e Docker Compose instalados
- [ ] VSCode com extensões TypeScript e ESLint

### ✅ Desenvolvimento
- [ ] Seguir estrutura de camadas da Clean Architecture
- [ ] Implementar testes para cada nova funcionalidade
- [ ] Usar factories para Dependency Injection
- [ ] Aplicar princípios SOLID em todo código
- [ ] Seguir convenções de nomenclatura estabelecidas

### ✅ Antes do Commit
- [ ] ESLint sem erros
- [ ] Testes unitários passando
- [ ] Testes de integração passando
- [ ] Coverage mantido ou melhorado
- [ ] Documentação atualizada se necessário

### ✅ Code Review
- [ ] Arquitetura respeitada
- [ ] Padrões de projeto aplicados corretamente
- [ ] Código testável e testado
- [ ] Interfaces bem definidas
- [ ] Tratamento de erros adequado

## 🚀 Comandos Essenciais

```bash
# Desenvolvimento
npm run build:watch        # Build com watch mode
npm run test:unit          # Testes unitários com watch
npm run test:integration   # Testes integração com watch

# Produção
npm run build             # Build para produção
npm run up                # Subir containers
npm run down              # Parar containers

# Qualidade
npm run test:ci           # Testes com coverage
npm run check             # Verificar dependências
```

---

## 📚 Referências e Recursos

- **Clean Architecture**: Robert C. Martin
- **SOLID Principles**: Princípios fundamentais
- **TDD**: Test Driven Development
- **Design Patterns**: Gang of Four
- **TypeScript**: Documentação oficial
- **Jest**: Framework de testes

---

**💡 Lembre-se**: Este guia deve ser atualizado conforme o projeto evolui. Mantenha-o sempre sincronizado com as práticas implementadas no código.

**🎯 Objetivo**: Garantir qualidade, manutenibilidade e escalabilidade em todos os desenvolvimentos futuros.