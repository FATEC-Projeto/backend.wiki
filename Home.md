# Wiki do Projeto: Workflow Fatec Backend

Este documento serve como um guia didático para os participantes do Hackathon que desejam interagir, modificar e expandir o **Workflow Fatec Backend**.

O objetivo principal é fornecer um ambiente de desenvolvimento funcional em minutos, permitindo que você se concentre na **inovação** e na **codificação**, e não na configuração.

## 1. Visão Geral do Projeto

O **Workflow Fatec Backend** é uma API robusta e de alto desempenho construída para gerenciar um sistema de tickets e fluxo de trabalho (workflow).

### 1.1. Tecnologias Principais

| Tecnologia | Função | Por que foi escolhida? |
| :--- | :--- | :--- |
| **Fastify** | Framework Web (Node.js) | Conhecido por sua alta performance e baixo overhead, ideal para APIs rápidas. |
| **Prisma** | ORM (Object-Relational Mapper) | Facilita a interação com o banco de dados de forma segura e tipada (TypeScript). |
| **TypeScript** | Linguagem de Programação | Adiciona tipagem estática, tornando o código mais robusto e fácil de manter. |
| **JWT** | Autenticação (JSON Web Tokens) | Padrão seguro e sem estado para gerenciar sessões de usuário. |
| **Docker/Docker Compose** | Contêineres | Garante que o ambiente de desenvolvimento seja idêntico para todos, eliminando problemas de "funciona na minha máquina". |

### 1.2. Estrutura de Módulos (Core)

A lógica de negócio está organizada em módulos dentro de `src/core/`. Cada módulo representa uma entidade ou funcionalidade principal do sistema:

*   `auth`: Lógica de autenticação, login e geração de tokens.
*   `users`: Gerenciamento de usuários.
*   `papeis` (Roles): Definição de papéis e permissões.
*   `setores` (Sectors): Gerenciamento de setores/departamentos.
*   `tickets`: Criação, visualização e gerenciamento de tickets.
*   `ticket-messages`: Mensagens e interações dentro de um ticket.

## 2. Configuração Rápida para o Hackathon (Recomendado)

A maneira mais rápida e garantida de rodar o projeto é usando **Docker Compose**.

### 2.1. Pré-requisitos

Você precisará ter instalado em sua máquina:

1.  **Docker**
2.  **Docker Compose** (geralmente já vem com o Docker Desktop)

### 2.2. Inicialização do Ambiente

1.  **Clone o Repositório** (ou use a pasta do projeto):
    ```bash
    git clone [URL_DO_SEU_REPOSITORIO]
    cd workflow-fatec-backend
    ```

2.  **Inicie o Banco de Dados e a API:**
    O arquivo `docker-compose.yml` irá subir o banco de dados (PostgreSQL) e a API backend.
    ```bash
    docker compose up -d
    ```

3.  **Aguarde a Inicialização:**
    Pode levar alguns segundos para o banco de dados e a API subirem. Você pode verificar os logs:
    ```bash
    docker compose logs -f backend
    ```
    Procure por uma mensagem indicando que o servidor Fastify está rodando.

4.  **Executar Migrações e Seed (Dados Iniciais):**
    É crucial aplicar o schema do banco de dados e popular com dados iniciais para testes.
    ```bash
    docker compose exec backend pnpm run prisma:push
    docker compose exec backend pnpm run seed
    ```

### 2.3. Acesso à Documentação da API (Swagger)

A API estará acessível em `http://localhost:3000`.

A documentação interativa (Swagger UI) estará disponível em:
`http://localhost:3000/docs`

Use esta interface para testar os endpoints e entender como a API funciona.

## 3. Configuração Manual (Para Desenvolvedores Avançados)

Se você preferir rodar o projeto diretamente em sua máquina (sem Docker), siga estes passos.

### 3.1. Pré-requisitos

1.  **Node.js** (versão 20+)
2.  **pnpm** (Gerenciador de pacotes: `npm install -g pnpm`)
3.  **Banco de Dados PostgreSQL** (ou outro suportado pelo Prisma) rodando localmente.

### 3.2. Passos de Configuração

1.  **Instalar Dependências:**
    ```bash
    pnpm install
    ```

2.  **Configurar Variáveis de Ambiente:**
    Crie um arquivo `.env` na raiz do projeto. Você **DEVE** configurar a variável `DATABASE_URL` para apontar para o seu banco de dados local.

    Exemplo de `.env`:
    ```
    # Exemplo para PostgreSQL local
    DATABASE_URL="postgresql://user:password@localhost:5432/workflow_db"
    PORT=3000
    # Outras variáveis de ambiente necessárias (JWT_SECRET, etc.)
    ```

3.  **Preparar o Banco de Dados:**
    ```bash
    pnpm run prisma:push # Aplica o schema
    pnpm run seed       # Popula com dados iniciais
    ```

4.  **Rodar em Modo Desenvolvimento:**
    ```bash
    pnpm run dev
    ```
    O servidor será iniciado e reiniciará automaticamente a cada alteração de código.

## 4. Desafios e Ideias para o Hackathon (Foco em Inovação)

Aqui estão sugestões de desafios que exigem a criação de novas funcionalidades e arquiteturas, ideais para um Hackathon:

### 4.1. Desafios de Backend e Inteligência Artificial

*   **Integração com LLM para Classificação Automática:** Implementar um serviço que utilize um Large Language Model (LLM) para analisar o texto de novos tickets e automaticamente sugerir ou aplicar:
    *   **Categoria/Tópico** do problema.
    *   **Prioridade** (Baixa, Média, Alta, Crítica).
    *   **Setor de Destino** mais apropriado.
*   **Sistema de SLA (Service Level Agreement):** Criar a lógica de negócio para monitorar o tempo de vida dos tickets. Isso inclui:
    *   Definir regras de SLA (ex: "Tickets de Prioridade Crítica devem ser respondidos em 1 hora").
    *   Implementar um sistema de **alerta** (via WebSocket ou log) para tickets que estão próximos de violar o SLA.
*   **API de Exportação de Dados e Relatórios:** Desenvolver um novo endpoint que permita a exportação de grandes volumes de dados de tickets, aplicando filtros complexos (por período, setor, status) e gerando um arquivo para download (ex: CSV ou PDF).

### 4.2. Desafios de Infraestrutura e DevOps

*   **Configurar CI/CD Completo:** Criar um pipeline de Integração Contínua/Entrega Contínua (CI/CD) que inclua:
    *   Execução de testes unitários e de integração (`pnpm run test`).
    *   Análise de qualidade de código (Linting).
    *   Build da imagem Docker e deploy automatizado (simulado ou real).
*   **Monitoramento e Observabilidade:** Integrar ferramentas de monitoramento e logs (como Prometheus/Grafana, Sentry ou ELK Stack) para acompanhar a saúde da API em tempo real, coletando métricas de performance e erros.

## 5. Estrutura de Arquivos Chave

Para quem for mergulhar no código, aqui estão os arquivos mais importantes:

| Arquivo/Diretório | Descrição |
| :--- | :--- |
| `src/server.ts` | Ponto de entrada da aplicação. Onde o Fastify é inicializado e os plugins/rotas são registrados. |
| `prisma/schema.prisma` | Onde o schema do banco de dados é definido (tabelas, campos, relações). **Ponto de partida para entender os dados.** |
| `prisma/seed.js` | Script para popular o banco de dados com dados iniciais (usuários, papéis, setores). |
| `src/core/*/` | Contém a lógica de negócio (Controllers, Services, Routes, Types) para cada módulo. |
| `src/lib/prisma.ts` | Instância do cliente Prisma, usada para interagir com o banco de dados. |
| `src/middlewares/` | Middlewares de autenticação e autorização (e.g., `requireAuth.ts`, `requireRole.ts`). |
| `src/plugins/` | Plugins do Fastify (e.g., `cors.ts`, `swagger.ts`). |
| `package.json` | Lista de dependências e scripts de execução (`dev`, `build`, `test`, `prisma:*`). |

---

**Dica Final:** Comece pelo `prisma/schema.prisma` para entender o modelo de dados, e depois vá para `src/core/tickets/tickets.routes.ts` para ver como as rotas são definidas.

**Boa sorte e bom Hackathon!**
