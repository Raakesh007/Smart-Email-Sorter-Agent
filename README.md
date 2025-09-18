# Smart Email Sorter

A production-ready Python implementation of an intelligent email classification and sorting system using FastAPI, SQLModel, and HTMX.

## Features

- **Intelligent Classification**: Uses LLM-powered classification to automatically sort emails
- **Real-time UI**: Interactive HTMX frontend with live updates
- **Background Processing**: Celery-based email fetching and processing
- **Security First**: OAuth2 integration, PII redaction, phishing detection
- **Production Ready**: Docker, CI/CD, monitoring, and comprehensive tests

## Quick Start

### Prerequisites

- Python 3.11+
- Docker & Docker Compose
- Redis (for background tasks)
- PostgreSQL (production) or SQLite (development)

### Development Setup

1. **Clone and setup environment**:
```bash
git clone <repository-url>
cd Smart_Email
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

2. **Configure environment**:
```bash
cp .env.example .env
# Edit .env with your configuration
```

3. **Initialize database**:
```bash
alembic upgrade head
```

4. **Start development server**:
```bash
# Option 1: Docker Compose (recommended)
docker-compose up --build

# Option 2: Local development
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

5. **Access the application**:
- Web UI: http://localhost:8000
- API Docs: http://localhost:8000/docs
- Admin Panel: http://localhost:8000/admin

### Production Deployment

```bash
# Build and deploy with Docker
docker build -t smart-email-sorter .
docker run -p 8000:8000 smart-email-sorter

# Or use the provided Kubernetes manifests
kubectl apply -f k8s/
```

## Configuration

Key environment variables:

```bash
# Database
DATABASE_URL=postgresql://user:pass@localhost/smartemail
# or for development:
DATABASE_URL=sqlite:///./smart_email.db

# Redis (for Celery)
REDIS_URL=redis://localhost:6379/0

# LLM Classification
WINDSURF_API_URL=https://api.windsurf.ai/v1/chat/completions
WINDSURF_API_KEY=your_api_key_here

# Email Providers (OAuth2)
GMAIL_CLIENT_ID=your_gmail_client_id
GMAIL_CLIENT_SECRET=your_gmail_client_secret
OUTLOOK_CLIENT_ID=your_outlook_client_id
OUTLOOK_CLIENT_SECRET=your_outlook_client_secret

# Security
SECRET_KEY=your_secret_key_here
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   FastAPI       │    │   Background    │
│   (HTMX +       │◄──►│   Backend       │◄──►│   Worker        │
│   Jinja2)       │    │                 │    │   (Celery)      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Static Files  │    │   PostgreSQL    │    │   Redis         │
│   (CSS/JS)      │    │   Database      │    │   (Queue)       │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │
                                ▼
                       ┌─────────────────┐
                       │   LLM Service   │
                       │   (Windsurf)    │
                       └─────────────────┘
```

## API Endpoints

### Core Endpoints
- `GET /` - Main dashboard
- `GET /api/v1/emails` - List emails with filters
- `POST /api/v1/emails/{id}/classify` - Classify email
- `POST /api/v1/emails/{id}/action` - Apply action to email
- `POST /api/v1/webhook/email` - Receive email webhooks

### Authentication
- `POST /auth/login` - User login
- `POST /auth/logout` - User logout
- `GET /auth/gmail/callback` - Gmail OAuth callback
- `GET /auth/outlook/callback` - Outlook OAuth callback

## Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=app --cov-report=html

# Run specific test categories
pytest tests/test_api.py
pytest tests/test_classifier.py
pytest tests/test_integration.py
```

## Monitoring

The application exposes Prometheus metrics at `/metrics`:

- `classification_latency_seconds` - Time taken for email classification
- `auto_apply_rate` - Rate of auto-applied classifications
- `undo_rate` - Rate of undone actions
- `phishing_detections_total` - Count of phishing emails detected

## Security Features

- **OAuth2 Integration**: Secure email provider authentication
- **PII Redaction**: Automatic redaction of sensitive information
- **Phishing Detection**: ML-based phishing email detection
- **Rate Limiting**: API rate limiting to prevent abuse
- **Encrypted Storage**: Secure token and credential storage

## Classification Schema

The system uses a standardized JSON schema for email classification:

```json
{
  "email_id": "string",
  "predicted_labels": [{"label": "string", "confidence": 0.0}],
  "primary_action": "string",
  "destination_folder": "string|null",
  "auto_apply": true,
  "rationale": "string",
  "explain_short": "string|null",
  "attachments": [{"name":"string","type":"string","size_bytes":0,"suspicious":true}],
  "link_risk": {"score":0.0,"reason":"string|null"},
  "phishing_score": 0.0,
  "sensitive_content": {"found": true, "types": ["PII","SSN","CC","password"]},
  "confidence_overall": 0.0,
  "debug": {"model_version":"string","decision_path":"string|null"}
}
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Run the test suite
6. Submit a pull request

## License

MIT License - see LICENSE file for details.

## Support

For issues and questions:
- Create an issue on GitHub
- Check the documentation at `/docs`
- Review the API documentation at `/docs` (when running)
