Data Model for LinkedInOutreachProWeb
Pandas DataFrame (In-Memory Processing)
Used for lead processing. Columns:

First_Name (str): Lead's first name.
Last_Name (str): Lead's last name.
Title (str): Job title.
Company (str): Company name.
LinkedIn_URL (str): Profile URL.
Email (str, enriched): Found email address.
Generated_Message (str): AI-crafted outreach text.
Status (str): e.g., 'Pending', 'Sent' (added post-processing).

Example DF schema:
textdf = pd.DataFrame(columns=['First_Name', 'Last_Name', 'Title', 'Company', 'LinkedIn_URL', 'Email', 'Generated_Message', 'Status'])
SQLite Database (Persistent Tracking)
Table: outreaches

ID (INTEGER PRIMARY KEY AUTOINCREMENT): Unique identifier.
First_Name (TEXT NOT NULL)
Last_Name (TEXT NOT NULL)
Company (TEXT)
Email (TEXT)
Generated_Message (TEXT)
Sent_Status (TEXT DEFAULT 'Pending'): e.g., 'Pending', 'Sent', 'Responded'.
Timestamp (TEXT): ISO datetime of creation.
Notes (TEXT): Optional user notes.

Schema Creation SQL:
textCREATE TABLE IF NOT EXISTS outreaches (
    ID INTEGER PRIMARY KEY AUTOINCREMENT,
    First_Name TEXT NOT NULL,
    Last_Name TEXT NOT NULL,
    Company TEXT,
    Email TEXT,
    Generated_Message TEXT,
    Sent_Status TEXT DEFAULT 'Pending',
    Timestamp TEXT,
    Notes TEXT
);
JSON Objects (API Responses, if extended)
For LinkedIn API integration:

Profile: {'firstName': str, 'lastName': str, 'headline': str, 'currentCompany': str}
Enriched via app: Extend with 'email' and 'message'.

Data flow: CSV -> DF -> Enrich/Generate -> DB Insert -> Query for history.