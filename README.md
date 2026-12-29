# Django Social Media Web Application (`Code-alpha-tasks`)

A full-stack social media web application built with **Python**, **Django 4.2**, and **Pillow**, supporting user authentication, profiles, posts, nested comments, likes, and follow relationships.

---

## Features

- **Authentication & User Accounts** — Sign up, login, and logout flows using a custom `User` model extending `AbstractUser` with `bio`, `profile_picture`, and self-referential `followers` / `following` relationships.
- **User Profiles** — Dedicated profile pages (`/profile/<username>/`) displaying follower count, following count, and post count.
- **Posts & Feed** — Create and browse posts with live like counts and comment counts.
- **Interactive Actions (JSON Endpoints)** — Toggle likes, follow/unfollow users, and add comments or nested replies without losing context.
- **Nested Comments** — Self-referential `Comment.parent` field supports threaded replies on posts.
- **Media Handling** — Supports profile picture uploads via Django `ImageField` and `Pillow`.

---

## Project Structure

```text
Code-alpha-tasks/
├── core/                  # Custom User, Post, Comment models, views, and URL routes
├── social_media/          # Django project settings, root URLs, ASGI/WSGI entry points
├── templates/             # HTML templates (base, index, profile, auth/login, auth/signup)
├── static/                # Static assets (CSS/JS)
├── media/                 # Uploaded media directory
├── manage.py              # Django management CLI
├── requirements.txt       # Python dependencies
├── .env.example           # Example environment variable configuration
└── .gitignore             # Ignores local DB, virtualenv, cache, and secret files
```

### Key Routes (`core/urls.py`)

| Route | View | Description |
|---|---|---|
| `/` | `index` | Main social feed (login required) |
| `/signup/` | `signup_view` | Register a new account |
| `/login/` | `login_view` | Authenticate an existing user |
| `/logout/` | `logout_view` | End user session |
| `/profile/<username>/` | `profile_view` | User profile & stats (login required) |
| `/api/toggle-like/` | `toggle_like` | Like / unlike a post |
| `/api/toggle-follow/` | `toggle_follow` | Follow / unfollow a user |
| `/api/add-comment/` | `add_comment` | Add a comment or reply |

---

## Tech Stack

- **Backend:** Python, Django `4.2.0`
- **Database:** SQLite (local development) / PostgreSQL driver (`psycopg2-binary==2.9.6`)
- **Imaging:** Pillow `10.0.0`
- **Frontend:** Django Templates (HTML/CSS/JS)

---

## Local Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/2K24CSE39/Code-alpha-tasks.git
   cd Code-alpha-tasks
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # Linux / macOS
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Apply migrations & start the development server**
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```

5. Open `http://127.0.0.1:8000/` in your browser.

---

## Security Note

Before deploying this project to production:
- Load `SECRET_KEY` from an environment variable instead of hardcoding it in `social_media/settings.py` (see `.env.example`).
- Set `DEBUG = False` and configure `ALLOWED_HOSTS` properly.
- Do not commit local SQLite databases (`db.sqlite3`) or `.env` files containing credentials.

---

## Author

**Asif Ali Jamali** — Computer Science, University of Sindh  
[GitHub](https://github.com/2K24CSE39) • [LinkedIn](https://www.linkedin.com/in/asifalijamali1107)
