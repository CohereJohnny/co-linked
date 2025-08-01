Technology Stack for LinkedInOutreachProWeb
Backend

Framework: Flask (v2.3+) - Lightweight web framework for routing and templating.
Language: Python 3.10+ - Core scripting for data processing and API integrations.
Data Handling: Pandas - For CSV/DF manipulation.
Database: SQLite3 (built-in) - Local storage for outreach tracking.
API Integrations:

OpenAI API - For GenAI message generation (gpt-4o-mini model).
Hunter.io API - For email enrichment.
LinkedIn Sales Navigator API - For direct lead fetching (OAuth 2.0, conditional on access).



Frontend

Templating: Jinja2 - Built into Flask for dynamic HTML.
Styling: Bootstrap 5 - Via CDN for responsive UI.
JavaScript: Vanilla JS - For minor interactions (e.g., form validation, loading indicators).

Tools and Utilities

HTTP Requests: Requests library - For API calls.
Environment Management: python-dotenv - For loading .env files (API keys).
Testing: Pytest - For unit tests.
Development: Cursor or VS Code - For AI-assisted coding.

Deployment (Optional)

Local: Flask development server.
Production: Gunicorn + Nginx (future); Heroku or Vercel for hosting.

No additional installs beyond pip requirements; keep lightweight.