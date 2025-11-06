# Documentação da API (API Reference)

A documentação completa e interativa da nossa API é gerada automaticamente através do Swagger e pode ser acessada no endpoint `/docs` quando o servidor está em execução.

**URL da Documentação Swagger:** [http://localhost:3333/docs](http://localhost:3333/docs )

Recomendamos fortemente o uso da interface do Swagger para explorar e testar os endpoints em tempo real.

## Padrões da API

Para manter a consistência, nossa API segue alguns padrões:

- **Formato de Dados:** Todas as requisições e respostas utilizam o formato `application/json`.
- **Autenticação:** Endpoints protegidos exigem um token JWT, que deve ser enviado no cabeçalho `Authorization` como `Bearer <token>`.
- **Respostas de Erro:** Erros são retornados com códigos de status HTTP apropriados e um corpo de resposta em JSON contendo uma mensagem descritiva.

## Exemplo de Documentação de Endpoint

Abaixo está um exemplo de como um endpoint pode ser documentado manualmente, caso necessário.

---

### **Criar um Novo Usuário**

Cria um novo registro de usuário no sistema.

- **Método:** `POST`
- **Endpoint:** `/users`
- **Autenticação:** Não requerida.

#### Corpo da Requisição (Request Body)

| Campo       | Tipo     | Descrição                  | Obrigatório |
|-------------|----------|----------------------------|-------------|
| `name`      | `string` | Nome completo do usuário.  | Sim         |
| `email`     | `string` | Endereço de e-mail único.  | Sim         |
| `password`  | `string` | Senha com no mínimo 8 caracteres. | Sim         |

**Exemplo de `body`:**
```json
{
  "name": "João da Silva",
  "email": "joao.silva@example.com",
  "password": "password123"
}
