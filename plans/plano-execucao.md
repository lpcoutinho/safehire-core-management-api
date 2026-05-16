# Core Management API - Plano de Execução Detalhado

## Visão Geral

O **Core Management API** é o serviço central de negócios da plataforma SafeHire AI. Responsável pelo CRUD de vagas, recebimento de currículos, upload para S3 e publicação de eventos no RabbitMQ.

### Propósito
- Gerenciar ciclo de vida de vagas (criação, edição, listagem)
- Processar inscrições de candidatos
- Receber uploads de currículos
- Armazenar arquivos no S3 (Floci)
- Publicar eventos de novos candidatos no RabbitMQ
- Gerenciar status de processamento

### Stack Tecnológica
- **Framework**: FastAPI (assíncrono)
- **Linguagem**: Python 3.11+
- **Banco de Dados**: PostgreSQL (schema `core_schema`)
- **Storage**: AWS S3 via Floci (boto3)
- **Mensageria**: RabbitMQ (pika/aio-pika)
- **Cache**: Valkey para status
- **Validação**: Pydantic v2
- **Formatting**: black, isort

---

## Arquitetura do Serviço

```
core-management-api/
├── app/
│   ├── __init__.py
│   ├── main.py              # Entry point FastAPI
│   ├── config.py            # Configurações
│   ├── database.py          # Conexão PostgreSQL
│   ├── models/              # Pydantic models
│   │   ├── __init__.py
│   │   ├── vaga.py          # Vaga schemas
│   │   ├── candidato.py     # Candidato schemas
│   │   └── processo.py      # Processo seletivo schemas
│   ├── schemas/             # SQLAlchemy ORM
│   │   ├── __init__.py
│   │   ├── vaga.py          # Vaga ORM
│   │   ├── candidato.py     # Candidato ORM
│   │   └── processo.py      # Processo ORM
│   ├── repositories/        # Data access layer
│   │   ├── __init__.py
│   │   ├── vaga_repo.py     # VagaRepository
│   │   ├── candidato_repo.py # CandidatoRepository
│   │   └── processo_repo.py # ProcessoRepository
│   ├── services/            # Business logic
│   │   ├── __init__.py
│   │   ├── vaga_service.py  # Vaga business logic
│   │   ├── upload_service.py # File upload logic
│   │   ├── s3_service.py    # S3 adapter (boto3 wrapper)
│   │   ├── rabbit_service.py # RabbitMQ publisher
│   │   └── valkey_service.py # Valkey cache adapter
│   ├── routes/              # API endpoints
│   │   ├── __init__.py
│   │   ├── vagas.py         # Vagas endpoints
│   │   ├── candidatos.py    # Candidatos endpoints
│   │   └── processo.py      # Processo endpoints
│   └── middleware/          # Custom middleware
│       ├── __init__.py
│       └── auth.py          # User context extraction
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── unit/
│   │   ├── __init__.py
│   │   ├── test_s3_service.py
│   │   ├── test_rabbit_service.py
│   │   └── test_upload_service.py
│   ├── integration/
│   │   ├── __init__.py
│   │   ├── test_vaga_crud.py
│   │   ├── test_candidato_flow.py
│   │   └── test_upload_workflow.py
│   └── fakes/
│       ├── __init__.py
│       ├── fake_s3.py
│       ├── fake_rabbit.py
│       ├── fake_valkey.py
│       └── fake_postgres.py
├── Dockerfile
├── requirements.txt
├── .env.example
├── pyproject.toml
├── README.md
└── CLAUDE.md
```

---

## Roadmap de Implementação

### Fase 1: Configuração Base (Dia 1)
- [ ] Criar estrutura de pastas
- [ ] Criar `pyproject.toml` com configs
- [ ] Criar `requirements.txt` com dependências
- [ ] Criar `Dockerfile`
- [ ] Criar `.env.example`
- [ ] Criar `conftest.py` com fixtures

### Fase 2: Configuração e Database (Dia 1-2)
- [ ] Implementar `config.py` com Pydantic Settings
- [ ] Implementar `database.py` com async PostgreSQL
- [ ] Criar schema `core_schema` no PostgreSQL
- [ ] Implementar ORM models (vaga, candidato, processo)
- [ ] Implementar fakes para testes

### Fase 3: Camada de Models Pydantic (Dia 2-3)
- [ ] Implementar `models/vaga.py`:
  - `VagaCreate`, `VagaUpdate`, `VagaResponse`
- [ ] Implementar `models/candidato.py`:
  - `CandidatoCreate`, `CandidatoResponse`
- [ ] Implementar `models/processo.py`:
  - `ProcessoStatus`, `ProcessoResponse`

### Fase 4: Adapters de Infraestrutura (Dia 3-4)
- [ ] Implementar `services/s3_service.py` (boto3 adapter):
  - `upload_file()`, `download_file()`, `delete_file()`, `get_file_url()`
- [ ] Implementar `services/rabbit_service.py` (RabbitMQ publisher):
  - `publish_event()`, `declare_queue()`, `close_connection()`
- [ ] Implementar `services/valkey_service.py` (Valkey adapter):
  - `set_status()`, `get_status()`, `delete_status()`, `increment_progress()`

### Fase 5: Camada de Repositories (Dia 4-5)
- [ ] Implementar `repositories/vaga_repo.py`:
  - CRUD completo de vagas
- [ ] Implementar `repositories/candidato_repo.py`:
  - CRUD de candidatos
- [ ] Implementar `repositories/processo_repo.py`:
  - CRUD de processos seletivos

### Fase 6: Camada de Services (Dia 5-6)
- [ ] Implementar `services/vaga_service.py`:
  - `criar_vaga()`, `listar_vagas()`, `buscar_vaga()`, `atualizar_vaga()`
- [ ] Implementar `services/upload_service.py`:
  - `processar_upload()`, `validar_arquivo()`, `gerar_s3_key()`
- [ ] Implementar `services/processo_service.py`:
  - `iniciar_processo()`, `atualizar_status()`, `buscar_processo()`

### Fase 7: Camada de Routes (Dia 6-7)
- [ ] Implementar `routes/vagas.py`:
  - `GET /vagas` (público)
  - `GET /vagas/{id}` (público)
  - `POST /vagas` (recrutador)
  - `PUT /vagas/{id}` (recrutador)
  - `DELETE /vagas/{id}` (recrutador)
- [ ] Implementar `routes/candidatos.py`:
  - `POST /vagas/{vaga_id}/aplicar` (candidato)
  - `POST /curriculos/upload`
  - `GET /candidatos/{id}/status` (candidato)
- [ ] Implementar `routes/processo.py`:
  - `GET /processo/{candidato_id}` (recrutador)
  - `GET /processo/{candidato_id}/guia` (candidato)
  - `GET /processo/{candidato_id}/questionario` (candidato)

### Fase 8: Middleware (Dia 7)
- [ ] Implementar `middleware/auth.py`:
  - Extrair headers `X-User-Id`, `X-User-Role`
  - Validar permissões por role
  - Injetar user context no request state

### Fase 9: Entry Point (Dia 7-8)
- [ ] Implementar `app/main.py`:
  - Inicializar FastAPI
  - Configurar CORS
  - Registrar middleware
  - Registrar routers
  - Startup/shutdown events (RabbitMQ connection)
  - Health check

### Fase 10: Testes (Dia 8-9)
- [ ] Testes unitários de services (s3, rabbit, valkey)
- [ ] Testes unitários de business logic
- [ ] Testes de integração de CRUD
- [ ] Testes de integração de upload workflow
- [ ] Testes de RabbitMQ publishing
- [ ] Testes de Valkey status management

### Fase 11: Documentação (Dia 9-10)
- [ ] OpenAPI/Swagger docs
- [ ] README.md
- [ ] Diagramas de workflow

---

## TodoList Detalhada

### Configuração
- [x] Criar estrutura de pastas
- [ ] Criar `pyproject.toml`:
  ```toml
  [tool.black]
  line-length = 88
  target-version = ['py311']

  [tool.isort]
  profile = "black"

  [tool.pytest.ini_options]
  testpaths = ["tests"]

  [tool.mypy]
  strict = true
  ```
- [ ] Criar `requirements.txt`:
  ```
  fastapi>=0.104.0
  uvicorn[standard]>=0.24.0
  pydantic>=2.0.0
  pydantic-settings>=2.0.0
  sqlalchemy[asyncio]>=2.0.0
  asyncpg>=0.29.0
  boto3>=1.29.0
  aio-pika>=9.3.0
  redis>=5.0.0
  python-multipart>=0.0.6
  alembic>=1.12.0
  pytest>=7.4.0
  pytest-asyncio>=0.21.0
  pytest-cov>=4.1.0
  black>=23.10.0
  isort>=5.12.0
  mypy>=1.6.0
  ```
- [ ] Criar `.env.example`:
  ```env
  # Database
  DATABASE_URL=postgresql+asyncpg://user:password@postgres:5432/safehire
  CORE_SCHEMA=core_schema

  # AWS S3 (Floci)
  AWS_ACCESS_KEY_ID=fake_access_key
  AWS_SECRET_ACCESS_KEY=fake_secret_key
  AWS_REGION=us-east-1
  S3_ENDPOINT_URL=http://aws-emulator:4566
  S3_BUCKET_NAME=safehire-curriculos

  # RabbitMQ
  RABBITMQ_URL=amqp://guest:guest@rabbitmq:5672/
  RABBITMQ_QUEUE=candidatos.novos

  # Valkey
  VALKEY_URL=redis://valkey:6379/1

  # App
  APP_NAME=Core Management API
  APP_VERSION=1.0.0
  DEBUG=False

  # CORS
  ALLOWED_ORIGINS=http://localhost:3000,http://api-gateway:8000
  ```

### Models Pydantic
- [ ] `app/models/vaga.py`:
  ```python
  from pydantic import BaseModel, Field
  from datetime import datetime
  from enum import Enum
  from typing import Optional, List

  class NivelExperiencia(str, Enum):
    JUNIOR = "junior"
    PLENO = "pleno"
    SENIOR = "senior"
    STAFF = "staff"

  class TipoContrato(str, Enum):
    CLT = "clt"
    PJ = "pj"
    ESTAGIO = "estagio"

  class VagaBase(BaseModel):
    titulo: str = Field(..., min_length=5, max_length=100)
    descricao: str = Field(..., min_length=50)
    requisitos: List[str] = Field(..., min_length=3)
    nivel: NivelExperiencia
    tipo_contrato: TipoContrato
    salario_min: Optional[int] = None
    salario_max: Optional[int] = None
    localizacao: str = Field(..., max_length=100)
    empresa: str = Field(..., max_length=100)

  class VagaCreate(VagaBase):
    pass

  class VagaUpdate(BaseModel):
    titulo: Optional[str] = Field(None, min_length=5, max_length=100)
    descricao: Optional[str] = Field(None, min_length=50)
    requisitos: Optional[List[str]] = Field(None, min_length=3)
    nivel: Optional[NivelExperiencia] = None
    tipo_contrato: Optional[TipoContrato] = None
    ativa: Optional[bool] = None

  class VagaResponse(VagaBase):
    id: int
    ativa: bool
    criada_por_id: int
    criada_em: datetime
    atualizada_em: datetime

    class Config:
      from_attributes = True
  ```

- [ ] `app/models/candidato.py`:
  ```python
  from pydantic import BaseModel
  from datetime import datetime

  class CandidatoCreate(BaseModel):
    vaga_id: int
    usuario_id: int
    email: str
    nome_completo: str
    telefone: str
    linkedin_url: Optional[str] = None
    github_url: Optional[str] = None

  class CandidatoResponse(BaseModel):
    id: int
    vaga_id: int
    usuario_id: int
    email: str
    nome_completo: str
    s3_key: Optional[str] = None
    status_processo: str
    criado_em: datetime

    class Config:
      from_attributes = True
  ```

### Database Layer
- [ ] `app/database.py`:
  ```python
  from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession, async_sessionmaker
  from sqlalchemy.orm import declarative_base
  from app.config import settings

  engine = create_async_engine(settings.database_url, echo=settings.debug)
  async_session = async_sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)
  Base = declarative_base()

  async def get_session() -> AsyncSession:
    async with async_session() as session:
      yield session
  ```

### Schemas ORM
- [ ] `app/schemas/vaga.py`:
  ```python
  from sqlalchemy import Column, Integer, String, Text, Boolean, DateTime, ARRAY
  from sqlalchemy.sql import func
  from sqlalchemy.dialects.postgresql import ENUM
  from app.database import Base
  from app.models.vaga import NivelExperiencia, TipoContrato

  class Vaga(Base):
    __tablename__ = "vagas"
    __table_args__ = {"schema": "core_schema"}

    id = Column(Integer, primary_key=True, index=True)
    titulo = Column(String(100), nullable=False)
    descricao = Column(Text, nullable=False)
    requisitos = Column(ARRAY(String), nullable=False)
    nivel = Column(ENUM(NivelExperiencia), nullable=False)
    tipo_contrato = Column(ENUM(TipoContrato), nullable=False)
    salario_min = Column(Integer, nullable=True)
    salario_max = Column(Integer, nullable=True)
    localizacao = Column(String(100), nullable=False)
    empresa = Column(String(100), nullable=False)
    ativa = Column(Boolean, default=True)
    criada_por_id = Column(Integer, nullable=False)
    criada_em = Column(DateTime(timezone=True), server_default=func.now())
    atualizada_em = Column(DateTime(timezone=True), onupdate=func.now())
  ```

- [ ] `app/schemas/candidato.py`:
  ```python
  from sqlalchemy import Column, Integer, String, DateTime, ForeignKey, Text
  from sqlalchemy.sql import func
  from sqlalchemy.orm import relationship
  from app.database import Base

  class Candidato(Base):
    __tablename__ = "candidatos"
    __table_args__ = {"schema": "core_schema"}

    id = Column(Integer, primary_key=True, index=True)
    vaga_id = Column(Integer, ForeignKey("core_schema.vagas.id"), nullable=False)
    usuario_id = Column(Integer, nullable=False)
    email = Column(String(255), nullable=False)
    nome_completo = Column(String(100), nullable=False)
    telefone = Column(String(20), nullable=False)
    linkedin_url = Column(String(255), nullable=True)
    github_url = Column(String(255), nullable=True)
    s3_key = Column(String(500), nullable=True)
    status_processo = Column(String(50), default="pendente")
    criado_em = Column(DateTime(timezone=True), server_default=func.now())

    vaga = relationship("Vaga", back_populates="candidatos")
  ```

### S3 Service (Adapter)
- [ ] `app/services/s3_service.py`:
  ```python
  import boto3
  from botocore.client import Config
  from typing import Optional
  from app.config import settings

  class S3Service:
    def __init__(self):
      self.client = boto3.client(
        "s3",
        endpoint_url=settings.s3_endpoint_url,
        aws_access_key_id=settings.aws_access_key_id,
        aws_secret_access_key=settings.aws_secret_access_key,
        config=Config(signature_version="s3v4"),
        region_name=settings.aws_region
      )
      self.bucket_name = settings.s3_bucket_name

    async def upload_file(
      self,
      file_content: bytes,
      key: str,
      content_type: str = "application/pdf"
    ) -> str:
      """Faz upload de arquivo para S3 e retorna URL."""
      try:
        self.client.put_object(
          Bucket=self.bucket_name,
          Key=key,
          Body=file_content,
          ContentType=content_type
        )
        return f"s3://{self.bucket_name}/{key}"
      except Exception as e:
        raise S3UploadError(f"Erro ao upload: {e}")

    async def download_file(self, key: str) -> bytes:
      """Baixa arquivo do S3."""
      try:
        response = self.client.get_object(Bucket=self.bucket_name, Key=key)
        return response["Body"].read()
      except Exception as e:
        raise S3DownloadError(f"Erro ao baixar: {e}")

    async def delete_file(self, key: str) -> None:
      """Deleta arquivo do S3."""
      try:
        self.client.delete_object(Bucket=self.bucket_name, Key=key)
      except Exception as e:
        raise S3DeleteError(f"Erro ao deletar: {e}")

    def generate_key(self, vaga_id: int, candidato_id: int, filename: str) -> str:
      """Gera S3 key padronizado."""
      extension = filename.split(".")[-1].lower()
      return f"curriculos/vaga_{vaga_id}/candidato_{candidato_id}.{extension}"
  ```

### RabbitMQ Service
- [ ] `app/services/rabbit_service.py`:
  ```python
  import aio_pika
  import json
  from typing import Dict, Any
  from app.config import settings

  class RabbitService:
    def __init__(self):
      self.connection: aio_pika.abc.AbstractConnection | None = None
      self.channel: aio_pika.abc.AbstractChannel | None = None

    async def connect(self) -> None:
      """Estabelece conexão com RabbitMQ."""
      self.connection = await aio_pika.connect_robust(settings.rabbitmq_url)
      self.channel = await self.connection.channel()
      await self.channel.declare_queue(settings.rabbitmq_queue, durable=True)

    async def publish_event(self, event_data: Dict[str, Any]) -> None:
      """Publica evento na fila."""
      if not self.channel:
        raise RabbitConnectionError("Canal não inicializado")

      message = aio_pika.Message(
        body=json.dumps(event_data).encode(),
        delivery_mode=aio_pika.DeliveryMode.PERSISTENT
      )

      await self.channel.default_exchange.publish(
        message,
        routing_key=settings.rabbitmq_queue
      )

    async def close(self) -> None:
      """Fecha conexão com RabbitMQ."""
      if self.connection:
        await self.connection.close()
  ```

### Valkey Service
- [ ] `app/services/valkey_service.py`:
  ```python
  import redis.asyncio as redis
  from typing import Optional
  from app.config import settings

  class ValkeyService:
    def __init__(self):
      self.redis = redis.from_url(settings.valkey_url, decode_responses=True)

    async def set_status(
      self,
      candidato_id: int,
      status: str,
      ttl: int = 3600
    ) -> None:
      """Define status de processamento."""
      key = f"processo:{candidato_id}:status"
      await self.redis.setex(key, ttl, status)

    async def get_status(self, candidato_id: int) -> Optional[str]:
      """Busca status de processamento."""
      key = f"processo:{candidato_id}:status"
      return await self.redis.get(key)

    async def set_progress(
      self,
      candidato_id: int,
      progress: int
    ) -> None:
      """Define progresso (0-100)."""
      key = f"processo:{candidato_id}:progress"
      await self.redis.set(key, progress)

    async def get_progress(self, candidato_id: int) -> int:
      """Busca progresso."""
      key = f"processo:{candidato_id}:progress"
      progress = await self.redis.get(key)
      return int(progress) if progress else 0
  ```

### Upload Service
- [ ] `app/services/upload_service.py`:
  ```python
  from fastapi import UploadFile, HTTPException
from app.services.s3_service import S3Service
from app.services.valkey_service import ValkeyService

  class UploadService:
    def __init__(
      self,
      s3_service: S3Service,
      valkey_service: ValkeyService
    ):
      self.s3 = s3_service
      self.valkey = valkey_service

    async def validar_arquivo(self, arquivo: UploadFile) -> None:
      """Valida se arquivo é PDF e tamanho adequado."""
      if arquivo.content_type != "application/pdf":
        raise HTTPException(status_code=400, detail="Apenas PDF permitido")

      arquivo.seek(0, 2)
      tamanho = arquivo.tell()
      arquivo.seek(0)

      if tamanho > 5 * 1024 * 1024:  # 5MB
        raise HTTPException(status_code=400, detail="Arquivo muito grande (max 5MB)")

    async def processar_upload(
      self,
      arquivo: UploadFile,
      vaga_id: int,
      candidato_id: int
    ) -> str:
      """Processa upload de currículo."""
      await self.validar_arquivo(arquivo)

      conteudo = await arquivo.read()
      s3_key = self.s3.generate_key(vaga_id, candidato_id, arquivo.filename)

      await self.s3.upload_file(conteudo, s3_key)

      await self.valkey.set_status(candidato_id, "upload_concluido")
      await self.valkey.set_progress(candidato_id, 10)

      return s3_key
  ```

### Routes - Vagas
- [ ] `app/routes/vagas.py`:
  ```python
  from fastapi import APIRouter, Depends, HTTPException, status
  from sqlalchemy.ext.asyncio import AsyncSession
  from app.database import get_session
  from app.models.vaga import VagaCreate, VagaUpdate, VagaResponse
  from app.services.vaga_service import VagaService

  router = APIRouter(prefix="/vagas", tags=["Vagas"])
  vaga_service = VagaService()

  @router.get("", response_model=list[VagaResponse])
  async def listar_vagas(
    session: AsyncSession = Depends(get_session),
    ativa_only: bool = True
  ) -> list[VagaResponse]:
    """Lista vagas disponíveis."""
    vagas = await vaga_service.listar_vagas(session, ativa_only)
    return vagas

  @router.get("/{vaga_id}", response_model=VagaResponse)
  async def buscar_vaga(
    vaga_id: int,
    session: AsyncSession = Depends(get_session)
  ) -> VagaResponse:
    """Busca detalhes de uma vaga."""
    vaga = await vaga_service.buscar_vaga(session, vaga_id)
    if not vaga:
      raise HTTPException(status_code=404, detail="Vaga não encontrada")
    return vaga

  @router.post("", response_model=VagaResponse)
  async def criar_vaga(
    vaga_data: VagaCreate,
    session: AsyncSession = Depends(get_session),
    user_id: int = Depends(get_user_id)
  ) -> VagaResponse:
    """Cria nova vaga (apenas recrutadores)."""
    vaga = await vaga_service.criar_vaga(session, vaga_data, user_id)
    return vaga
  ```

### Routes - Candidatos (Aplicação)
- [ ] `app/routes/candidatos.py`:
  ```python
  from fastapi import APIRouter, Depends, UploadFile, File, Request, HTTPException
  from sqlalchemy.ext.asyncio import AsyncSession
  from app.database import get_session
  from app.models.candidato import CandidatoCreate, CandidatoResponse
  from app.services.upload_service import UploadService
  from app.services.rabbit_service import RabbitService

  router = APIRouter(prefix="/vagas", tags=["Candidatos"])
  upload_service = UploadService()
  rabbit_service = RabbitService()

  @router.post("/{vaga_id}/aplicar", response_model=CandidatoResponse)
  async def aplicar_vaga(
    vaga_id: int,
    candidato_data: CandidatoCreate,
    arquivo: UploadFile = File(...),
    session: AsyncSession = Depends(get_session),
    user_id: int = Depends(get_user_id)
  ) -> CandidatoResponse:
    """Aplica à vaga com upload de currículo."""
    # Criar registro de candidato
    candidato = await candidato_repo.create(session, {
      **candidato_data.model_dump(),
      "vaga_id": vaga_id,
      "usuario_id": user_id
    })

    # Processar upload
    s3_key = await upload_service.processar_upload(arquivo, vaga_id, candidato.id)

    # Atualizar candidato com S3 key
    await candidato_repo.update(session, candidato.id, {"s3_key": s3_key})

    # Publicar evento no RabbitMQ
    await rabbit_service.publish_event({
      "candidato_id": candidato.id,
      "vaga_id": vaga_id,
      "s3_key": s3_key,
      "timestamp": datetime.utcnow().isoformat()
    })

    await valkey_service.set_status(candidato.id, "processando")
    await valkey_service.set_progress(candidato.id, 20)

    return candidato

  @router.get("/{candidato_id}/status")
  async def buscar_status_candidato(
    candidato_id: int,
    user_id: int = Depends(get_user_id)
  ) -> dict:
    """Busca status de processamento do currículo."""
    status = await valkey_service.get_status(candidato_id)
    progress = await valkey_service.get_progress(candidato_id)

    return {
      "candidato_id": candidato_id,
      "status": status or "pendente",
      "progress": progress
    }
  ```

### Tests
- [ ] `tests/fakes/fake_s3.py`:
  ```python
  from typing import Dict, Optional

  class FakeS3Service:
    def __init__(self):
      self.storage: Dict[str, bytes] = {}

    async def upload_file(
      self,
      file_content: bytes,
      key: str,
      content_type: str = "application/pdf"
    ) -> str:
      self.storage[key] = file_content
      return f"s3://fake-bucket/{key}"

    async def download_file(self, key: str) -> bytes:
      if key not in self.storage:
        raise FileNotFoundError(f"Arquivo não encontrado: {key}")
      return self.storage[key]

    def generate_key(self, vaga_id: int, candidato_id: int, filename: str) -> str:
      return f"curriculos/vaga_{vaga_id}/candidato_{candidato_id}.pdf"
  ```

- [ ] `tests/integration/test_upload_workflow.py`:
  ```python
  import pytest
  from fastapi.testclient import TestClient
  from io import BytesIO

  @pytest.mark.asyncio
  async def test_candidato_aplicacao_completa(
    client: TestClient,
    db_session,
    fake_s3,
    fake_rabbit
  ):
    """Testa fluxo completo de aplicação do candidato."""
    # Criar vaga
    vaga_response = client.post("/vagas", json={...})
    vaga_id = vaga_response.json()["id"]

    # Aplicar com currículo
    pdf_content = b"%PDF-1.4..."
    arquivo = BytesIO(pdf_content)
    arquivo.name = "curriculo.pdf"

    response = client.post(
      f"/vagas/{vaga_id}/aplicar",
      data={
        "email": "candidato@test.com",
        "nome_completo": "Test Candidate"
      },
      files={"arquivo": ("curriculo.pdf", arquivo, "application/pdf")}
    )

    assert response.status_code == 201
    assert fake_s3.storage  # Verifica upload
    assert fake_rabbit.published_events  # Verifica RabbitMQ
  ```

---

## Validação e Critérios de Aceitação

### Funcional
- [ ] Vagas podem ser criadas, editadas e deletadas
- [ ] Vagas inativas não aparecem na listagem pública
- [ ] Candidatos podem se aplicar a vagas
- [ ] Upload de currículo funciona e salva em S3
- [ ] Evento é publicado no RabbitMQ após upload
- [ ] Status de processamento é salvo no Valkey
- [ ] Progresso pode ser consultado em tempo real

### Técnico
- [ ] Upload de 5MB funciona sem timeout
- [ ] Async operations não bloqueiam
- [ ] S3 connection pool funciona
- [ ] RabbitMQ connection é persistente
- [ ] Valkey responde em < 10ms

### Segurança
- [ ] Apenas recrutadores criam vagas
- [ ] Apenas candidatos se aplicam
- [ ] Apenas PDF é aceito
- [ ] Arquivo validado antes de upload
- [ ] S3 credentials nunca são expostas

### Testes
- [ ] Coverage >= 80%
- [ ] Fakes para S3, RabbitMQ, Valkey
- [ ] Testes de workflow completo

### Código
- [ ] Funções 4-20 linhas
- [ ] Arquivos < 500 linhas
- [ ] Nomes únicos
- [ ] Tipagem estrita
- [ ] Early returns

---

## Comandos de Desenvolvimento

```bash
# Instalar dependências
pip install -r requirements.txt

# Rodar em desenvolvimento
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Formatar código
black app tests
isort app tests

# Verificar tipos
mypy app

# Rodar testes
pytest tests -v --cov=app --cov-report=html
```

---

## Próximos Passos

Após completar este serviço:

1. Testar integração com S3 (Floci)
2. Testar integração com RabbitMQ
3. Monitorar performance de uploads
4. Configurar alertas de falhas

---

## Referências

- `PROJECT_CONTEXT.md` - Arquitetura geral
- `CLAUDE.md` - Regras de código
- `plano-geral-execucao.md` - Roadmap global