# Starsoft E-Commerce API

Uma API robusta para plataforma de e-commerce, construída com Nest.js e MongoDB, inspirada no projeto modern-ecommerce. Esta implementação foca em funcionalidades backend essenciais, com integração parcial ao Apache Kafka para processamento assíncrono de eventos. Inclui gerenciamento de produtos impulsionado por IA, autenticação segura e suporte a pagamentos, projetada para escalabilidade e manutenção.

## Descrição

O projeto enfatiza práticas de desenvolvimento sou júnior, incluindo código limpo, tipagem forte com TypeScript, documentação via Swagger e segurança robusta. A integração com Kafka é "mais ou menos" completa — implementada para cenários básicos de produção/consumo de mensagens, mas com potencial para expansão em cenários de alta carga.

### Funcionalidades Principais

- **Gerenciamento de Carrinho de Compras**: Persistência server-side para usuários autenticados e armazenamento local para guests.
- **Sistema de Avaliações e Classificações**: Permite que usuários avaliem produtos com suporte a moderação.
- **Busca Avançada de Produtos**: Com paginação, filtros e ordenação para uma experiência eficiente.
- **Gerenciamento de Contas e Histórico de Pedidos**: Usuários podem visualizar e gerenciar seus dados e histórico.
- **Autenticação Segura**: Utilizando JWT com tokens de acesso e refresh, além de controle de acesso baseado em papéis (Admin/User).
- **Processamento de Pagamentos**: Integração segura com PayPal e Stripe para transações em tempo real.

### Recursos Impulsionados por IA

- **Criador de Produtos com IA**: Geração automática de listagens de produtos usando Vercel AI SDK.
- **Geração de Imagens**: Integração com Replicate para criar imagens de produtos dinamicamente.
- **Interface de Chat Especialista**: Para recomendações e suporte ao desenvolvimento de produtos.
- **Recomendações Inteligentes**: Sugestões de produtos baseadas em IA para melhorar a experiência do usuário.

### Recursos Técnicos

- **Integração com Kafka**: Implementação inicial para messaging assíncrono, permitindo o envio de eventos como confirmações de pedidos e notificações. (Ex: Producers para eventos de criação de pedido e Consumers para processamento em background — expansível para microservices.)
- **Gerenciamento de Imagens**: Integração com Cloudinary para upload, armazenamento e otimização de mídias.
- **Atualizações em Tempo Real**: Suporte a WebSockets para notificações, complementado pelo Kafka para escalabilidade.
- **Documentação API**: Gerada automaticamente via Swagger para facilitar a integração e testes.

## Pilha Tecnológica 💻

### Backend

- Nest.js com TypeScript (framework principal para API escalável e modular).
- MongoDB com Mongoose (banco de dados NoSQL para flexibilidade em schemas de produtos e pedidos).
- JWT para Autenticação (com Argon2 para hashing de senhas).
- Swagger para Documentação de API.
- Apache Kafka (integração parcial via librarias como kafkajs para messaging assíncrono).
- Cloudinary para gerenciamento de mídias.
- OpenAI e Vercel AI SDK para funcionalidades de IA.
- Replicate para geração de imagens.

### DevOps & Ferramentas

- Arquitetura de Monorepo (para gerenciamento unificado de dependências).
- pnpm como gerenciador de pacotes (eficiente e rápido).
- Suporte a Docker (para containerização e deploy fácil).
- Integração com ferramentas de deploy como Railway (backend) e Vercel (se integrado a frontend).

## Pré-requisitos

- Node.js (versão 22 ou superior).
- pnpm (gerenciador de pacotes recomendado).
- Instância de MongoDB (recomendado via Docker para desenvolvimento local).
- Apache Kafka (instalado localmente ou via Docker; use `docker-compose` para setup rápido).

## Instalação e Configuração 🏃

### Clonando o Repositório

Clone o projeto e navegue até o diretório:

```bash
git clone https://github.com/gabrielalc23starsoft-ecommerce-api.git
cd starsoft-ecommerce-api
git remote remove origin  # Remova o remote original se necessário
```

### Instalando Dependências

Instale as dependências no root do projeto:

```bash
pnpm install
```

### Configurando Variáveis de Ambiente

Crie arquivos `.env` no diretório do server (apps/server) com as seguintes variáveis. Use valores apropriados para seu ambiente:

#### Variáveis para o Server

```
ALLOWED_ORIGINS=http://localhost:3000  # Origens permitidas para CORS
PORT=3001  # Porta do backend
JWT_SECRET=seu-secret-jwt  # Chave secreta para JWT
JWT_ACCESS_SECRET=seu-access-secret
JWT_REFRESH_SECRET=seu-refresh-secret
CLOUDINARY_CLOUD_NAME=seu-cloud-name
CLOUDINARY_API_KEY=seu-api-key
CLOUDINARY_API_SECRET=seu-api-secret
MONGODB_URI=mongodb://localhost:27017/starsoft-ecommerce  
MONGO_USERNAME=seu-username
MONGO_PASSWORD=seu-password
REPLICATE_API_TOKEN=seu-replicate-token
OPENAI_API_KEY=seu-openai-key
KAFKA_BROKER=localhost:9092  # Endereço do broker Kafka
KAFKA_CLIENT_ID=starsoft-api  # ID do client Kafka
```

Adicione mais variáveis conforme necessário para integrações específicas.

### Configurando Kafka

Para a integração com Kafka:

1. Instale Kafka localmente ou use Docker:
   ```bash
   docker run -d -p 2181:2181 -p 9092:9092 --name kafka --env ADVERTISED_HOST=localhost --env ADVERTISED_PORT=9092 spotify/kafka
   ```
2. Crie tópicos necessários (ex: `pedidos-criados`):
   ```bash
   kafka-topics.sh --create --topic pedidos-criados --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
   ```
3. No código, producers e consumers estão configurados em módulos dedicados (ex: `kafka.module.ts`).

## Executando o Projeto 🖥️

Inicie o server:

```bash
pnpm start:server
```

A API estará disponível em `http://localhost:3001`. Acesse a documentação Swagger em `http://localhost:3001/api`.

Para modo de desenvolvimento com hot-reload:

```bash
pnpm start:server:dev
```

Se integrar com um frontend, configure o `NEXT_PUBLIC_API_URL` apontando para esta API.

## Testes e Qualidade

- **Testes Unitários e E2E**: Use Jest para rodar testes:
  ```bash
  pnpm test:server
  ```
- **Linting e Formatação**: Mantenha o código limpo com:
  ```bash
  pnpm lint:server
  pnpm format:server
  ```

## Contribuições e Próximos Passos

Contribuições são bem-vindas! Abra issues para bugs ou sugestões. Para pull requests, siga o padrão de commits convencionais.

Próximos passos potenciais:
- Expansão da integração com Kafka para cenários distribuídos.
- Adição de caching com Redis.
- Suporte a múltiplos idiomas e internacionalização.

## Notas do Desenvolvedor

Como desenvolvedor júnior, apresento esta API como uma demonstração prática de minhas habilidades. O projeto foi desenvolvido com foco em boas práticas, como modularidade, segurança e performance, inspirado em soluções comprovadas como o modern-ecommerce.

Peço desculpas por a implementação não estar tão refinada ou completa quanto eu gostaria. Devido à minha rotina com emprego em período integral, atendimento a clientes e faculdade — que demandam grande parte do meu tempo — não consegui dedicar as horas adicionais necessárias para aprofundar pontos como testes, otimizações avançadas no Kafka e uma documentação mais detalhada.

Ainda assim, tenho plena confiança na minha capacidade de entregar soluções de alta qualidade, inovadoras e eficientes em um ambiente profissional dedicado. Gostaria de ter a oportunidade de demonstrar isso na Starsoft, contribuindo com projetos mais complexos e colaborando com a equipe para alcançar resultados excepcionais.

Permaneço à disposição para discutir melhorias ou realizar ajustes conforme necessário.

# starsoft-backend-ecommerce
# starsoft-backend-ecommerce
# starsoft-backend-ecommerce
