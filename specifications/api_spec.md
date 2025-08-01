API Specifications for LinkedInOutreachProWeb
This document specifies the internal Flask endpoints (routes) as a web API, though primarily UI-driven. For external integrations (e.g., LinkedIn API), refer to linked-in-api.md. All routes use HTTP methods; responses are HTML or file downloads unless noted.
Base URL
http://localhost:5000 (local development)
Authentication
None (local app); API keys handled via session.
Endpoints

Home/Input Route

Path: /
Method: GET
Description: Renders upload form.
Parameters: None
Response: HTML (index.html template)
Method: POST
Description: Processes form submission (upload CSV, keys, template).
Parameters (form-data):

file (file, required): CSV upload.
openai_key (str, required)
hunter_key (str, required)
template_type (str, enum: 'email', 'linkedin')


Response: Redirect to /results (302)


Results Route

Path: /results
Method: GET
Description: Displays processed leads table.
Parameters: None (uses session data)
Response: HTML (results.html with table)
Method: POST (optional for updates)
Description: Mark as sent (e.g., via form).
Parameters: lead_id (int), status (str)
Response: Redirect to /results


Download Route

Path: /download
Method: GET
Description: Downloads enriched CSV.
Parameters: None (uses session DF)
Response: File attachment (CSV, 200)


History Route

Path: /history
Method: GET
Description: Views past outreaches from DB.
Parameters: None
Response: HTML (history.html with table)



Error Handling

400: Invalid input (e.g., non-CSV file).
500: API errors (flash message in UI).
Rate Limits: Internal sleeps for external APIs.

Example Request (cURL for POST to /)
text
curl -X POST http://localhost:5000/ \
  -F 'file=@leads.csv' \
  -F 'openai_key=sk-...' \
  -F 'hunter_key=...' \
  -F 'template_type=email'
Future: Add RESTful JSON endpoints if evolving to backend API (e.g., /api/process POST).