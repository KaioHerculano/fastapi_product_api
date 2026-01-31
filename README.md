# Products API

Uma API RESTful robusta e assíncrona para gerenciamento de produtos, desenvolvida com **FastAPI** e **SQLAlchemy**.

## 🚀 Tecnologias Utilizadas

*   **[Python 3.13+](https://www.python.org/)**
*   **[FastAPI](https://fastapi.tiangolo.com/)**: Framework web moderno e de alta performance.
*   **[SQLAlchemy](https://www.sqlalchemy.org/)**: ORM para interação com o banco de dados (modo assíncrono).
*   **[Alembic](https://alembic.sqlalchemy.org/)**: Ferramenta para migração de banco de dados.
*   **[Pydantic](https://docs.pydantic.dev/)**: Validação de dados e serialização.
*   **[Poetry](https://python-poetry.org/)**: Gerenciamento de dependências e empacotamento.

## 📋 Funcionalidades

*   **CRUD de Produtos**: Criação, Leitura, Atualização e Remoção de produtos.
*   **Verificação de Saúde**: Endpoint `/health_check` para monitoramento.
*   **Banco de Dados Assíncrono**: Utiliza `AsyncSession` do SQLAlchemy para alta performance.
*   **Migrações Automáticas**: Gerenciamento de schema do banco de dados via Alembic.
*   **Documentação Automática**: Swagger UI e ReDoc integrados.

## 🛠️ Pré-requisitos

*   Python 3.13 ou superior
*   Poetry instalado

## 🔧 Instalação e Configuração

1.  **Clone o repositório:**

    ```bash
    git clone https://github.com/seu-usuario/products-api.git
    cd products-api
    ```

2.  **Instale as dependências:**

    ```bash
    poetry install
    ```

3.  **Configuração do Ambiente:**

    Crie um arquivo `.env` na raiz do projeto com as variáveis de ambiente necessárias. Exemplo:

    ```env
    DATABASE_URL=sqlite+aiosqlite:///./database.db
    # Para PostgreSQL:
    # DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/dbname
    ```

4.  **Execute as Migrações do Banco de Dados:**

    Para criar as tabelas no banco de dados:

    ```bash
    poetry run alembic upgrade head
    ```

## ▶️ Executando a Aplicação

Para iniciar o servidor de desenvolvimento:

```bash
poetry run fastapi dev products_api/app.py
```

Ou utilizando o Uvicorn diretamente:

```bash
poetry run uvicorn products_api.app:app --reload
```

A API estará acessível em `http://127.0.0.1:8000`.

## 📚 Documentação da API

O FastAPI gera documentação interativa automaticamente. Com a aplicação rodando, acesse:

*   **Swagger UI:** http://127.0.0.1:8000/docs
*   **ReDoc:** http://127.0.0.1:8000/redoc

## 📂 Estrutura do Projeto

```text
products_api/
├── migrations/         # Scripts de migração do Alembic
├── products_api/       # Código fonte da aplicação
│   ├── core/           # Configurações (DB, Settings)
│   ├── models/         # Modelos do SQLAlchemy (Tabelas)
│   ├── routers/        # Rotas da API (Endpoints)
│   ├── schemas/        # Schemas do Pydantic (Request/Response)
│   └── app.py          # Ponto de entrada da aplicação
├── alembic.ini         # Configuração do Alembic
├── poetry.lock         # Versões exatas das dependências
└── pyproject.toml      # Definição do projeto e dependências
```

## 🧪 Endpoints Principais

*   `GET /health_check`: Verifica se a API está online.
*   `POST /api/v1/products/`: Cria um novo produto.
*   `GET /api/v1/products/`: Lista todos os produtos.
*   `GET /api/v1/products/{id}`: Obtém detalhes de um produto.
*   `PUT /api/v1/products/{id}`: Atualiza um produto.
*   `DELETE /api/v1/products/{id}`: Remove um produto.
