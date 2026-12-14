# StackLab

Aplicação full-stack para cadastro e organização de clientes, endereços de e-mail e categorias.

> **Status:** projeto em desenvolvimento ativo. Algumas funcionalidades descritas neste README fazem parte da evolução planejada e ainda não estão implementadas.

O StackLab nasceu como uma aplicação demonstrativa de gerenciamento de clientes utilizando Spring Boot e Angular. A proposta é transformá-lo em um laboratório de tecnologias full-stack e uma plataforma de relacionamento com clientes, permitindo a evolução gradual de funcionalidades, arquitetura e práticas de engenharia de software.

O projeto demonstra a integração entre uma API REST desenvolvida com Spring Boot e uma interface web desenvolvida com Angular.

## Funcionalidades

### Implementadas atualmente

- Cadastro, consulta, edição e remoção de clientes
- Gerenciamento de e-mails associados a clientes
- Organização dos e-mails por categorias
- Pesquisa e ordenação de registros
- Seleção das colunas exibidas na tabela
- Paginação dos resultados
- Confirmação antes da remoção de registros

### Planejadas

- Autenticação e autorização com Spring Security
- Perfis, permissões e usuários por organização
- Empresas, contatos, endereços e dados cadastrais completos
- Tags, status e histórico de alterações
- Pipeline de oportunidades e acompanhamento de vendas
- Atividades, tarefas, lembretes e registro de reuniões
- Dashboard com indicadores e métricas comerciais
- Templates e envio assíncrono de e-mails
- Notificações e integrações externas
- Exportação de dados e filtros avançados

## Tecnologias

### Front-end

- Angular 10
- Angular Material
- Angular CDK
- RxJS
- SCSS

### Back-end

- Java 8
- Spring Boot 2.4
- Spring Web
- Spring Data JPA
- Hibernate
- Maven

### Banco de dados

- MySQL

## Estrutura do projeto

```text
StackLab/
├── customer/                 # Aplicação Angular
├── customer-api/
│   └── customers/            # API REST com Spring Boot
└── images/                   # Capturas da interface
```

## Pré-requisitos

Antes de executar o projeto, instale:

- Java 8 ou superior
- Maven 3
- Node.js e npm
- Angular CLI 10
- MySQL

## Executando o projeto

### 1. Configurar o banco de dados

Crie o banco de dados utilizado pela aplicação:

```sql
CREATE DATABASE `customer-hibernate`;
```

Em seguida, configure as credenciais em:

```text
customer-api/customers/src/main/resources/application.properties
```

```properties
spring.datasource.url=jdbc:mysql://localhost/customer-hibernate
spring.datasource.username=SEU_USUARIO
spring.datasource.password=SUA_SENHA
```

O projeto utiliza `spring.jpa.hibernate.ddl-auto=update`, portanto o Hibernate poderá criar ou atualizar as tabelas automaticamente.

### 2. Executar a API

```bash
cd customer-api/customers
./mvnw spring-boot:run
```

No Windows, caso a opção acima não esteja disponível no terminal, use:

```powershell
cd customer-api\customers
.\mvnw.cmd spring-boot:run
```

A API estará disponível em `http://localhost:8080`.

### 3. Executar o front-end

Em outro terminal:

```bash
cd customer
npm install
npm start
```

A aplicação web estará disponível em `http://localhost:4200`.

> Verifique a configuração de `environment.ts` caso a porta da API seja diferente de `8080`.

## API REST

| Recurso | Endpoints |
| --- | --- |
| Clientes | `/customer` |
| E-mails | `/email` |
| Categorias de e-mail | `/email-category` |
| Usuário | `/user` |

Os recursos de clientes, e-mails e categorias oferecem operações de criação, consulta, atualização e remoção. O recurso de e-mails também permite buscar registros pelo identificador do cliente.

## Interface

<p align="center">
  <img src="images/image0.png" width="800" alt="Tela principal do projeto" />
</p>

<p align="center">
  <img src="images/image1.png" width="800" alt="Cadastro de cliente" />
</p>

<p align="center">
  <img src="images/image2.png" width="800" alt="Gerenciamento de registros" />
</p>

<p align="center">
  <img src="images/image3.png" width="800" alt="Visualização da interface" />
</p>

<p align="center">
  <img src="images/image4.png" width="800" alt="Funcionalidades da aplicação" />
</p>

## Evolução planejada

O projeto será desenvolvido em etapas, começando pela consolidação do produto atual e evoluindo para uma arquitetura mais completa e preparada para operação.

### Fase 1 — Fundação técnica

- Atualizar Java, Spring Boot e Angular
- Migrar o banco de dados para PostgreSQL
- Implementar validação e tratamento global de erros
- Adicionar testes unitários e de integração
- Documentar a API com OpenAPI/Swagger
- Criar migrações de banco com Flyway ou Liquibase
- Adicionar Docker e Docker Compose

### Fase 2 — Gestão de pessoas e organização

- Empresas e contatos associados
- Endereços, telefones e dados comerciais
- Tags e status personalizáveis
- Usuários, equipes e organizações
- Autenticação e controle de permissões
- Histórico de alterações

### Fase 3 — Relacionamento comercial

- Pipeline de oportunidades
- Etapas e responsáveis pelas negociações
- Valores, previsões e conversão de vendas
- Tarefas, lembretes e atividades
- Registro de ligações, reuniões e anotações
- Dashboard com indicadores comerciais

### Fase 4 — Comunicação e integração

- Templates de e-mail
- Segmentação de clientes
- Disparo assíncrono de mensagens
- Integrações com provedores externos
- Busca avançada e exportação de dados
- Cache com Redis

### Fase 5 — Operação e escalabilidade

- Mensageria com RabbitMQ ou Kafka
- Logs estruturados e rastreamento
- Métricas e observabilidade
- Pipelines de CI/CD
- Deploy em ambiente de nuvem ou contêiner
- Múltiplas organizações e isolamento de dados

> As etapas acima representam o roteiro do projeto. Tecnologias podem ser substituídas conforme o aprendizado e as necessidades de cada fase.

## Direção da arquitetura

A primeira evolução continuará sendo um monólito bem dividido, facilitando o desenvolvimento e a manutenção. Quando houver necessidade real, módulos poderão ser separados em serviços independentes.

```text
Angular
  │
  └── REST API
      ├── Identidade e autorização
      ├── Clientes e contatos
      ├── Vendas e oportunidades
      ├── Atividades e tarefas
      ├── Relatórios
      └── Notificações
          │
          ├── PostgreSQL
          ├── Redis
          └── Mensageria
```

## Melhorias do front-end

- Migração para uma versão moderna do Angular
- Componentes reutilizáveis
- Layout responsivo
- Tema claro e escuro
- Internacionalização
- Feedback visual para carregamento e erros
- Gerenciamento de estado, quando necessário
- Storybook para demonstração de componentes

## Licença

Este projeto é distribuído para fins educacionais e demonstrativos.
