# Home Care System - Backend

> Sistema de gerenciamento para serviços de atendimento domiciliar (Home Care), fornecendo uma API RESTful para gestão de profissionais, pacientes, planos de saúde e frequências.

## 📋 Índice

- [Sobre o Projeto](#sobre-o-projeto)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Configuração](#configuração)
- [Como Executar](#como-executar)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Endpoints da API](#endpoints-da-api)
- [Scripts Disponíveis](#scripts-disponíveis)
- [Licença](#licença)

## 🏥 Sobre o Projeto

O **Home Care System Backend** é uma API desenvolvida para gerenciar serviços de atendimento domiciliar, permitindo o cadastro e controle de:

- **Profissionais de saúde** - Gerenciamento de dados cadastrais, conselhos profissionais, contas bancárias e regiões de atendimento
- **Pacientes** - Registro de informações pessoais, endereços e dados de contato
- **Planos de saúde** - Cadastro e gestão de convênios médicos
- **Frequências** - Controle de atendimentos e agendamentos

O sistema foi desenvolvido seguindo boas práticas de arquitetura de software, utilizando padrões MVC e princípios de Clean Code.

## 🚀 Tecnologias Utilizadas

### Core
- **[Node.js](https://nodejs.org/)** (v18.x) - Runtime JavaScript
- **[TypeScript](https://www.typescriptlang.org/)** (v4.7.4) - Superset JavaScript com tipagem estática
- **[Express](https://expressjs.com/)** (v4.18.1) - Framework web minimalista

### Banco de Dados
- **[MongoDB](https://www.mongodb.com/)** - Banco de dados NoSQL
- **[Mongoose](https://mongoosejs.com/)** (v6.4.3) - ODM para MongoDB
- **[TypeORM](https://typeorm.io/)** (v0.3.9) - ORM com suporte a TypeScript
- **[Knex.js](http://knexjs.org/)** (v2.2.0) - Query builder SQL

### Utilitários
- **[CORS](https://www.npmjs.com/package/cors)** - Middleware para habilitar CORS
- **[dotenv](https://www.npmjs.com/package/dotenv)** - Gerenciamento de variáveis de ambiente
- **[UUID](https://www.npmjs.com/package/uuid)** - Geração de identificadores únicos
- **[ts-node-dev](https://www.npmjs.com/package/ts-node-dev)** - Desenvolvimento com hot reload

## ✅ Pré-requisitos

Antes de começar, certifique-se de ter instalado em sua máquina:

- **Node.js** versão 18.x ou superior
- **NPM** versão 8.x ou superior
- **MongoDB** (local ou Atlas)
- **Git** para controle de versão

## 📦 Instalação

1. Clone o repositório:
```bash
git clone https://github.com/IGBxDev/homecaresystem-backend.git
cd homecaresystem-backend
```

2. Instale as dependências:
```bash
npm install
```

## ⚙️ Configuração

### Variáveis de Ambiente

Crie um arquivo `.env` na raiz do projeto baseado no arquivo `.env.local`:

```env
DB_USER=seu_usuario_mongodb
DB_PASSWORD=sua_senha
DB_DATABASE=nome_do_banco
DB_SERVER=@seu-cluster.mongodb.net
```

### Ambientes Disponíveis

O projeto possui três arquivos de configuração de ambiente:
- `.env.local` - Desenvolvimento local
- `.env.dev` - Ambiente de desenvolvimento
- `.env.prod` - Ambiente de produção

## 🎮 Como Executar

### Modo Desenvolvimento (com hot reload)
```bash
npm run dev
```

### Modo Produção
```bash
npm start
```

A API estará disponível em `http://localhost:3003`

## 📁 Estrutura do Projeto

```
homecaresystem-backend/
├── src/
│   ├── business/          # Regras de negócio
│   ├── config/            # Configurações da aplicação
│   │   └── constants/     # Constantes do sistema
│   ├── controller/        # Controllers da API
│   │   ├── FrequencyController.ts
│   │   ├── HealthInsuranceController.ts
│   │   ├── PatientController.ts
│   │   └── ProfessionalController.ts
│   ├── data/              # Camada de acesso a dados
│   │   ├── Repositories/  # Repositórios de dados
│   │   └── Schemas/       # Schemas do MongoDB
│   ├── enum/              # Enumeradores
│   │   ├── Account.ts
│   │   ├── postTypes.ts
│   │   └── Region.ts
│   ├── Error/             # Classes de erro customizadas
│   │   ├── CustomError.ts
│   │   └── InvalidRequest.ts
│   ├── interfaces/        # Interfaces TypeScript
│   │   ├── IFrequencyInputDTO.ts
│   │   ├── IHealthInsuranceInputDTO.ts
│   │   ├── IPatientInputDTO.ts
│   │   └── IProfessionalInputDTO.ts
│   ├── model/             # Modelos de dados
│   │   ├── interfaces/    # Interfaces dos models
│   │   ├── AccountModel.ts
│   │   ├── Address.ts
│   │   ├── PatientModel.ts
│   │   └── ProfessionalModel.ts
│   ├── routers/           # Definição de rotas
│   │   ├── FrequencyRoute.ts
│   │   ├── HealthIncuranceRoute.ts
│   │   ├── PatientRoute.ts
│   │   └── ProfessionalRoute.ts
│   ├── Services/          # Serviços auxiliares
│   │   └── generateId.ts
│   ├── types/             # Tipos TypeScript
│   ├── app.ts             # Configuração do Express
│   ├── migrations.ts      # Migrações de banco
│   └── server.ts          # Ponto de entrada da aplicação
├── build/                 # Código compilado (gerado)
├── .env.local             # Variáveis de ambiente local
├── .env.dev               # Variáveis de ambiente dev
├── .env.prod              # Variáveis de ambiente prod
├── package.json           # Dependências do projeto
├── tsconfig.json          # Configuração do TypeScript
├── babel.config.js        # Configuração do Babel
├── request.rest           # Exemplos de requisições HTTP
├── Procfile               # Configuração para deploy (Heroku)
└── README.md              # Este arquivo
```

## 🔌 Endpoints da API

Base URL: `http://localhost:3003`

### 👨‍⚕️ Profissionais (`/professional`)

#### Criar Profissional
```http
POST /professional/create
Content-Type: application/json

{
  "nameComplete": "Nome Completo",
  "cellphone": "(11) 98286-3916",
  "cpf": "000.000.000-00",
  "email": "email@example.com",
  "numeroConselho": "000000010082022",
  "regiao": "Norte",
  "contaBancaria": [{
    "tipo": "Conta corrente",
    "numeroConta": "0000000-0",
    "agencia": "0000",
    "banco": "Nome do Banco",
    "codigoBanco": "000"
  }],
  "endereco": [{
    "cep": "00000000",
    "bairro": "Nome do Bairro",
    "numero": "00",
    "cidade": "Nome da Cidade",
    "estado": "UF",
    "complemento": "Complemento"
  }]
}
```

#### Listar Todos os Profissionais
```http
GET /professional/findAll
```

#### Deletar Profissional
```http
DELETE /professional/findByIdAndDelete
Content-Type: application/json

{
  "professionalDelete": ["id_do_profissional"]
}
```

### 🏥 Pacientes (`/patient`)

#### Criar Paciente
```http
POST /patient/create
Content-Type: application/json

{
  "nameComplete": "Nome Completo",
  "cellphone": "(11) 98286-3916",
  "email": "email@example.com",
  "address": [{
    "cep": "00000000",
    "bairro": "Nome do Bairro",
    "numero": "00",
    "cidade": "Nome da Cidade",
    "estado": "UF",
    "uf": "UF",
    "endereco": "Nome da Rua",
    "complemento": "Complemento"
  }],
  "information": "Informações adicionais"
}
```

#### Listar Todos os Pacientes
```http
GET /patient/findAll
```

#### Deletar Paciente
```http
DELETE /patient/findByIdAndDelete
Content-Type: application/json

{
  "patientDelete": ["id_do_paciente"]
}
```

### 🏢 Planos de Saúde (`/healthIncurance`)

#### Criar Plano de Saúde
```http
POST /healthIncurance/create
Content-Type: application/json
```

#### Listar Todos os Planos
```http
GET /healthIncurance/findAll
```

### 📅 Frequências (`/frequency`)

#### Criar Frequência
```http
POST /frequency/create
Content-Type: application/json
```

#### Listar Todas as Frequências
```http
GET /frequency/findAll
```

## 📜 Scripts Disponíveis

| Script | Descrição |
|--------|-----------|
| `npm start` | Executa a aplicação em modo produção (código compilado) |
| `npm run dev` | Inicia o servidor em modo desenvolvimento com hot reload |
| `npm run postinstall` | Compila o código TypeScript para JavaScript (executado automaticamente após instalação) |

## 📄 Licença

Este projeto está sob a licença ISC. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

**Desenvolvido para gerenciamento eficiente de serviços de Home Care**

Para reportar problemas ou sugerir melhorias, acesse: https://github.com/IGBxDev/homecaresystem-backend/issues
