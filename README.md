PrepMaster
PrepMaster is a Flask web app for practising technical interview questions. Choose a subject, narrow it down to a topic, and generate a short multiple-choice quiz using the Groq API. After each attempt, you can check your score and compare it with earlier attempts.
Try a practice session
1. Sign up or log in and open the dashboard.
2. Choose a subject and topic, such as Python and Exception Handling.
3. Select a difficulty level and request 1 to 10 questions.
4. Choose one of four options (A–D) for each question and submit the quiz.
5. Check your score, then open Quiz History to review previous attempts or Reports to track your accuracy.
Tech stack
Component	Technology
User interface	HTML, CSS, JavaScript and Jinja templates
Backend	Python 3.11 and Flask
Authentication	Flask-Login and password hashing
Data storage	Flask-SQLAlchemy with SQLite for local development
Question generation	Groq API
Run locally
You'll need Python 3.11, a Groq API key and an internet connection to generate quizzes. Download or clone the project and open a terminal in the folder containing app.py.
1. Create a virtual environment
Windows PowerShell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
macOS or Linux
python3.11 -m venv .venv
source .venv/bin/activate
2. Install the dependencies
python -m pip install -r requirements.txt
3. Configure the app
Generate a secret key for Flask sessions.
python -c "import secrets; print(secrets.token_hex(32))"
Create a file named .env next to app.py. Replace the first two values with the generated secret and your Groq API key.
SECRET_KEY=replace_with_generated_secret
GROQ_API_KEY=replace_with_your_groq_api_key
DATABASE_URL=sqlite:///prepmaster.db
Keep .env, .venv/ and local database files out of Git. Add them to .gitignore before committing.
4. Start the application
python app.py
Open PrepMaster in your browser. The app uses db.create_all() to create missing database tables on startup.
How results are stored
Each user account has a unique email address and a hashed password. When a signed-in user submits a quiz, PrepMaster saves the subject, score, total number of questions and submission time against their account. Quiz History and Reports use these records to show progress across attempts.
