# Library Management API

[![MIT License](https://img.shields.io/badge/License-MIT-brightgreen.svg)](https://github.com/inversemaha/FastAPI-Mini-Project/blob/main/LICENSE)
[![repo size](https://img.shields.io/github/repo-size/inversemaha/FastAPI-Mini-Project.svg)](https://github.com/inversemaha/FastAPI-Mini-Project)
[![Python](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.121.0-009688.svg)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-336791.svg)](https://www.postgresql.org/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0+-red.svg)](https://www.sqlalchemy.org/)
[![Alembic](https://img.shields.io/badge/Alembic-Migration-orange.svg)](https://alembic.sqlalchemy.org/)
[![Pydantic](https://img.shields.io/badge/Pydantic-2.12+-green.svg)](https://pydantic.dev/)
[![last commit](https://img.shields.io/github/last-commit/inversemaha/FastAPI-Mini-Project.svg)](https://github.com/inversemaha/FastAPI-Mini-Project/commits/main)
[![commit activity](https://img.shields.io/github/commit-activity/y/inversemaha/FastAPI-Mini-Project.svg)](https://github.com/inversemaha/FastAPI-Mini-Project/commits/main)

A comprehensive **Library Management System** built with **FastAPI**, **PostgreSQL**, and **SQLAlchemy**. This RESTful API provides complete functionality for managing authors, genres, books, and borrowing records with advanced features like availability tracking, relationship management, and database migrations.

## 🚀 Features

### Core Functionality
- **Authors Management**: Create, read, update, and delete author records with country information
- **Genres Management**: Organize books by categories/genres
- **Books Management**: Complete book catalog with title, publication year, and copy tracking
- **Borrow Records**: Track book borrowing and return history with borrower information
- **Copy Availability**: Real-time tracking of available vs borrowed copies

### Advanced Features
- **Relationship Management**: Automatic loading of related data (authors, genres)
- **Data Validation**: Comprehensive input validation using Pydantic schemas
- **Database Migrations**: Alembic integration for schema versioning
- **Error Handling**: Proper HTTP status codes and error responses
- **Pagination Support**: Efficient handling of large datasets
- **Business Logic**: Copy availability validation, borrowing constraints

### Technical Features
- **FastAPI Framework**: Modern, fast web framework with automatic API documentation
- **PostgreSQL Database**: Robust relational database with ACID compliance
- **SQLAlchemy ORM**: Object-relational mapping with relationship handling
- **Schema Registry**: Advanced pattern for handling forward references
- **Type Safety**: Full type hints and validation throughout the codebase

## 📋 Prerequisites

- **Python 3.9+**
- **PostgreSQL 12+**
- **pip** (Python package manager)

## 🛠️ Installation

### 1. Clone the Repository
```bash
git clone https://github.com/inversemaha/FastAPI-Mini-Project.git
cd FastAPI-Mini-Project/Library-Management-API
```

### 2. Create Virtual Environment
```bash
# Create virtual environment
python -m venv myenv

# Activate virtual environment
# On Windows:
myenv\Scripts\activate
# On macOS/Linux:
source myenv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Database Setup
```bash
# Create PostgreSQL database
createdb maha_library_db

# Update database connection in app/config/database.py
# Default connection string: postgresql://postgres:1@localhost:5432/maha_library_db
```

### 5. Run Database Migrations
```bash
# Initialize Alembic (if not already done)
alembic init alembic

# Generate migration
alembic revision --autogenerate -m "initial setup"

# Apply migrations
alembic upgrade head
```

## 🚀 Usage

### Starting the Server
```bash
# Start the development server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at:
- **Main API**: http://localhost:8000
- **Interactive Docs**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

### Basic API Usage

#### Authors Endpoint
```bash
# Get all authors
GET /authors?skip=0&limit=10

# Get specific author
GET /authors/{author_id}

# Create new author
POST /authors
{
    "name": "George Orwell",
    "country": "United Kingdom"
}

# Update author
PUT /authors/{author_id}
{
    "name": "George Orwell",
    "country": "UK"
}

# Delete author
DELETE /authors/{author_id}
```

#### Books Endpoint
```bash
# Get all books with availability info
GET /books?skip=0&limit=10

# Get specific book with relationships
GET /books/{book_id}

# Create new book
POST /books
{
    "title": "1984",
    "author_id": 1,
    "genre_id": 1,
    "publication_year": 1949,
    "total_copies": 5
}

# Update book
PUT /books/{book_id}
{
    "title": "Nineteen Eighty-Four",
    "total_copies": 7
}

# Delete book (only if no active borrows)
DELETE /books/{book_id}
```

#### Borrow Records Endpoint
```bash
# Create borrow record
POST /borrow-records
{
    "book_id": 1,
    "borrower_name": "John Doe",
    "borrow_date": "2025-11-15T10:00:00",
    "return_date": null
}

# Mark book as returned
PUT /borrow-records/{record_id}
{
    "return_date": "2025-11-22T10:00:00"
}

# Get all borrow records
GET /borrow-records?skip=0&limit=10
```

## 📊 Database Schema

### Tables
- **authors**: Author information (id, name, country)
- **genres**: Book categories (id, name)
- **books**: Book catalog (id, title, author_id, genre_id, publication_year, total_copies)
- **borrow_records**: Borrowing history (id, book_id, borrower_name, borrow_date, return_date)

### Relationships
- Books ↔ Authors (Many-to-One)
- Books ↔ Genres (Many-to-One)
- Books ↔ Borrow Records (One-to-Many)

## 🏗️ Project Structure

```
Library-Management-API/
├── app/
│   ├── main.py              # FastAPI application entry point
│   ├── config/
│   │   └── database.py      # Database configuration and connection
│   ├── models/             # SQLAlchemy ORM models
│   │   ├── author.py
│   │   ├── book.py
│   │   ├── genre.py
│   │   └── borrow_record.py
│   ├── schemas/            # Pydantic schemas for request/response
│   │   ├── author.py
│   │   ├── book.py
│   │   ├── genre.py
│   │   ├── borrow_record.py
│   │   └── registry.py     # Schema registry for forward references
│   └── routes/             # API route handlers
│       ├── author.py
│       ├── book.py
│       ├── genre.py
│       └── borrow_record.py
├── alembic/                # Database migration files
│   ├── versions/
│   ├── env.py
│   └── script.py.mako
├── alembic.ini             # Alembic configuration
├── requirements.txt        # Python dependencies
├── .gitignore             # Git ignore patterns
└── README.md              # Project documentation
```

## 🔧 Configuration

### Database Configuration
Update `app/config/database.py` with your database credentials:
```python
db_url = "postgresql://username:password@localhost:5432/database_name"
```

### Environment Variables
Create a `.env` file for sensitive configurations:
```env
DATABASE_URL=postgresql://username:password@localhost:5432/database_name
SECRET_KEY=your-secret-key
DEBUG=True
```

## 📦 Dependencies

### Core Dependencies
- **FastAPI**: Modern web framework for building APIs
- **SQLAlchemy**: SQL toolkit and ORM
- **Pydantic**: Data validation using Python type annotations
- **Alembic**: Database migration tool
- **psycopg2-binary**: PostgreSQL adapter for Python
- **uvicorn**: ASGI server implementation

### Development Dependencies
- **pytest**: Testing framework
- **httpx**: HTTP client for testing
- **black**: Code formatter
- **flake8**: Code linter

## 🧪 Testing

```bash
# Run all tests
pytest

# Run tests with coverage
pytest --cov=app

# Run specific test file
pytest tests/test_books.py
```

## 🚀 Deployment

### Using Docker
```dockerfile
FROM python:3.9-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Using Heroku
```bash
# Create Procfile
echo "web: uvicorn app.main:app --host=0.0.0.0 --port=${PORT:-5000}" > Procfile

# Deploy to Heroku
heroku create your-app-name
git push heroku main
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow PEP 8 style guidelines
- Add docstrings to all functions and classes
- Write unit tests for new features
- Update documentation for API changes

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **FastAPI** for the excellent web framework
- **SQLAlchemy** for powerful ORM capabilities
- **Pydantic** for data validation and settings management
- **Alembic** for database migration support

## 📞 Support

For support and questions:
- Create an issue in the [GitHub repository](https://github.com/inversemaha/FastAPI-Mini-Project/issues)
- Check the [FastAPI documentation](https://fastapi.tiangolo.com/)
- Review the [SQLAlchemy documentation](https://docs.sqlalchemy.org/)

## 🔮 Future Enhancements

- [ ] User authentication and authorization
- [ ] Book reservation system
- [ ] Fine calculation for overdue books
- [ ] Email notifications for due dates
- [ ] Advanced search and filtering
- [ ] Book recommendation system
- [ ] Export functionality (CSV, PDF)
- [ ] Dashboard with analytics
- [ ] Multi-library support
- [ ] API rate limiting

---

**Made with ❤️ using FastAPI and PostgreSQL**