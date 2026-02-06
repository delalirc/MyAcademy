# 🐍 Project 3: Custom ORM

## Overview
Build a lightweight Object-Relational Mapper from scratch using metaclasses, descriptors, and connection pooling. Support SQLite and PostgreSQL.

## Learning Objectives
- Master metaclasses and class creation
- Implement descriptor protocol
- Build connection pooling
- Design fluent query APIs
- Handle database migrations

## Requirements

### Functional Requirements
1. Model definition with typed fields
2. CRUD operations (Create, Read, Update, Delete)
3. Query builder with chainable methods
4. Relationship support (ForeignKey, OneToMany)
5. Connection pooling
6. Simple migrations
7. Transaction support

### Technical Requirements
- Use metaclasses for model registration
- Use descriptors for field access
- Support SQLite (built-in) and PostgreSQL (psycopg2)
- Type hints throughout
- Lazy loading for relationships

## Project Structure

```
mini_orm/
├── __init__.py
├── fields.py          # Field descriptors
├── models.py          # Base model and metaclass
├── query.py           # Query builder
├── connection.py      # Connection pooling
├── engine.py          # Database engine abstraction
├── migrations.py      # Schema migrations
├── relationships.py   # ForeignKey, etc.
└── examples/
    └── blog.py
```

## Implementation Guide

### Step 1: Field Descriptors (45 min)

```python
# fields.py
from typing import Any, Optional, Type, TypeVar, Generic
from dataclasses import dataclass
from abc import ABC, abstractmethod

T = TypeVar('T')

@dataclass
class FieldInfo:
    name: str
    column_name: str
    field_type: Type
    primary_key: bool = False
    nullable: bool = True
    default: Any = None
    unique: bool = False

class Field(Generic[T]):
    """Base field descriptor."""
    
    python_type: Type = object
    sql_type: str = "TEXT"
    
    def __init__(
        self,
        primary_key: bool = False,
        nullable: bool = True,
        default: Any = None,
        unique: bool = False,
        column_name: Optional[str] = None,
    ):
        self.primary_key = primary_key
        self.nullable = nullable
        self.default = default
        self.unique = unique
        self._column_name = column_name
        self._name: str = ""
        self._owner: Optional[Type] = None
    
    def __set_name__(self, owner: Type, name: str):
        self._name = name
        self._owner = owner
        if not self._column_name:
            self._column_name = name
    
    def __get__(self, obj, objtype=None) -> T:
        if obj is None:
            return self  # Class access
        return obj.__dict__.get(self._name, self.default)
    
    def __set__(self, obj, value: T):
        if value is not None:
            value = self.python_type(value)
        obj.__dict__[self._name] = value
    
    @property
    def info(self) -> FieldInfo:
        return FieldInfo(
            name=self._name,
            column_name=self._column_name,
            field_type=self.python_type,
            primary_key=self.primary_key,
            nullable=self.nullable,
            default=self.default,
            unique=self.unique,
        )
    
    def to_sql_definition(self) -> str:
        """Generate SQL column definition."""
        parts = [self._column_name, self.sql_type]
        
        if self.primary_key:
            parts.append("PRIMARY KEY")
        if not self.nullable:
            parts.append("NOT NULL")
        if self.unique:
            parts.append("UNIQUE")
        if self.default is not None:
            parts.append(f"DEFAULT {self._sql_default()}")
        
        return " ".join(parts)
    
    def _sql_default(self) -> str:
        if isinstance(self.default, str):
            return f"'{self.default}'"
        return str(self.default)
    
    def to_python(self, value: Any) -> T:
        """Convert database value to Python."""
        if value is None:
            return None
        return self.python_type(value)
    
    def to_database(self, value: T) -> Any:
        """Convert Python value to database."""
        return value


class IntegerField(Field[int]):
    python_type = int
    sql_type = "INTEGER"


class StringField(Field[str]):
    python_type = str
    
    def __init__(self, max_length: int = 255, **kwargs):
        super().__init__(**kwargs)
        self.max_length = max_length
        self.sql_type = f"VARCHAR({max_length})"


class TextField(Field[str]):
    python_type = str
    sql_type = "TEXT"


class FloatField(Field[float]):
    python_type = float
    sql_type = "REAL"


class BooleanField(Field[bool]):
    python_type = bool
    sql_type = "BOOLEAN"
    
    def to_database(self, value: bool) -> int:
        return 1 if value else 0
    
    def to_python(self, value: Any) -> bool:
        return bool(value)


class DateTimeField(Field):
    sql_type = "TIMESTAMP"
    
    def to_python(self, value: Any):
        from datetime import datetime
        if isinstance(value, datetime):
            return value
        if isinstance(value, str):
            return datetime.fromisoformat(value)
        return value
    
    def to_database(self, value) -> str:
        if value is None:
            return None
        return value.isoformat()


class AutoField(IntegerField):
    """Auto-incrementing primary key."""
    sql_type = "INTEGER PRIMARY KEY AUTOINCREMENT"
    
    def __init__(self):
        super().__init__(primary_key=True, nullable=False)
    
    def to_sql_definition(self) -> str:
        return f"{self._column_name} {self.sql_type}"
```

### Step 2: Model Metaclass (60 min)

```python
# models.py
from typing import Dict, List, Optional, Type, TypeVar, Any
from .fields import Field, AutoField, FieldInfo
from .query import QuerySet

M = TypeVar('M', bound='Model')

class ModelMeta(type):
    """Metaclass for Model classes."""
    
    _registry: Dict[str, Type['Model']] = {}
    
    def __new__(mcs, name: str, bases: tuple, namespace: dict):
        # Don't process the base Model class
        if name == 'Model':
            return super().__new__(mcs, name, bases, namespace)
        
        # Collect fields from class and bases
        fields: Dict[str, Field] = {}
        
        for base in reversed(bases):
            if hasattr(base, '_fields'):
                fields.update(base._fields)
        
        for key, value in namespace.items():
            if isinstance(value, Field):
                fields[key] = value
        
        # Add auto primary key if none defined
        has_pk = any(f.primary_key for f in fields.values())
        if not has_pk:
            fields['id'] = AutoField()
            namespace['id'] = fields['id']
        
        namespace['_fields'] = fields
        namespace['_table_name'] = namespace.get('_table_name', name.lower() + 's')
        
        cls = super().__new__(mcs, name, bases, namespace)
        
        # Set field names
        for field_name, field in fields.items():
            field.__set_name__(cls, field_name)
        
        # Register model
        mcs._registry[name] = cls
        
        return cls
    
    @property
    def objects(cls) -> 'QuerySet':
        """Return a QuerySet for this model."""
        return QuerySet(cls)


class Model(metaclass=ModelMeta):
    """Base model class."""
    
    _fields: Dict[str, Field]
    _table_name: str
    _engine: Optional['Engine'] = None
    
    def __init__(self, **kwargs):
        for field_name, field in self._fields.items():
            value = kwargs.get(field_name, field.default)
            setattr(self, field_name, value)
        
        self._persisted = False
    
    @classmethod
    def set_engine(cls, engine: 'Engine'):
        """Set the database engine for all models."""
        Model._engine = engine
    
    @classmethod
    def create_table(cls) -> str:
        """Generate CREATE TABLE SQL."""
        columns = []
        for field in cls._fields.values():
            columns.append(field.to_sql_definition())
        
        return f"CREATE TABLE IF NOT EXISTS {cls._table_name} (\n  " + \
               ",\n  ".join(columns) + "\n)"
    
    @classmethod
    def drop_table(cls) -> str:
        """Generate DROP TABLE SQL."""
        return f"DROP TABLE IF EXISTS {cls._table_name}"
    
    def save(self) -> 'Model':
        """Save model to database."""
        if self._persisted:
            return self._update()
        return self._insert()
    
    def _insert(self) -> 'Model':
        """Insert new record."""
        fields = []
        values = []
        placeholders = []
        
        for name, field in self._fields.items():
            if isinstance(field, AutoField):
                continue
            value = getattr(self, name)
            if value is not None or not field.nullable:
                fields.append(field._column_name)
                values.append(field.to_database(value))
                placeholders.append('?')
        
        sql = f"INSERT INTO {self._table_name} ({', '.join(fields)}) " \
              f"VALUES ({', '.join(placeholders)})"
        
        cursor = self._engine.execute(sql, values)
        
        # Get the auto-generated ID
        pk_field = next((f for f in self._fields.values() if f.primary_key), None)
        if pk_field and isinstance(pk_field, AutoField):
            setattr(self, pk_field._name, cursor.lastrowid)
        
        self._persisted = True
        return self
    
    def _update(self) -> 'Model':
        """Update existing record."""
        pk_field = next(f for f in self._fields.values() if f.primary_key)
        pk_value = getattr(self, pk_field._name)
        
        sets = []
        values = []
        
        for name, field in self._fields.items():
            if field.primary_key:
                continue
            sets.append(f"{field._column_name} = ?")
            values.append(field.to_database(getattr(self, name)))
        
        values.append(pk_value)
        
        sql = f"UPDATE {self._table_name} SET {', '.join(sets)} " \
              f"WHERE {pk_field._column_name} = ?"
        
        self._engine.execute(sql, values)
        return self
    
    def delete(self) -> None:
        """Delete record from database."""
        pk_field = next(f for f in self._fields.values() if f.primary_key)
        pk_value = getattr(self, pk_field._name)
        
        sql = f"DELETE FROM {self._table_name} WHERE {pk_field._column_name} = ?"
        self._engine.execute(sql, [pk_value])
        self._persisted = False
    
    @classmethod
    def _from_row(cls, row: tuple, columns: List[str]) -> 'Model':
        """Create model instance from database row."""
        data = dict(zip(columns, row))
        instance = cls()
        
        for name, field in cls._fields.items():
            if field._column_name in data:
                value = field.to_python(data[field._column_name])
                setattr(instance, name, value)
        
        instance._persisted = True
        return instance
    
    def __repr__(self) -> str:
        pk_field = next((f for f in self._fields.values() if f.primary_key), None)
        pk_value = getattr(self, pk_field._name) if pk_field else None
        return f"<{self.__class__.__name__} {pk_value}>"
```

### Step 3: Query Builder (60 min)

```python
# query.py
from typing import List, Optional, Any, Type, TypeVar, Iterator, Tuple
from dataclasses import dataclass
from enum import Enum

M = TypeVar('M', bound='Model')

class Operator(Enum):
    EQ = "="
    NE = "!="
    LT = "<"
    LE = "<="
    GT = ">"
    GE = ">="
    LIKE = "LIKE"
    IN = "IN"
    IS_NULL = "IS NULL"
    IS_NOT_NULL = "IS NOT NULL"

@dataclass
class WhereClause:
    field: str
    operator: Operator
    value: Any

class Q:
    """Query expression for complex filters."""
    
    def __init__(self, **kwargs):
        self.conditions: List[WhereClause] = []
        self._parse_kwargs(kwargs)
    
    def _parse_kwargs(self, kwargs: dict):
        for key, value in kwargs.items():
            parts = key.split('__')
            field = parts[0]
            
            if len(parts) == 1:
                op = Operator.EQ
            else:
                op_map = {
                    'eq': Operator.EQ,
                    'ne': Operator.NE,
                    'lt': Operator.LT,
                    'le': Operator.LE,
                    'lte': Operator.LE,
                    'gt': Operator.GT,
                    'ge': Operator.GE,
                    'gte': Operator.GE,
                    'like': Operator.LIKE,
                    'contains': Operator.LIKE,
                    'in': Operator.IN,
                    'isnull': Operator.IS_NULL,
                }
                op = op_map.get(parts[1], Operator.EQ)
                
                # Handle contains -> LIKE %value%
                if parts[1] == 'contains':
                    value = f'%{value}%'
            
            self.conditions.append(WhereClause(field, op, value))
    
    def __and__(self, other: 'Q') -> 'Q':
        result = Q()
        result.conditions = self.conditions + other.conditions
        return result


class QuerySet:
    """Chainable query builder."""
    
    def __init__(self, model: Type[M]):
        self.model = model
        self._where: List[WhereClause] = []
        self._order_by: List[Tuple[str, bool]] = []  # (field, descending)
        self._limit: Optional[int] = None
        self._offset: Optional[int] = None
        self._select_fields: Optional[List[str]] = None
    
    def _clone(self) -> 'QuerySet':
        """Create a copy of this queryset."""
        qs = QuerySet(self.model)
        qs._where = self._where.copy()
        qs._order_by = self._order_by.copy()
        qs._limit = self._limit
        qs._offset = self._offset
        qs._select_fields = self._select_fields
        return qs
    
    def filter(self, *args, **kwargs) -> 'QuerySet':
        """Filter results."""
        qs = self._clone()
        
        # Handle Q objects
        for arg in args:
            if isinstance(arg, Q):
                qs._where.extend(arg.conditions)
        
        # Handle keyword arguments
        q = Q(**kwargs)
        qs._where.extend(q.conditions)
        
        return qs
    
    def exclude(self, **kwargs) -> 'QuerySet':
        """Exclude results matching criteria."""
        qs = self._clone()
        for key, value in kwargs.items():
            parts = key.split('__')
            field = parts[0]
            qs._where.append(WhereClause(field, Operator.NE, value))
        return qs
    
    def order_by(self, *fields: str) -> 'QuerySet':
        """Order results."""
        qs = self._clone()
        for field in fields:
            if field.startswith('-'):
                qs._order_by.append((field[1:], True))
            else:
                qs._order_by.append((field, False))
        return qs
    
    def limit(self, count: int) -> 'QuerySet':
        """Limit number of results."""
        qs = self._clone()
        qs._limit = count
        return qs
    
    def offset(self, count: int) -> 'QuerySet':
        """Skip first N results."""
        qs = self._clone()
        qs._offset = count
        return qs
    
    def only(self, *fields: str) -> 'QuerySet':
        """Select only specific fields."""
        qs = self._clone()
        qs._select_fields = list(fields)
        return qs
    
    def _build_sql(self) -> Tuple[str, List[Any]]:
        """Build SQL query and parameters."""
        # SELECT clause
        if self._select_fields:
            columns = ', '.join(self._select_fields)
        else:
            columns = '*'
        
        sql = f"SELECT {columns} FROM {self.model._table_name}"
        params = []
        
        # WHERE clause
        if self._where:
            conditions = []
            for clause in self._where:
                field = self.model._fields.get(clause.field)
                col_name = field._column_name if field else clause.field
                
                if clause.operator == Operator.IS_NULL:
                    if clause.value:
                        conditions.append(f"{col_name} IS NULL")
                    else:
                        conditions.append(f"{col_name} IS NOT NULL")
                elif clause.operator == Operator.IN:
                    placeholders = ', '.join('?' for _ in clause.value)
                    conditions.append(f"{col_name} IN ({placeholders})")
                    params.extend(clause.value)
                else:
                    conditions.append(f"{col_name} {clause.operator.value} ?")
                    params.append(clause.value)
            
            sql += " WHERE " + " AND ".join(conditions)
        
        # ORDER BY clause
        if self._order_by:
            orders = []
            for field, desc in self._order_by:
                f = self.model._fields.get(field)
                col_name = f._column_name if f else field
                orders.append(f"{col_name} {'DESC' if desc else 'ASC'}")
            sql += " ORDER BY " + ", ".join(orders)
        
        # LIMIT/OFFSET
        if self._limit:
            sql += f" LIMIT {self._limit}"
        if self._offset:
            sql += f" OFFSET {self._offset}"
        
        return sql, params
    
    def _execute(self) -> List[M]:
        """Execute query and return results."""
        sql, params = self._build_sql()
        cursor = self.model._engine.execute(sql, params)
        columns = [desc[0] for desc in cursor.description]
        
        return [self.model._from_row(row, columns) for row in cursor.fetchall()]
    
    def all(self) -> List[M]:
        """Get all results."""
        return self._execute()
    
    def first(self) -> Optional[M]:
        """Get first result."""
        results = self.limit(1)._execute()
        return results[0] if results else None
    
    def get(self, **kwargs) -> M:
        """Get single result or raise."""
        results = self.filter(**kwargs)._execute()
        if not results:
            raise self.model.DoesNotExist(f"No {self.model.__name__} found")
        if len(results) > 1:
            raise self.model.MultipleObjectsReturned(
                f"Multiple {self.model.__name__} found"
            )
        return results[0]
    
    def count(self) -> int:
        """Count results."""
        sql = f"SELECT COUNT(*) FROM {self.model._table_name}"
        params = []
        
        if self._where:
            conditions = []
            for clause in self._where:
                field = self.model._fields.get(clause.field)
                col_name = field._column_name if field else clause.field
                conditions.append(f"{col_name} {clause.operator.value} ?")
                params.append(clause.value)
            sql += " WHERE " + " AND ".join(conditions)
        
        cursor = self.model._engine.execute(sql, params)
        return cursor.fetchone()[0]
    
    def exists(self) -> bool:
        """Check if any results exist."""
        return self.count() > 0
    
    def delete(self) -> int:
        """Delete all matching records."""
        sql = f"DELETE FROM {self.model._table_name}"
        params = []
        
        if self._where:
            conditions = []
            for clause in self._where:
                field = self.model._fields.get(clause.field)
                col_name = field._column_name if field else clause.field
                conditions.append(f"{col_name} {clause.operator.value} ?")
                params.append(clause.value)
            sql += " WHERE " + " AND ".join(conditions)
        
        cursor = self.model._engine.execute(sql, params)
        return cursor.rowcount
    
    def __iter__(self) -> Iterator[M]:
        return iter(self._execute())
    
    def __len__(self) -> int:
        return self.count()
```

### Step 4: Database Engine & Connection Pool (45 min)

```python
# engine.py
import sqlite3
from typing import Any, List, Optional
from queue import Queue, Empty
from threading import Lock
from contextlib import contextmanager

class ConnectionPool:
    """Thread-safe connection pool."""
    
    def __init__(self, database: str, pool_size: int = 5):
        self.database = database
        self.pool_size = pool_size
        self._pool: Queue = Queue(maxsize=pool_size)
        self._lock = Lock()
        self._created = 0
    
    def _create_connection(self):
        """Create a new database connection."""
        conn = sqlite3.connect(self.database, check_same_thread=False)
        conn.row_factory = sqlite3.Row
        return conn
    
    def acquire(self):
        """Get a connection from the pool."""
        try:
            return self._pool.get_nowait()
        except Empty:
            with self._lock:
                if self._created < self.pool_size:
                    self._created += 1
                    return self._create_connection()
            # Pool is full, wait for available connection
            return self._pool.get(timeout=30)
    
    def release(self, conn):
        """Return a connection to the pool."""
        try:
            self._pool.put_nowait(conn)
        except:
            conn.close()
    
    def close_all(self):
        """Close all connections."""
        while not self._pool.empty():
            try:
                conn = self._pool.get_nowait()
                conn.close()
            except Empty:
                break


class Engine:
    """Database engine abstraction."""
    
    def __init__(self, database: str = ':memory:', pool_size: int = 5):
        self.database = database
        self.pool = ConnectionPool(database, pool_size)
        self._connection = None
    
    @contextmanager
    def connection(self):
        """Context manager for connection."""
        conn = self.pool.acquire()
        try:
            yield conn
        finally:
            self.pool.release(conn)
    
    def execute(self, sql: str, params: Optional[List[Any]] = None):
        """Execute SQL and return cursor."""
        with self.connection() as conn:
            cursor = conn.cursor()
            cursor.execute(sql, params or [])
            conn.commit()
            return cursor
    
    @contextmanager
    def transaction(self):
        """Transaction context manager."""
        with self.connection() as conn:
            try:
                yield conn
                conn.commit()
            except Exception:
                conn.rollback()
                raise
    
    def create_tables(self, *models):
        """Create tables for given models."""
        for model in models:
            sql = model.create_table()
            self.execute(sql)
    
    def close(self):
        """Close the engine and all connections."""
        self.pool.close_all()
```

### Step 5: Example Usage

```python
# examples/blog.py
from mini_orm import Engine, Model
from mini_orm.fields import StringField, TextField, IntegerField, DateTimeField, BooleanField
from datetime import datetime

# Define models
class User(Model):
    _table_name = 'users'
    
    username = StringField(max_length=100, unique=True, nullable=False)
    email = StringField(max_length=255, unique=True, nullable=False)
    is_active = BooleanField(default=True)
    created_at = DateTimeField(default=datetime.now)

class Post(Model):
    _table_name = 'posts'
    
    title = StringField(max_length=200, nullable=False)
    content = TextField()
    author_id = IntegerField(nullable=False)
    published = BooleanField(default=False)
    created_at = DateTimeField(default=datetime.now)

# Setup
engine = Engine('blog.db')
Model.set_engine(engine)
engine.create_tables(User, Post)

# Create users
user = User(username='alice', email='alice@example.com')
user.save()

bob = User(username='bob', email='bob@example.com')
bob.save()

# Create posts
post = Post(title='Hello World', content='My first post!', author_id=user.id)
post.save()

# Query examples
all_users = User.objects.all()
print(f"Users: {all_users}")

# Filter
active_users = User.objects.filter(is_active=True).all()

# Complex queries
from mini_orm.query import Q
posts = Post.objects.filter(
    Q(published=True) & Q(author_id=user.id)
).order_by('-created_at').limit(10).all()

# Count and exists
user_count = User.objects.count()
has_posts = Post.objects.filter(author_id=user.id).exists()

# Update
user.email = 'newemail@example.com'
user.save()

# Delete
Post.objects.filter(published=False).delete()
```

## Key Concepts Demonstrated

- **Metaclasses** - Class creation and registration
- **Descriptors** - `__get__`, `__set__`, `__set_name__`
- **Connection pooling** - Thread-safe resource management
- **Fluent API** - Method chaining patterns
- **SQL generation** - Building safe parameterized queries
