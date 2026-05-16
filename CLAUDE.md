# Core Management API - CLAUDE.md

## Stack Tecnológica
- **Framework:** FastAPI (Python 3.11+)
- **Banco de Dados:** PostgreSQL (esquema isolado `core_schema`)
- **Storage:** AWS S3 (via Floci em dev, boto3 SDK)
- **Mensageria:** RabbitMQ (pika/aio-pika)
- **ORM:** SQLAlchemy com Pydantic v2
- **Formatação:** `black` e `isort`

## Responsabilidades
- Regras de negócio de recrutamento
- CRUD de vagas
- Recepção de currículos
- Upload de arquivos para S3 (Floci)
- Publicação de eventos no RabbitMQ (fila `candidatos.novos`)

## Comandos de Desenvolvimento

### Instalar dependências
```bash
pip install -r requirements.txt
```

### Rodar em modo de desenvolvimento
```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8002
```

### Rodar testes
```bash
pytest -v
```

### Formatar código
```bash
black app/ tests/
isort app/ tests/
```

## Abstração Cloud (Floci)
```python
import boto3

# Desenvolvimento local
s3_client = boto3.client(
    "s3",
    endpoint_url="http://aws-emulator:4566"
)

# Produção (omitir endpoint_url via ENV)
s3_client = boto3.client("s3")
```

## Regras de Code Style
- Funções entre 4 e 20 linhas
- Arquivos com menos de 500 linhas
- Nomes específicos (evite sufixos genéricos)
- Tipagem estrita (proibido `any`)
- Early returns, máximo 2 níveis de indentação
- Exceções semânticas com valor ofensivo
- Preservar comentários existentes
- Docstrings em funções públicas
- Encapsular `boto3` atrás de adapters de propriedade do projeto