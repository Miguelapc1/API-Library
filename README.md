# API Library Manager

Sistema interno para gerenciamento, documentação e validação rápida de APIs pessoais.

---

## Objetivo

O projeto tem como finalidade criar uma central única para:
* Armazenar APIs utilizadas
* Organizar endpoints
* Documentar comandos
* Testar funcionamento rapidamente
* Verificar status operacional
* Facilitar manutenção e reutilização

### 🚫 O sistema NÃO tem como foco:
* Monitoramento em tempo real
* Observabilidade enterprise
* Métricas avançadas
* Tracing distribuído

### 🎯 O foco é:
* Consulta operacional rápida + biblioteca técnica privada

---

## Tecnologias Recomendadas

| Camada | Tecnologia |
| :--- | :--- |
| **Frontend** | Next.js, React, TailwindCSS, shadcn/ui |
| **Backend** | Node.js, Fastify |
| **Banco de Dados** | PostgreSQL |
| **ORM** | Prisma |
| **Requests HTTP** | Axios |
| **Containerização** | Docker |

---

## Conceito Central

O sistema é baseado em três pilares:

1. **API:** Representa um serviço externo ou interno.
   * *Exemplos:* Stripe, OpenAI, GitHub, APIs internas.
2. **Endpoint:** Representa uma rota específica da API.
   * *Exemplos:* `GET /users`, `POST /login`, `DELETE /messages/:id`.
3. **Teste:** Representa uma execução rápida do endpoint.
   * *Objetivo:* Validar funcionamento, validar autenticação e validar disponibilidade.

---

## Estrutura Recomendada

```text
root/
│
├── apps/
│   ├── web/
│   └── api/
│
├── packages/
│   ├── ui/
│   ├── shared/
│   └── configs/
│
├── docker/
│
├── docs/
│
├── .env
├── docker-compose.yml
├── package.json
└── README.md