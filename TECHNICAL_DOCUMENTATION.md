# Shopuniverse Flask Application — Technical Documentation

## 1. Overview

This project is a small Flask web application for a dress store (“Shopuniverse”). It provides:
- A public landing page (home)
- User registration (/register)
- User login (/login)
- Logout (/logout)
- Basic styling through `static/style.css`
- Server-side persistence using a local SQLite database file `shop.db`

## 2. Project Structure

At the time of writing, the relevant files are:

- `app.py`  
  Flask application entrypoint, route handlers, and SQLite DB initialization.
- `requirements.txt`  
  Python dependencies for the project.
- `shop.db`  
  SQLite database file (created/updated via `init_db()`).
- `templates/`
  - `index.html` (home page)
  - `login.html` (login form)
  - `registerhere.html` (registration form)
- `static/`
  - `style.css` (global styling for all pages)

## 3. Runtime / Dependency Model

### 3.1 Flask application configuration
In `app.py`:
- `app = Flask(__name__)`
- `app.secret_key = "shopuniverse_secret"`
  - Required for Flask session usage and `flash()` messaging.

### 3.2 Database
- The database is a local SQLite file named `shop.db`
- DB schema is created/ensured at startup via `init_db()` (called under `if __name__ == '__main__':`).

### 3.3 Session + flash
- Login stores the logged-in username in the Flask session:
  - `session["username"] = username`
- UI feedback is rendered using `flash()` categories (e.g., `"error"`, `"success"`), and templates include placeholders like:
  - `<p class="msg-{{ category }}"></p>`

## 4. Backend: `app.py`

### 4.1 Imports
`app.py` uses:
- `sqlite3` for database access
- Flask helpers:
  - `render_template` (HTML rendering)
  - `request` (form parsing)
  - `redirect`, `url_for` (navigation)
  - `flash` (UI messages)
  - `session` (session persistence)

### 4.2 Database Initialization: `init_db()`

**Function:** `init_db()`

Creates a `users` table if it does not exist:

```sql
CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT NOT NULL,
    username TEXT NOT NULL UNIQUE,
    password TEXT NOT NULL
)
```

- Connections are opened with `sqlite3.connect('shop.db')`
- A cursor executes the CREATE TABLE statement
- Changes are committed and the connection is closed

**Invocation:** in `__main__` startup:
```python
if __name__ == '__main__':
    init_db()
    app.run(debug=True)
```

### 4.3 Routes

#### 4.3.1 Home page: `/` (GET)
```python
@app.route("/")
def home():
    return render_template("index.html")
```

- Renders `templates/index.html`
- No authentication checks are currently enforced.

#### 4.3.2 Registration: `/register` (GET, POST)
```python
@app.route("/register", methods=["GET", "POST"])
def register():
    if request.method == "POST":
        ...
    return render_template("registerhere.html")
```

**POST behavior:**
1. Reads submitted form fields:
   - `name`, `email`, `username`, `password`, `confirmPassword`
2. Validates password confirmation:
   - if mismatch: `flash("Passwords do not match!", "error")` and redirect to register
3. Inserts user into SQLite:
   - `INSERT INTO users (name, email, username, password) VALUES (?, ?, ?, ?)`
4. On success:
   - `flash("Registration successful! Please login.", "success")`
   - redirects to login
5. On uniqueness constraint violation (duplicate username):
   - catches `sqlite3.IntegrityError`
   - flashes `"Username already exists!"`
   - redirects to index (note: redirect destination is `url_for("index")`, but there is no `index` route in `app.py`; home route is named `home`)

**GET behavior:**
- Renders `templates/registerhere.html`

> ⚠️ Note: The redirect target `url_for("index")` appears inconsistent with defined route names in `app.py`. The home route function is `home()` with route `/`.

#### 4.3.3 Login: `/login` (GET, POST)
```python
@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        ...
    return render_template("login.html")
```

**POST behavior:**
1. Reads:
   - `username`, `password`
2. Queries for matching credentials:
   
```sql
   SELECT * FROM users WHERE username = ? AND password = ?
   
```
3. If a row is found:
   - stores `session["username"] = username`
   - flashes success
   - redirects to `home` (i.e., `/`)
4. Otherwise:
   - flashes `"Invalid username or password!"`
   - redirects back to login

**GET behavior:**
- Renders `templates/login.html`

> Security concern: passwords are stored and checked in plaintext (see “Security Considerations”).

#### 4.3.4 Logout: `/logout` (GET)
```python
@app.route("/logout")
def logout():
    session.clear()
    flash("Logged out successfully.", "success")
    return redirect(url_for("login"))
```

- Clears session
- Flashes logout message
- Redirects to login page

### 4.4 Authentication & Authorization
- There is session creation on login, but there is no route-level authorization guard.
- `index.html` always loads for `/` regardless of login state.

## 5. Frontend Templates

### 5.1 Common pattern: CSS + flash placeholders
Both `login.html` and `registerhere.html` include:

```html
<p class="msg-{{ category }}"></p>
```

And both include form elements that submit to:
- `/login` for login
- `/register` for registration

> ⚠️ Important: In the shown Flask templates, `flash()` output is not explicitly rendered with `get_flashed_messages()`. The template variable `category` must be populated by server-side logic for messages to appear. Current `app.py` calls `flash(message, category)`, but `app.py` does not pass `category` into `render_template`, so the `<p>` element may not show messages unless additional template logic exists (none is shown in the provided templates).

### 5.2 `templates/index.html`
- Landing page with navbar, hero section, features section, footer.
- Includes a client-side JavaScript helper `addToCart(name, price, image)`:
  - Uses `localStorage` key `"cart"`
  - Pushes items into an array and alerts `"Item added to cart!"`

Note: links like `cart.html`, `about.html`, `contact.html` are referenced but corresponding template files are not present in the current repository snapshot.

### 5.3 `templates/login.html`
- Simple login form:
  - username input
  - password input
  - POST to `/login`

### 5.4 `templates/registerhere.html`
- Simple registration form:
  - name input
  - email input
  - username input
  - password input
  - confirm password input
  - POST to `/register`

## 6. Styling: `static/style.css`

This stylesheet contains:
- A reset section for box sizing and margin/padding
- Navbar styles (`.navbar`, `.nav-links`, `.dropdown`, etc.)
- Hero styles (`.hero`)
- Card and product styling
- Register and login page styling using CSS selectors:
  - `body:has(.register-container)` for gradient background
  - `body:has(.login-container)` for gradient background
- Flash message styles:
  - `.msg-error`
  - `.msg-success`
- Footer styles

> Compatibility note: `body:has(...)` is a newer CSS selector supported by modern browsers; older browsers may not render expected backgrounds.

## 7. Security Considerations (Current State)

### 7.1 Password hashing
Passwords are stored in SQLite as plaintext and compared directly:
```sql
WHERE username = ? AND password = ?
```

This is insecure. Production-grade implementations should:
- Hash passwords using a strong algorithm (e.g., `bcrypt` or `scrypt` / `argon2`)
- Store only hashes in the database
- Compare using constant-time verification helpers

### 7.2 Input validation and sanitization
- Inputs are inserted using parameterized queries (good for SQL injection mitigation)
- There is no additional validation (e.g., email format beyond HTML `type="email"`, password strength, etc.)

### 7.3 Flash message rendering
- Backend uses `flash()`, but templates reference `{{ category }}` without showing the mechanism that binds flashed messages to that variable. This may result in missing UI feedback.

### 7.4 Route authorization
- Session is created on login, but no protected routes exist.
- Consider adding guards to sensitive pages if those pages are later implemented (e.g., cart, checkout).

## 8. Operational Notes

### 8.1 Running the server
`app.py` runs Flask in debug mode:
```python
app.run(debug=True)
```

The database `shop.db` is initialized at startup via `init_db()`.

### 8.2 Database file
The `shop.db` file is present in the project root and is used directly by SQLite.

## 9. Known Issues / Inconsistencies

1. `url_for("index")` is used in registration error handling, but the home route function is named `home` for route `/`.
2. Flash message rendering in templates may not work as written because templates do not demonstrate `get_flashed_messages()` usage.
3. `requirements.txt` content appears corrupted/garbled when read (encoding issue), which may affect dependency installation.

## 10. Suggested Improvements (Engineering Backlog)

- Fix `url_for` route naming inconsistency (`index` vs `home`)
- Render flash messages properly in templates using Flask template constructs
- Hash passwords (bcrypt/argon2) and update login/registration logic accordingly
- Add authorization checks if additional authenticated features are added
- Correct `requirements.txt` encoding and ensure dependencies match code usage
- Ensure missing referenced templates exist (about/contact/cart/category pages)
