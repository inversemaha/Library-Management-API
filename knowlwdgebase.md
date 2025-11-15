# Library Management API - Knowledge Base

## 🚀 **ASGI app**
**Asynchronous Server Gateway Interface Application**

ASGI is the asynchronous successor to WSGI, designed for modern Python web applications that need to handle concurrent requests efficiently.

**In our project:**
```python
from fastapi import FastAPI
app = FastAPI()  # Creates an ASGI application
```

**Key Benefits:**
- Handles multiple requests concurrently without blocking
- Supports WebSockets and real-time features
- Better performance for I/O-bound operations like database queries
- Modern protocol support (HTTP/2, WebSockets)

---

## 🗄️ **create_engine**
**SQLAlchemy Database Engine Factory**

The Engine is the core interface to the database, managing connections and providing the foundation for all database operations.

**Implementation:**
```python
from sqlalchemy import create_engine
db_url = "postgresql://postgres:1@localhost:5432/maha_library_db"
engine = create_engine(db_url)
```

**Purpose:**
- Manages database connection pool
- Handles different SQL dialects (PostgreSQL, MySQL, SQLite)
- Provides transaction management
- Lazy connection creation (connects only when needed)

---

## 🏭 **sessionmaker**
**Database Session Factory**

Creates database sessions that represent a workspace for database operations and transaction management.

**Configuration:**
```python
from sqlalchemy.orm import sessionmaker
SessionLocal = sessionmaker(autoflush=False, autocommit=False, bind=engine)
```

**Parameters Explained:**
- `autoflush=False`: Manual control over when changes sync to database
- `autocommit=False`: Requires explicit commit for transactions
- `bind=engine`: Links to our database engine

**Usage Pattern:**
```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

---

## 📋 **declarative**
**SQLAlchemy Declarative Base**

Creates a base class that maintains a registry of model classes and their corresponding database tables.

**Setup:**
```python
from sqlalchemy.ext.declarative import declarative_base
Base = declarative_base()
```

**Benefits:**
- Provides metaclass functionality for ORM models
- Maintains table registry for relationships
- Enables automatic table creation
- Works with Alembic for migrations

---

## 🏗️ **Product(Base)**
**ORM Model Inheritance Pattern**

All database models inherit from the Base class, making them SQLAlchemy ORM models with full database mapping capabilities.

**Example Pattern:**
```python
class Book(Base):
    __tablename__ = "books"
    
    id = Column(Integer, primary_key=True, index=True)
    title = Column(String, nullable=False)
    author_id = Column(Integer, ForeignKey("authors.id"))
```

**What it provides:**
- Automatic table mapping from class to database table
- Column definitions with types and constraints
- Primary key and foreign key relationships
- Index creation for query optimization

---

## 🔗 **back_populates**
**Bidirectional Relationship Navigation**

Creates two-way relationships between models, allowing navigation from both sides of a relationship.

**Implementation:**
```python
# In Product model
class Product(Base):
    stock_entries = relationship("StockEntry", back_populates="product")

# In StockEntry model  
class StockEntry(Base):
    product = relationship("Product", back_populates="stock_entries")
```

**Advantages:**
- Navigate relationships in both directions
- Automatic synchronization of related objects
- Efficient lazy loading of related data
- Clean, intuitive API for accessing related records

---

## ✅ **constr**
**Pydantic Constrained String Validation**

Provides string validation with specific constraints like length, patterns, and formatting rules.

**Usage Examples:**
```python
from pydantic import BaseModel, constr

class AuthorCreate(BaseModel):
    name: constr(min_length=1, max_length=100)
    country: constr(min_length=2, max_length=50)
```

**Common Constraints:**
- `min_length`/`max_length`: String length validation
- `regex`: Pattern matching with regular expressions
- `strip_whitespace`: Remove leading/trailing spaces
- Input sanitization and data quality assurance

---

## 🔄 **Enables ORM to dict conversion for SQLAlchemy models**
**Pydantic from_attributes Configuration**

Allows automatic conversion from SQLAlchemy model instances to Pydantic model instances for API responses.

**Configuration:**
```python
class BookResponse(BaseModel):
    id: int
    title: str
    author_id: int
    
    class Config:
        from_attributes = True  # Enables ORM conversion
```

**How it works:**
```python
db_book = session.query(Book).first()  # SQLAlchemy model
response = BookResponse.from_orm(db_book)  # Converts to Pydantic
```

**Benefits:**
- Automatic serialization of database objects to JSON
- Type safety and validation for API responses
- Seamless integration between ORM and API layers

---

## ⚙️ **setattr**
**Dynamic Attribute Assignment**

Python built-in function for dynamically setting object attributes, commonly used for flexible model updates.

**Usage in Updates:**
```python
def update_book(book_id: int, book: BookUpdate, db: Session):
    db_book = db.query(Book).filter(Book.id == book_id).first()
    
    for key, value in book.model_dump(exclude_unset=True).items():
        setattr(db_book, key, value)  # Dynamic attribute setting
    
    db.commit()
```

**Advantages:**
- Supports partial updates (PATCH operations)
- Eliminates repetitive field-by-field assignment
- Maintains DRY (Don't Repeat Yourself) principle
- Easy to extend when adding new model fields

---

## ↩️ **db.rollback()**
**Transaction Rollback for Error Recovery**

Reverts all uncommitted changes in the current database transaction, ensuring data integrity when errors occur.

**Error Handling Pattern:**
```python
try:
    db_book = Book(**book.model_dump())
    db.add(db_book)
    db.commit()
    return db_book
except IntegrityError:
    db.rollback()  # Undo all changes
    raise HTTPException(status_code=409, detail="Book already exists")
except Exception:
    db.rollback()  # Ensure clean state
    raise HTTPException(status_code=500, detail="Server error")
```

**Critical for:**
- Maintaining ACID transaction properties
- Preventing partial data corruption
- Clean error recovery
- Database consistency

---

## 📊 **response_model**
**FastAPI Response Schema Definition**

Defines the structure of API responses, enabling automatic serialization, validation, and documentation generation.

**Implementation:**
```python
@router.get("/", response_model=List[BookResponse])
def get_all_books(db: Session = Depends(get_db)):
    books = db.query(Book).all()
    return books  # Auto-converted to BookResponse format

@router.post("/", response_model=BookResponse)  
def create_book(book: BookCreate, db: Session = Depends(get_db)):
    # ... creation logic
    return db_book  # Auto-serialized
```

**Provides:**
- Automatic JSON serialization
- OpenAPI/Swagger documentation generation
- Response validation and type checking
- Field filtering (only include defined fields)
- IDE autocompletion support

---

## 🔗 **FastAPI Relationship**
**Managing Related Data in API Responses**

Pattern for handling and returning related database objects efficiently in FastAPI endpoints.

**Eager Loading Example:**
```python
@router.get("/{book_id}", response_model=BookResponse)
def get_book(book_id: int, db: Session = Depends(get_db)):
    book = (db.query(Book)
            .options(joinedload(Book.author), joinedload(Book.genre))
            .filter(Book.id == book_id)
            .first())
    return book
```

**Schema with Relationships:**
```python
class BookResponse(BaseModel):
    id: int
    title: str
    author: "AuthorResponse | None" = None  # Related object
    genre: "GenreResponse | None" = None    # Related object
    
    class Config:
        from_attributes = True
```

**Key Strategies:**
- **Eager Loading**: Load related data in single query using `joinedload()`
- **Lazy Loading**: Load related data when accessed (separate queries)
- **Forward References**: Handle circular imports with quoted type hints
- **Optional Relationships**: Use `| None` for nullable foreign keys