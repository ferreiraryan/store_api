# Store API

API REST assíncrona para gerenciamento de produtos construída com **FastAPI**, **MongoDB** e **TDD (Test-Driven Development)**, estruturada em camadas desacopladas (controllers, usecases, schemas, models e camada de acesso a dados).

## Stack e Arquitetura

- **Linguagem e Runtime**: Python 3.12+ gerenciado via **Poetry** (`pyproject.toml`).
- **Framework Web**: FastAPI + Uvicorn (ASGI).
- **Validação e Configuração**: Pydantic v2 e `pydantic-settings` (carregamento via `.env`).
- **Banco de Dados**: MongoDB com driver assíncrono **Motor** e ambiente local via Docker Compose.
- **Testes e Qualidade**: Pytest, `pytest-asyncio`, HTTPX (testes de integração dos endpoints) e `pre-commit`.

### Endpoints Principais (`/products`)
- `POST /products/` — cria um novo produto (`201 Created`).
- `GET /products/` — lista produtos com filtro opcional por faixa de preço (`min_price` e `max_price`).
- `GET /products/{id}` — busca um produto por UUID (`404` quando não encontrado).
- `PATCH /products/{id}` — atualização parcial de um produto.
- `DELETE /products/{id}` — remove um produto por UUID (`204 No Content`).

## Estrutura de Pastas

```text
store_api/
├── store/
│   ├── controllers/        # Rotas HTTP FastAPI (product.py)
│   ├── core/               # Configurações (Settings) e exceções de domínio
│   ├── db/                 # Conexão assíncrona com MongoDB (Motor)
│   ├── models/             # Modelos de persistência
│   ├── schemas/            # Contratos Pydantic (ProductIn, ProductOut, ProductUpdate)
│   ├── usecases/           # Regras de negócio e operações CRUD
│   ├── main.py             # Instância FastAPI e registro de rotas
│   └── routers.py          # Agregador de routers (/products)
├── tests/
│   ├── controllers/        # Testes de integração HTTP
│   ├── schemas/            # Testes de validação Pydantic
│   ├── usecases/           # Testes das regras de negócio
│   ├── conftest.py         # Fixtures assíncronas e cliente de testes
│   └── factories.py        # Geradores de dados de teste
├── docker-compose.yml      # Container MongoDB local
├── Makefile                # Atalhos de execução e testes
└── pyproject.toml          # Dependências Poetry e configuração do Pytest
```

## Como Executar Localmente

### Pré-requisitos
- Python 3.12+
- Poetry
- Docker e Docker Compose

### Passos

1. Instale as dependências:
```bash
poetry install
```

2. Suba o banco MongoDB com Docker Compose:
```bash
docker compose up -d
```

3. Crie um arquivo `.env` na raiz do projeto com a URL do banco (baseado em `.env.test`):
```env
DATABASE_URL="mongodb://localhost:27017/store"
```

4. Inicie o servidor de desenvolvimento:
```bash
poetry run make run
# ou diretamente:
poetry run uvicorn store.main:app --reload
```

A documentação interativa ficará disponível em `http://localhost:8000/docs`.

### Executando os Testes

```bash
# Rodar toda a suíte
make test

# Rodar testes filtrando por nome
make test-matching K=test_product
```
