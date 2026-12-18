 <div align="center">

# ✨ StorySpark

### Turn your ideas into meaningful stories with AI.

A Django-powered story generator that uses Google's Gemini API to create personalized stories, titles, and morals from your creative inputs.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

[Features](#-features) · [How It Works](#-how-it-works) · [Getting Started](#-getting-started) · [Project Structure](#-project-structure)

</div>

---

## 📖 About

**StorySpark** helps users turn a simple idea into a complete, personalized story. Choose the genre, setting, characters, tone, length, and themes, then let Gemini generate the story along with a fitting title and moral.

Users can create an account, generate stories, preview the result, and save stories to their personal collection.

## ✨ Features

- **Personalized Story Generation** — Create stories from user-defined prompts and story preferences.
- **AI-Generated Titles and Morals** — Generate a suitable title and takeaway alongside each story.
- **Flexible Story Settings** — Customize genre, setting, time period, character details, tone, length, and themes.
- **User Authentication** — Sign up, log in, and log out using Django's authentication system.
- **Save Your Stories** — Persist generated stories and revisit them later.
- **Private Story Collections** — Retrieve saved stories associated with the logged-in user.

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Language | Python |
| Web Framework | Django 5.2 |
| AI Integration | Google Gemini API (`gemini-2.5-flash`) |
| Database | SQLite |
| Configuration | python-dotenv |

## 🔄 How It Works

1. **Configure a Story** — The user selects story preferences and provides the central message or idea.
2. **Build the Prompt** — Django combines the submitted inputs into a structured prompt.
3. **Generate Content** — Gemini generates the story, followed by separate requests for its title and moral.
4. **Preview the Result** — Generated content is temporarily kept in the user's session and displayed for review.
5. **Save the Story** — Django ORM creates a story record associated with the user's account.
6. **Read It Later** — Saved stories can be retrieved from the user's collection.

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or later
- A Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/anandku06/StoryGenerator.git
cd StoryGenerator
```

### 2. Create and Activate a Virtual Environment

**Windows (PowerShell)**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root (the same directory as `manage.py`):

```env
GOOGLE_API_KEY=your_gemini_api_key
SECRET_KEY=your_django_secret_key
DEBUG=True
```

Get your Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).

> Keep your `.env` file private. Never commit API keys or your Django secret key to Git.

### 5. Apply Database Migrations

```bash
python manage.py migrate
```

### 6. Start the Development Server

```bash
python manage.py runserver
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

## 🗂️ Project Structure

```text
StoryGenerator/
├── StoryGenerator/       # Django project configuration
├── Home/                 # Home and dashboard views
├── accounts/             # Signup, login, and logout
├── stories/              # Story generation, views, and model
├── templates/            # HTML templates
├── static/               # Static assets
├── manage.py
├── requirements.txt
└── .env                  # Local environment variables (create this)
```

## 🔐 Data & Authentication

- Django's built-in authentication system manages user accounts and login sessions.
- The story-generation view requires an authenticated user.
- Generated story content is held in the session while the user previews it.
- Saved stories are stored through the Django ORM and linked to their owner with a foreign key.
- The project uses SQLite by default.

## 🛣️ Possible Improvements

- Add automated tests for story generation and saved-story access.
- Add graceful handling for Gemini API errors, quota limits, and network failures.
- Add pagination and search for saved stories.
- Add deployment-specific settings and production security configuration.

## 🤝 Contributing

Suggestions and improvements are welcome. Feel free to open an issue to discuss a change or submit a pull request.

---

<div align="center">

**Made with ❤️ using Django and Gemini.**

</div>
