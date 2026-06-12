The Project: Clinical Session Logger & Dashboard
Imagine the researchers need a private web tool where they can look at a list of patient sessions, see basic metadata (like session duration or language), and add new records safely.

Here is how all your interview topics connect to build this single system:

[ Angular Frontend ]  <--- (JSON via HTTP) --->  [ Python Backend API ]  <--- (SQL) --->  [ MySQL Database ]
   (Dashboard UI)                                   (Flask / FastAPI)                         (Patient Tables)
1. The Database Layer (MySQL)
You structure two simple, relational tables to store the research data securely.

patients table: Contains columns for patient_id (Primary Key), anonymous_name, and age.

sessions table: Contains columns for session_id (Primary Key), patient_id (Foreign Key connecting it back to the patient), date, and audio_file_path.

The Security Element: You design this database with strict data minimization, meaning no real names or emails are stored, protecting patient privacy (GDPR).

2. The Backend Layer (Python)
You use a lightweight Python framework (like Flask or FastAPI) to do the heavy lifting:

File Handling: When a researcher uploads a text transcript or an audio file, your Python script automatically renames it safely (e.g., Patient_101_Session_5.wav) and saves it to a secure server folder.

Database Communication: Python uses SQL queries to fetch data. You use parameterized queries (cursor.execute("SELECT * FROM sessions WHERE patient_id = %s", (pid,))) to ensure the application is completely safe against SQL Injection attacks.

API Delivery: Python takes the SQL rows, converts them into a clean JSON format, and sends them over an HTTP connection when requested.

3. The Frontend Layer (Angular)
This is the visual dashboard the researchers interact with:

Services: An Angular Service makes an HTTP GET request to your Python backend to fetch the session JSON data.

Components: A SessionListComponent receives this data.

Directives: In the HTML file, you use *ngFor to loop through the sessions and display them cleanly inside a data table. If a session file is missing, you use *ngIf to display a red warning badge.

Data Binding: You use event binding (click)="exportData()" on a button so researchers can download report sheets instantly.

4. Code Management (Git)
To develop this safely, you use standard Git practices:

You create a feature/backend-api branch to write the Python code.

You encounter a merge conflict in the app.component.html file when merging with your main branch, open the file, manually pick the correct UI layout, and commit the clean resolution.
