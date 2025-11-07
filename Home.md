# 🧠 Wiki do Projeto: Workflow Fatec Backend

Este documento serve como um guia didático para os participantes do Hackathon que desejam interagir, modificar e expandir o **Workflow Fatec Backend**.

O objetivo principal é fornecer um ambiente de desenvolvimento funcional em minutos, permitindo que você se concentre na **inovação** e na **codificação**, e não na configuração.

---

## 1. Visão Geral do Projeto

O **Workflow Fatec Backend** é uma API robusta e de alto desempenho construída para gerenciar um sistema de tickets e fluxo de trabalho (workflow).

### 1.1. Tecnologias Principais

| Tecnologia | Função | Por que foi escolhida? |
|-------------|--------|------------------------|
| **Fastify** | Framework Web (Node.js) | Alta performance e baixo overhead. |
| **Prisma** | ORM (Object-Relational Mapper) | Facilita o acesso seguro e tipado ao banco de dados. |
| **TypeScript** | Linguagem tipada | Torna o código mais robusto e fácil de manter. |
| **JWT** | Autenticação | Padrão seguro e sem estado para gerenciar sessões. |
| **Docker/Docker Compose** | Contêineres | Garante ambiente idêntico para todos os desenvolvedores. |

### 1.2. Estrutura de Módulos (Core)

Os módulos principais estão em `src/core/`:

- `auth`: Lógica de autenticação e geração de tokens.  
- `users`: Gerenciamento de usuários.  
- `papeis` (Roles): Controle de papéis e permissões.  
- `setores`: Gerenciamento de setores/departamentos.  
- `tickets`: Criação e gerenciamento de tickets.  
- `ticket-messages`: Mensagens e interações dentro de um ticket.  

---

## 2. Configuração Rápida para o Hackathon

A forma mais rápida de rodar o projeto é com **Docker Compose**.

### 2.1. Pré-requisitos

- **Docker**  
- **Docker Compose** (geralmente incluso no Docker Desktop)

### 2.2. Inicialização do Ambiente

1. Clone o repositório:  
   ```bash
   git clone [URL_DO_SEU_REPOSITORIO]
   cd workflow-fatec-backend
   ```

2. Inicie os contêineres (banco + backend):  
   ```bash
   docker compose up -d
   ```

3. Verifique os logs:  
   ```bash
   docker compose logs -f backend
   ```

4. Aplique migrações e seed:  
   ```bash
   docker compose exec backend pnpm run prisma:push
   docker compose exec backend pnpm run seed
   ```

Acesse a API em `http://localhost:3000` e a documentação Swagger em `http://localhost:3000/docs`.

---

## 3. Configuração Manual

Para quem preferir rodar sem Docker:

### 3.1. Pré-requisitos

- Node.js 20+  
- pnpm  
- PostgreSQL rodando localmente  

### 3.2. Passos

1. Instalar dependências:  
   ```bash
   pnpm install
   ```

2. Criar arquivo `.env`:  
   ```bash
   DATABASE_URL="postgresql://user:password@localhost:5432/workflow_db"
   PORT=3000
   JWT_SECRET="seusegredoaqui"
   ```

3. Rodar migrações e seed:  
   ```bash
   pnpm run prisma:push
   pnpm run seed
   ```

4. Executar o servidor:  
   ```bash
   pnpm run dev
   ```

---

## 4. Desafios e Ideias para o Hackathon

### 4.1. Inteligência Artificial e Automação

- **Classificação Automática de Tickets com LLMs**  
  Usa IA para sugerir setor, prioridade e categoria.  

- **Sistema de SLA Inteligente**  
  Monitora prazos, envia alertas e escalona tickets automaticamente.  

- **API de Relatórios Avançados**  
  Permite exportar dados filtrados (por setor, status, data) em CSV ou PDF.  

### 4.2. DevOps e Observabilidade

- **Pipeline CI/CD Completo**  
  Testes, lint, build e deploy automatizado.  

- **Monitoramento em Tempo Real**  
  Com Prometheus/Grafana, Sentry ou ELK Stack.  

---

## 5. Estrutura de Arquivos Chave

| Caminho | Descrição |
|----------|------------|
| `src/server.ts` | Ponto de entrada da aplicação. |
| `prisma/schema.prisma` | Modelo do banco de dados. |
| `prisma/seed.js` | Script para dados iniciais. |
| `src/core/*/` | Lógica de negócio por módulo. |
| `src/lib/prisma.ts` | Cliente Prisma. |
| `src/middlewares/` | Autenticação e autorização. |
| `src/plugins/` | Plugins Fastify (CORS, Swagger). |
| `package.json` | Scripts e dependências. |

---

## 6. 🚀 Ideias Avançadas para o Backend

### 6.1. IA e Machine Learning

#### Sistema de Classificação Multi-Modal
- Integração com OpenAI/Claude API (texto)
- OCR com Tesseract (imagens)
- Similaridade com embeddings
- Score de confiança para cada sugestão

#### Motor de Respostas Automáticas Contextual
- RAG (Retrieval-Augmented Generation)
- Templates dinâmicos
- Sistema de aprovação dupla

#### Predição de Carga e Alocação Inteligente
- Previsão de volume de tickets
- Detecção de padrões sazonais
- Sugestão de alocação de equipe

### 6.2. Arquitetura de Microsserviços

#### Event-Driven com Message Queue (Kafka/RabbitMQ)
- Publicação de eventos como `ticket.created`, `sla.warning`  
- Processamento assíncrono de emails, métricas e notificações  

#### CQRS (Command Query Responsibility Segregation)
- Separação de leitura/escrita  
- Cache Redis e views materializadas  

### 6.3. Performance e Escalabilidade

#### Multi-Layer Cache
- Cache em memória + Redis + CDN  
- Invalidação adaptativa  

#### Database Sharding e Read Replicas
- Balanceamento automático entre réplicas  
- Sharding por setor  

### 6.4. Segurança Avançada

#### Auditoria com Blockchain
- Logs imutáveis encadeados por hash  
- Verificação de integridade de histórico  

#### Rate Limiting Adaptativo com ML
- Detecta padrões anômalos  
- Bloqueio dinâmico de endpoints suspeitos  

### 6.5. Analytics e BI

#### ETL Pipeline para Data Warehouse
- Extração de dados (tickets, usuários, logs)
- Agregação e carga incremental

#### Real-time Analytics com Stream Processing
- Kafka + ClickHouse para análises em tempo real
- Alertas de SLA e desempenho

### 6.6. DevOps e Infraestrutura

#### Health Checks Avançados
- Verificação de banco, Redis, fila e APIs externas  
- Modo degradado automático  

#### Blue-Green Deployment com Feature Flags
- Rollouts graduais e rollback instantâneo

### 6.7. Funcionalidades Acadêmicas (Fatec)

#### Integração com Sistema SIGA
- Sincronização de alunos e cursos  
- Validação automática de matrícula  

#### Contexto Acadêmico em Tickets
- Enriquecimento de dados do aluno  
- Geração de insights sobre demandas por curso/semestre  

---

## 7. 📊 Métricas de Sucesso

- **Performance:** < 100ms (P95)  
- **Escalabilidade:** 1000+ requisições/segundo  
- **Confiabilidade:** 99.9% uptime  
- **Segurança:** Zero vulnerabilidades críticas  
- **Inovação:** Features únicas com impacto real  

---

## 8. 🎯 Próximos Passos

1. Escolha 2–3 features avançadas complementares.  
2. Crie um **POC funcional**.  
3. Documente arquitetura e impacto.  
4. Prepare uma **demo interativa**.  
5. Apresente métricas e resultados.

**Boa sorte e bom Hackathon! 💻🔥**
