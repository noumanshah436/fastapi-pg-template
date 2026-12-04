---
name: fastapi-clean-architecture
description: Build FastAPI applications using Clean Architecture principles with proper layer separation (Domain, Infrastructure, API), dependency injection, repository pattern, and comprehensive testing. Use this skill when designing or implementing Python backend services that require maintainability, testability, and scalability.
---

# FastAPI Clean Architecture Skill

## Overview

This skill guides you in building FastAPI applications following Clean Architecture principles, based on production patterns from enterprise financial systems. It emphasizes proper layer separation, dependency injection, repository patterns, and comprehensive testing strategies.

## When to Use This Skill

- Starting a new FastAPI project requiring clean architecture
- Refactoring existing FastAPI code for better maintainability
- Implementing domain-driven design with FastAPI
- Building testable, scalable backend services
- Integrating multiple data sources (PostgreSQL, Redis, external APIs)

## Core Architecture Principles

### Three-Layer Architecture

```
src/
├── api/              # API Layer (Controllers, Routes, DTOs)
├── domain/           # Domain Layer (Business Logic, Entities, Services)
└── infra/            # Infrastructure Layer (Database, External Services)
```

**Layer Responsibilities:**

1. **API Layer** (`src/api/`)
   - HTTP endpoints and routing
   - Request/Response DTOs (Pydantic models)
   - Input validation
   - Authentication/Authorization middleware
   - Error handling and HTTP status codes

2. **Domain Layer** (`src/domain/`)
   - Business entities and value objects
   - Service interfaces (Protocols)
   - Business rules and validation
   - Domain exceptions
   - Pure business logic (framework-agnostic)

3. **Infrastructure Layer** (`src/infra/`)
   - Database repositories (SQLAlchemy)
   - External API adapters
   - Cache implementations (Redis)
   - File storage adapters
   - Concrete service implementations

### Dependency Flow

```
API Layer → Domain Layer ← Infrastructure Layer
```

**Critical Rules:**
- API depends on Domain (imports domain services/entities)
- Infrastructure implements Domain interfaces
- Domain NEVER imports from API or Infrastructure
- Use dependency injection to wire everything together

## Project Structure Template

```
project-name/
├── src/
│   ├── api/
│   │   ├── path/              # Route modules
│   │   │   ├── users.py
│   │   │   ├── auth.py
│   │   │   └── financial.py
│   │   ├── middlewares/       # Custom middleware
│   │   │   ├── auth.py
│   │   │   └── error_handler.py
│   │   └── schemas/           # Request/Response DTOs
│   │       ├── user.py
│   │       └── financial.py
│   ├── domain/
│   │   ├── modules/           # Business modules
│   │   │   ├── user/
│   │   │   │   ├── entity.py       # User entity
│   │   │   │   ├── service.py      # IUserService (Protocol)
│   │   │   │   ├── repository.py   # IUserRepository (Protocol)
│   │   │   │   └── exceptions.py   # Domain exceptions
│   │   │   └── financial/
│   │   │       ├── entity.py
│   │   │       ├── service.py
│   │   │       └── value_objects.py
│   │   └── shared/            # Shared domain logic
│   │       ├── base_entity.py
│   │       └── exceptions.py
│   ├── infra/
│   │   ├── database/
│   │   │   └── alchemist/     # SQLAlchemy implementations
│   │   │       ├── models.py      # ORM models (Alembic reads Base.metadata here)
│   │   │       ├── modules/
│   │   │       │   ├── user/
│   │   │       │   │   └── repository.py  # UserRepository
│   │   │       │   └── financial/
│   │   │       │       └── repository.py
│   │   │       └── session.py
│   │   ├── adapters/          # External service adapters
│   │   │   ├── auth/
│   │   │   │   └── sso_adapter.py
│   │   │   └── payment/
│   │   │       └── payment_gateway.py
│   │   ├── cache/             # Redis implementations
│   │   │   └── redis_cache.py
│   │   └── services/          # Service implementations
│   │       ├── user_service.py
│   │       └── financial_service.py
│   ├── config/
│   │   ├── settings.py        # Environment configuration
│   │   ├── dependency.py      # FastAPI dependency providers
│   │   └── database.py        # DB configuration
│   └── main.py                # FastAPI app entry point
├── tests/
│   ├── api/                   # API integration tests
│   ├── domain/                # Domain unit tests
│   ├── infra/                 # Infrastructure tests
│   └── conftest.py            # Pytest fixtures
├── alembic/                   # Database migrations (Alembic)
│   ├── versions/              # One file per migration
│   └── env.py                 # Loads settings and ORM metadata
├── alembic.ini
├── pyproject.toml
├── Dockerfile
├── docker-compose.yml
└── README.md
```

## Implementation Patterns

### 1. Domain Entity Pattern

```python
# src/domain/modules/user/exceptions.py
class UserError(Exception):
    """Base class for user domain errors."""


class UserNotFoundError(UserError):
    pass


class UserAlreadyExistsError(UserError):
    pass


class UserAlreadyInactiveError(UserError):
    pass
```

```python
# src/domain/modules/user/entity.py
from dataclasses import dataclass
from datetime import datetime

from src.domain.modules.user.exceptions import UserAlreadyInactiveError


@dataclass(kw_only=True)
class User:
    """Domain entity representing a user.

    Pure business logic with no framework dependencies.
    """

    id: int | None = None
    name: str
    email: str
    is_active: bool = True
    created_at: datetime | None = None  # set by the database on insert

    def deactivate(self) -> None:
        """Business rule: Deactivate user account."""
        if not self.is_active:
            raise UserAlreadyInactiveError(f"User {self.id} is already inactive")
        self.is_active = False
```

### 2. Repository Interface Pattern

```python
# src/domain/modules/user/repository.py
from typing import Protocol

from src.domain.modules.user.entity import User


class IUserRepository(Protocol):
    """Repository interface in domain layer.

    Defines the contract without implementation details. A Protocol is matched
    by shape: implementations and test fakes do not need to inherit from it.
    """

    async def get_by_id(self, user_id: int) -> User | None:
        """Retrieve user by ID."""
        ...

    async def get_by_email(self, email: str) -> User | None:
        """Retrieve user by email."""
        ...

    async def create(self, user: User) -> User:
        """Create new user. Raises UserAlreadyExistsError on a duplicate email."""
        ...

    async def update(self, user: User) -> User:
        """Update existing user. Raises UserNotFoundError if it does not exist."""
        ...

    async def list_active(self, *, offset: int = 0, limit: int = 100) -> list[User]:
        """List active users, one page at a time."""
        ...
```

### 3. Service Interface Pattern

```python
# src/domain/modules/user/service.py
from typing import Protocol

from src.domain.modules.user.entity import User


class IUserService(Protocol):
    """Service interface defining business operations."""

    async def register_user(self, name: str, email: str) -> User:
        """Register new user with validation."""
        ...

    async def deactivate_user(self, user_id: int) -> User:
        """Deactivate user account."""
        ...

    async def get_user_profile(self, user_id: int) -> User:
        """Get user profile by ID."""
        ...
```

### 4. Concrete Repository Implementation

```python
# src/infra/database/alchemist/models.py
from datetime import datetime

from sqlalchemy import DateTime, MetaData, String, UniqueConstraint, func, true
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


# Every constraint gets a predictable name, in the models and in migrations.
NAMING_CONVENTION = {
    "ix": "ix_%(column_0_label)s",
    "uq": "uq_%(table_name)s_%(column_0_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
    "pk": "pk_%(table_name)s",
}


class Base(DeclarativeBase):
    metadata = MetaData(naming_convention=NAMING_CONVENTION)
    # Load server-generated values (id, created_at) right after INSERT,
    # so they can be read without another query.
    __mapper_args__ = {"eager_defaults": True}


class UserModel(Base):
    __tablename__ = "users"
    # The unique constraint is what really prevents duplicates. Name it, so
    # the repository can tell which constraint a violation came from.
    __table_args__ = (UniqueConstraint("email", name="uq_users_email"),)

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100))
    email: Mapped[str] = mapped_column(String(255))
    is_active: Mapped[bool] = mapped_column(default=True, server_default=true())
    # Timezone-aware, set by the database. Never default=datetime.now(...):
    # that is evaluated once at import and every row gets the same value.
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), server_default=func.now()
    )
```

```python
# src/infra/database/alchemist/modules/user/repository.py
from sqlalchemy import select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.ext.asyncio import AsyncSession

from src.domain.modules.user.entity import User
from src.domain.modules.user.exceptions import (
    UserAlreadyExistsError,
    UserNotFoundError,
)
from src.infra.database.alchemist.models import UserModel

EMAIL_UNIQUE_CONSTRAINT = "uq_users_email"
UNIQUE_VIOLATION = "23505"  # PostgreSQL SQLSTATE


def _is_unique_violation(exc: IntegrityError, constraint: str) -> bool:
    """True if `exc` violated the named unique constraint (PostgreSQL + asyncpg)."""
    # exc.orig is SQLAlchemy's DBAPI adapter error; its __cause__ is the
    # asyncpg exception, which carries the SQLSTATE and constraint name.
    driver_error = getattr(exc.orig, "__cause__", None)
    return (
        getattr(driver_error, "sqlstate", None) == UNIQUE_VIOLATION
        and getattr(driver_error, "constraint_name", None) == constraint
    )


class UserRepository:
    """SQLAlchemy implementation of IUserRepository.

    Handles database operations and entity mapping. Calls flush(), never
    commit() or rollback(): the service owns the transaction.
    """

    def __init__(self, session: AsyncSession):
        self._session = session

    async def get_by_id(self, user_id: int) -> User | None:
        """Retrieve user by ID."""
        result = await self._session.execute(
            select(UserModel).where(UserModel.id == user_id)
        )
        model = result.scalar_one_or_none()
        return self._to_entity(model) if model is not None else None

    async def get_by_email(self, email: str) -> User | None:
        """Retrieve user by email."""
        result = await self._session.execute(
            select(UserModel).where(UserModel.email == email)
        )
        model = result.scalar_one_or_none()
        return self._to_entity(model) if model is not None else None

    async def create(self, user: User) -> User:
        """Create new user."""
        model = UserModel(
            name=user.name,
            email=user.email,
            is_active=user.is_active,
        )
        self._session.add(model)
        try:
            await self._session.flush()  # sends the INSERT; id and created_at come back
        except IntegrityError as exc:
            # Two concurrent requests can both pass the service's existence
            # check. The unique constraint catches the second one. Any other
            # integrity error (another constraint, a foreign key) is re-raised.
            if _is_unique_violation(exc, EMAIL_UNIQUE_CONSTRAINT):
                raise UserAlreadyExistsError(
                    f"User with email {user.email} already exists"
                ) from exc
            raise
        return self._to_entity(model)

    async def update(self, user: User) -> User:
        """Update existing user."""
        result = await self._session.execute(
            select(UserModel).where(UserModel.id == user.id)
        )
        model = result.scalar_one_or_none()
        if model is None:
            raise UserNotFoundError(f"User {user.id} not found")
        model.name = user.name
        model.email = user.email
        model.is_active = user.is_active
        try:
            await self._session.flush()
        except IntegrityError as exc:  # the new email may already be taken
            if _is_unique_violation(exc, EMAIL_UNIQUE_CONSTRAINT):
                raise UserAlreadyExistsError(
                    f"User with email {user.email} already exists"
                ) from exc
            raise
        return self._to_entity(model)

    async def list_active(self, *, offset: int = 0, limit: int = 100) -> list[User]:
        """List active users, one page at a time."""
        result = await self._session.execute(
            select(UserModel)
            .where(UserModel.is_active.is_(True))
            .order_by(UserModel.id)
            .offset(offset)
            .limit(limit)
        )
        return [self._to_entity(model) for model in result.scalars()]

    def _to_entity(self, model: UserModel) -> User:
        """Convert database model to domain entity."""
        return User(
            id=model.id,
            name=model.name,
            email=model.email,
            is_active=model.is_active,
            created_at=model.created_at,
        )
```

### 5. Concrete Service Implementation

```python
# src/infra/services/user_service.py
from src.domain.modules.user.entity import User
from src.domain.modules.user.exceptions import (
    UserAlreadyExistsError,
    UserNotFoundError,
)
from src.domain.modules.user.repository import IUserRepository
from src.infra.database.alchemist.session import UnitOfWork


class UserService:
    """Concrete implementation of IUserService.

    Orchestrates business logic using the repository, and owns the
    transaction: it is the only layer that commits.
    """

    def __init__(self, user_repository: IUserRepository, uow: UnitOfWork):
        self._repository = user_repository
        self._uow = uow

    async def register_user(self, name: str, email: str) -> User:
        """Register new user with validation."""
        email = email.strip().lower()

        # Friendly early error. The unique constraint still guards against races.
        if await self._repository.get_by_email(email) is not None:
            raise UserAlreadyExistsError(f"User with email {email} already exists")

        user = await self._repository.create(User(name=name.strip(), email=email))
        await self._uow.commit()
        return user

    async def deactivate_user(self, user_id: int) -> User:
        """Deactivate user account."""
        user = await self.get_user_profile(user_id)
        user.deactivate()  # Business logic in entity
        updated = await self._repository.update(user)
        await self._uow.commit()
        return updated

    async def get_user_profile(self, user_id: int) -> User:
        """Get user profile by ID. Read-only, so no commit."""
        user = await self._repository.get_by_id(user_id)
        if user is None:
            raise UserNotFoundError(f"User {user_id} not found")
        return user
```

### 6. Dependency Injection with `Depends`

Use FastAPI's built-in `Depends`, with an `Annotated` alias for each dependency. No container library is needed.

```python
# src/config/dependency.py
from typing import Annotated

from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession

from src.domain.modules.user.repository import IUserRepository
from src.domain.modules.user.service import IUserService
from src.infra.database.alchemist.modules.user.repository import UserRepository
from src.infra.database.alchemist.session import get_session
from src.infra.services.user_service import UserService

# One session per request. FastAPI caches a dependency within a request, so
# every repository and service used by that request shares this session.
SessionDep = Annotated[AsyncSession, Depends(get_session)]


def get_user_repository(session: SessionDep) -> IUserRepository:
    return UserRepository(session)


UserRepositoryDep = Annotated[IUserRepository, Depends(get_user_repository)]


def get_user_service(repository: UserRepositoryDep, session: SessionDep) -> IUserService:
    # AsyncSession has commit() and rollback(), so it satisfies UnitOfWork.
    return UserService(user_repository=repository, uow=session)


UserServiceDep = Annotated[IUserService, Depends(get_user_service)]
```

Never share one session across requests (for example as an application-wide singleton): an `AsyncSession` must not be used by concurrent requests.

### 7. API Endpoint Implementation

```python
# src/api/path/users.py
from typing import Annotated

from fastapi import APIRouter, HTTPException, Path, status

from src.api.schemas.user import UserCreateRequest, UserResponse
from src.config.dependency import UserServiceDep
from src.domain.modules.user.exceptions import (
    UserAlreadyExistsError,
    UserNotFoundError,
)

router = APIRouter(prefix="/v1/users", tags=["users"])


@router.post("/", status_code=status.HTTP_201_CREATED)
async def create_user(
    request: UserCreateRequest,
    user_service: UserServiceDep,
) -> UserResponse:
    """Create new user endpoint.

    Delegates to service layer for business logic.
    """
    try:
        user = await user_service.register_user(
            name=request.name,
            email=request.email,
        )
    except UserAlreadyExistsError as e:
        raise HTTPException(status_code=status.HTTP_409_CONFLICT, detail=str(e)) from e
    return UserResponse.from_entity(user)


@router.get("/{user_id}")
async def get_user(
    user_id: Annotated[int, Path(ge=1)],
    user_service: UserServiceDep,
) -> UserResponse:
    """Get user by ID."""
    try:
        user = await user_service.get_user_profile(user_id)
    except UserNotFoundError as e:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail=str(e)) from e
    return UserResponse.from_entity(user)
```

### 8. Pydantic DTOs (Request/Response)

```python
# src/api/schemas/user.py
from datetime import datetime

from pydantic import BaseModel, EmailStr, Field

from src.domain.modules.user.entity import User


class UserCreateRequest(BaseModel):
    """Request DTO for user creation."""
    name: str = Field(min_length=3, max_length=100)
    email: EmailStr  # needs the email-validator package: pydantic[email]


class UserResponse(BaseModel):
    """Response DTO for user data."""
    id: int
    name: str
    email: str
    created_at: datetime
    is_active: bool

    @classmethod
    def from_entity(cls, user: User) -> "UserResponse":
        """Convert domain entity to DTO."""
        return cls.model_validate(user, from_attributes=True)
```

## Testing Strategy

Use in-memory fakes that implement the repository Protocol instead of `AsyncMock`: fakes test real behavior, while mocks only check that calls happened and silently drift from the interface. Put them in `tests/conftest.py` and expose them as fixtures.

Set `asyncio_mode = "auto"` under `[tool.pytest.ini_options]` so `async` tests and fixtures need no markers.

```python
# tests/conftest.py
from collections.abc import AsyncIterator
from dataclasses import replace
from datetime import UTC, datetime

import pytest
from httpx import ASGITransport, AsyncClient

from src.config.dependency import get_user_service
from src.domain.modules.user.entity import User
from src.domain.modules.user.exceptions import (
    UserAlreadyExistsError,
    UserNotFoundError,
)
from src.infra.services.user_service import UserService
from src.main import app


class InMemoryUserRepository:
    """Fake implementing IUserRepository, including its error contract."""

    def __init__(self) -> None:
        self.users: dict[int, User] = {}
        self._next_id = 1

    async def get_by_id(self, user_id: int) -> User | None:
        return self.users.get(user_id)

    async def get_by_email(self, email: str) -> User | None:
        return next((u for u in self.users.values() if u.email == email), None)

    def _check_email_free(self, user: User) -> None:
        # Mimic the unique constraint on email.
        if any(u.email == user.email and u.id != user.id for u in self.users.values()):
            raise UserAlreadyExistsError(f"User with email {user.email} already exists")

    async def create(self, user: User) -> User:
        self._check_email_free(user)
        user_id = self._next_id
        self._next_id += 1
        # Mimic the database: assign the id and the creation timestamp.
        stored = replace(user, id=user_id, created_at=datetime.now(UTC))
        self.users[user_id] = stored
        return stored

    async def update(self, user: User) -> User:
        if user.id is None or user.id not in self.users:
            raise UserNotFoundError(f"User {user.id} not found")
        self._check_email_free(user)
        self.users[user.id] = user
        return user

    async def list_active(self, *, offset: int = 0, limit: int = 100) -> list[User]:
        active = [u for u in self.users.values() if u.is_active]
        return active[offset : offset + limit]


class FakeUnitOfWork:
    def __init__(self) -> None:
        self.commits = 0

    async def commit(self) -> None:
        self.commits += 1

    async def rollback(self) -> None:
        pass


@pytest.fixture
def user_repository() -> InMemoryUserRepository:
    return InMemoryUserRepository()


@pytest.fixture
def uow() -> FakeUnitOfWork:
    return FakeUnitOfWork()


@pytest.fixture
def user_service(user_repository: InMemoryUserRepository, uow: FakeUnitOfWork) -> UserService:
    return UserService(user_repository=user_repository, uow=uow)


@pytest.fixture
async def client(user_service: UserService) -> AsyncIterator[AsyncClient]:
    """HTTP client whose routes use the fake-backed service."""
    app.dependency_overrides[get_user_service] = lambda: user_service
    try:
        async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
            yield c
    finally:
        # Remove only this fixture's override; leave any others in place.
        app.dependency_overrides.pop(get_user_service, None)
```

### Unit Tests (Domain Layer)

```python
# tests/domain/modules/user/test_entity.py
import pytest

from src.domain.modules.user.entity import User
from src.domain.modules.user.exceptions import UserAlreadyInactiveError


def test_user_deactivation():
    """Test user deactivation business rule."""
    user = User(id=1, name="Test User", email="test@example.com")

    user.deactivate()
    assert user.is_active is False


def test_user_already_inactive_raises_error():
    """Test deactivating already inactive user raises error."""
    user = User(id=1, name="Test User", email="test@example.com", is_active=False)

    with pytest.raises(UserAlreadyInactiveError):
        user.deactivate()
```

### Service Tests (Infrastructure Layer)

```python
# tests/infra/services/test_user_service.py
import pytest

from src.domain.modules.user.exceptions import UserAlreadyExistsError


async def test_register_user_success(user_service, uow):
    """Test successful user registration."""
    user = await user_service.register_user(name="Test User", email="Test@Example.com")

    assert user.id == 1
    assert user.email == "test@example.com"
    assert uow.commits == 1


async def test_register_user_already_exists(user_service, uow):
    """Test registering existing user raises error and does not commit."""
    await user_service.register_user(name="Existing User", email="test@example.com")

    with pytest.raises(UserAlreadyExistsError):
        await user_service.register_user(name="Test User", email="test@example.com")
    assert uow.commits == 1
```

### Integration Tests (API Layer)

```python
# tests/api/test_users.py
async def test_create_user_endpoint(client):
    """Test user creation endpoint."""
    response = await client.post(
        "/v1/users/",
        json={"name": "Test User", "email": "test@example.com"},
    )

    assert response.status_code == 201
    data = response.json()
    assert data["email"] == "test@example.com"
    assert data["name"] == "Test User"


async def test_create_duplicate_user_returns_409(client):
    """Test creating duplicate user returns conflict."""
    user_data = {"name": "Test User", "email": "test@example.com"}

    await client.post("/v1/users/", json=user_data)
    response = await client.post("/v1/users/", json=user_data)
    assert response.status_code == 409


async def test_get_missing_user_returns_404(client):
    response = await client.get("/v1/users/999")
    assert response.status_code == 404
```

Test the real `UserRepository` separately against a PostgreSQL test database (not SQLite), including the unique-constraint path and rollback. Build its schema with Alembic (see Database Migrations).

## Database Session Management

```python
# src/infra/database/alchemist/session.py
from collections.abc import AsyncIterator
from typing import Protocol

from sqlalchemy.ext.asyncio import (
    AsyncSession,
    create_async_engine,
    async_sessionmaker,
)

from src.config.settings import app_settings

# Engine configuration
engine = create_async_engine(
    app_settings.DATABASE_URL,
    echo=app_settings.DEBUG,
    pool_size=app_settings.DB_POOL_SIZE,
    max_overflow=app_settings.DB_MAX_OVERFLOW,
    pool_recycle=3600,
)

# Session factory
AsyncSessionLocal = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,
    autoflush=False,
)


async def get_session() -> AsyncIterator[AsyncSession]:
    """FastAPI dependency: one database session per request.

    Does not commit. The service commits when its use case succeeds;
    anything not committed is rolled back when the session closes.
    """
    async with AsyncSessionLocal() as session:
        yield session


class UnitOfWork(Protocol):
    """What a service needs to end a transaction. AsyncSession satisfies it."""

    async def commit(self) -> None: ...

    async def rollback(self) -> None: ...
```

**One transaction owner:** repositories call `flush()`, services call `commit()`, and `get_session` never commits. Do not commit in the cleanup code of a `yield` dependency: that code can run after the response has been sent, so the client could get a success response for a transaction that then fails.

**When a flush or commit fails,** the session's transaction is broken. Let the exception propagate: the request ends and closing the session rolls it back. If a service catches the error and wants to keep using the session, it must call `await uow.rollback()` first.

## Database Migrations (Alembic)

Alembic lives at the project root: `alembic.ini` and `alembic/`. The schema changes only through migrations; the application never calls `Base.metadata.create_all()`.

### Let Alembic see every model

Autogenerate compares the database with `Base.metadata`, and a table is in that metadata only if its model class has been imported. Define or import every ORM model in `src/infra/database/alchemist/models.py`, and have `env.py` import that module:

```python
# alembic/env.py (relevant parts; the rest is the async template: alembic init -t async)
from alembic import context

from src.config.settings import app_settings
from src.infra.database.alchemist.models import Base  # registers every ORM model

config = context.config
# Double any "%": alembic.ini values go through configparser interpolation.
config.set_main_option("sqlalchemy.url", app_settings.DATABASE_URL.replace("%", "%%"))
target_metadata = Base.metadata
```

A model that is not imported looks deleted: autogenerate writes a `drop_table` for it.

### Constraint names

`Base.metadata` has a naming convention (see `models.py` above), so constraints get predictable names instead of database-generated ones. Code can depend on them: the repository's duplicate-email check matches `uq_users_email`, so confirm that name appears in the migration that creates it. Adopt the convention before the first migration; constraints that already exist keep their old names.

### Workflow

1. Change the ORM model.
2. Generate: `uv run alembic revision --autogenerate -m "add is_active to users"`.
3. Review the generated file. Autogenerate misreads renames (it sees a drop plus an add, which loses data) and can miss changes to server defaults, some column types and enum values. Data changes are never generated.
4. Apply: `uv run alembic upgrade head`. Then prove the downgrade works: `uv run alembic downgrade -1` and upgrade again.
5. Commit the migration together with the model change.

Rules:

- Never edit a migration that has run anywhere but your own machine; add a new one.
- Migrations do not import ORM models, entities or services: those change later, and old migrations must keep working. Use `op`, `sa.table()` and `op.execute()` for data changes.
- Run `alembic upgrade head` as a deploy step before the new version starts, not in the app's lifespan, where several instances would race to migrate.
- In CI, run `alembic upgrade head` and then `alembic check`, which fails when the models have changes that no migration covers.

### Test database

Build the integration-test schema with the real migrations, not `create_all()`, so the tests also prove the migrations work:

```python
# tests/conftest.py (add for repository integration tests)
import pytest
from alembic import command
from alembic.config import Config


@pytest.fixture(scope="session")
def migrated_database() -> None:
    """Apply every migration to the test database once per test run.

    DATABASE_URL must point at a dedicated test database. The fixture is sync
    on purpose: env.py calls asyncio.run(), which fails inside a running event loop.
    """
    command.upgrade(Config("alembic.ini"), "head")
```

## Configuration Management

```python
# src/config/settings.py
from pydantic_settings import BaseSettings, SettingsConfigDict

class AppSettings(BaseSettings):
    """Application configuration from environment variables."""

    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=True,
    )

    # Application
    APP_NAME: str = "FastAPI Clean Architecture"
    DEBUG: bool = False
    API_VERSION: str = "v1"

    # Database
    DATABASE_URL: str
    DB_POOL_SIZE: int = 10
    DB_MAX_OVERFLOW: int = 20

    # Redis
    REDIS_URL: str = "redis://localhost:6379/0"
    REDIS_TTL: int = 3600

    # Security
    JWT_SECRET_KEY: str
    JWT_ALGORITHM: str = "HS256"  # symmetric, signed with JWT_SECRET_KEY
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 60

    # CORS: list trusted origins explicitly per environment. Never combine
    # "*" with credentials.
    CORS_ORIGINS: list[str] = []
    CORS_CREDENTIALS: bool = True

app_settings = AppSettings()
```

## Main Application Setup

```python
# src/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from src.config.settings import app_settings
from src.api.path import users, auth

def create_app() -> FastAPI:
    """Create and configure FastAPI application."""

    # Create app
    app = FastAPI(
        title=app_settings.APP_NAME,
        version=app_settings.API_VERSION,
        debug=app_settings.DEBUG,
    )

    # CORS middleware
    app.add_middleware(
        CORSMiddleware,
        allow_origins=app_settings.CORS_ORIGINS,
        allow_credentials=app_settings.CORS_CREDENTIALS,
        allow_methods=["*"],
        allow_headers=["*"],
    )

    # Include routers
    app.include_router(users.router)
    app.include_router(auth.router)

    return app

app = create_app()

@app.get("/health")
async def health_check():
    """Health check endpoint."""
    return {"status": "healthy"}
```

## Best Practices Checklist

### Architecture
- ✅ Domain layer has NO dependencies on API or Infrastructure
- ✅ All database logic encapsulated in repositories
- ✅ Business logic lives in domain entities and services
- ✅ Infrastructure implements domain interfaces
- ✅ API layer only handles HTTP concerns

### Dependency Injection
- ✅ Use FastAPI's `Depends` with an `Annotated` alias per dependency
- ✅ Build repositories and services in dependency functions (`src/config/dependency.py`)
- ✅ Type dependencies as interfaces (Protocols), not concrete implementations
- ✅ One database session per request; never share a session across requests
- ✅ Override dependencies in tests with `app.dependency_overrides`

### Database
- ✅ Use SQLAlchemy 2.0 async patterns
- ✅ Separate ORM models from domain entities
- ✅ Implement mapper methods (`_to_entity`)
- ✅ Use connection pooling
- ✅ One transaction owner: repositories `flush()`, services `commit()`, the session dependency never commits
- ✅ Enforce uniqueness with database constraints, not only with existence checks
- ✅ Schema changes only through Alembic migrations; review every autogenerated migration
- ✅ Timezone-aware timestamps generated by the database (`server_default=func.now()`)

### Testing
- ✅ Test every business rule, edge case and failure path; use coverage to find gaps, not as the goal
- ✅ Use in-memory fake repositories in service tests
- ✅ Use `dependency_overrides` in API tests
- ✅ Integration tests for endpoints
- ✅ Separate test database for integration tests

### Naming Conventions
- ✅ Entities: PascalCase (`User`, `Order`)
- ✅ Services: `I{Name}Service` (interface), `{Name}Service` (implementation)
- ✅ Repositories: `I{Name}Repository` (interface), `{Name}Repository` (implementation)
- ✅ DTOs: `{Name}Request`, `{Name}Response`

### Error Handling
- ✅ Domain exceptions for business rule violations
- ✅ HTTP exceptions at API layer only
- ✅ Proper status codes (400, 404, 409, 500)
- ✅ Meaningful error messages
- ✅ Expected domain errors translated to HTTP errors in routes, consistently
- ✅ Unexpected errors left to FastAPI's default handling (500)

## Common Pitfalls to Avoid

1. **Importing Infrastructure in Domain**
   - ❌ Never import SQLAlchemy models in domain layer
   - ✅ Use mapper functions to convert between layers

2. **Business Logic in API Layer**
   - ❌ Don't hand-write input checks or business rules in endpoints
   - ✅ Input validation belongs in Pydantic schemas; business rules belong in services or entities

3. **Tight Coupling**
   - ❌ Don't instantiate dependencies directly
   - ✅ Use dependency injection everywhere

4. **Anemic Entities**
   - ❌ Don't use entities as plain data containers
   - ✅ Put behavior and validation in entities

5. **Repository Leakage**
   - ❌ Don't expose SQLAlchemy queries outside repositories
   - ✅ Return domain entities only

6. **Improper Transaction Management**
   - ❌ Don't commit/rollback in repositories, and never commit in endpoints
   - ✅ Manage transactions in services: repositories only `flush()`

## Migration Guide (Legacy → Clean Architecture)

### Step 1: Create Domain Layer
1. Extract business entities from database models
2. Define repository interfaces
3. Define service interfaces
4. Move business logic to entities/services

### Step 2: Create Infrastructure Layer
1. Implement repositories with SQLAlchemy
2. Create service implementations
3. Keep database models separate from entities

### Step 3: Refactor API Layer
1. Create request/response DTOs
2. Update endpoints to use services
3. Remove direct database access
4. Add dependency injection

### Step 4: Testing
1. Write unit tests for domain layer
2. Add service tests with in-memory fake repositories
3. Create integration tests for endpoints
4. Cover every business rule and failure path

## References

- [Clean Architecture by Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [SQLAlchemy 2.0](https://docs.sqlalchemy.org/en/20/)
- [Alembic](https://alembic.sqlalchemy.org/)
- [Pydantic](https://docs.pydantic.dev/)
