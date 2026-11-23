# Credential-Stuffing Defense for a Login Service

Bethany, Elian, Samuel, Shristy

Group 6 project for Intro to Information Security and Privacy. One small login app, one attack script, and a few defenses. The vulnerable and protected versions are the same app behind a `PROTECTED` switch, not two separate builds.

## Group Personalization Seed

Sum of all 4 members' last-2 student-ID digits, mod 15 = **4**

What this number controls:
    The planted "reused password" account: weakuser / welcome4
    The per-IP rate limit: 4 login attempts per minute
    The per-account lockout threshold: 4 failed attempts

## What's in the app

| Defense | Where | What it does |
|---|---|---|
| `Per-IP rate limiting` | `app/limiter.py`, applied to `/login` in `app/main.py` | Blocks an IP with HTTP 429 after 4 login attempts in 1 minute |
| `Per-account lockout` | `app/main.py` (failed_by_user dictionary) | Locks one account with HTTP 429 after 4 failed attempts, for 120 seconds |
| `Breached-password check` | `app/breached_passwords.py`, reading `data/breached_passwords.txt` | Rejects a password at signup or password-change if it's in our synthetic breached-password list |
| `Failed-login logging` | `app/breached_passwords.py` → `security.log` | Records every failed login attempt with a timestamp |

All four are controlled by the single PROTECTED variable at the top of app/main.py:
    PROTECTED = True   # defenses on: rate limit, lockout, breach check, logging
    PROTECTED = False  # defenses off: unlimited attempts, no breach check, the original vulnerable baseline

## Routes

| Route | Method | What it does |
|---|---|---|
| `/signup` | POST | Creates a user. Fields: `email`, `emailConfirmation`, `username`, `password`, `passwordConfirmation` |
| `/login` | POST | Checks a username/password. Fields: `username`, `password` |
| `/changepass` | POST | Updates a password. Fields: `username_or_email`, `oldPassword`, `newPassword` |
| `/signup-page.html` | GET | Signup form |
| `/login-serv-vuln1.html` | GET | Login form |
| `/change-pass.html` | GET | Change-password form |

## Setup (do this once per computer)

``` 
git clone https://github.com/ealkouta-byte/Credential-Stuffing-Defense-Login.git
cd Credential-Stuffing-Defense-Login

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```
Anytime you pull new changes and hit a ModuleNotFoundError, rerun `pip install -r requirements.txt` to pick up any newly added packages.

## Seed the database (do this once per computer)

This creates `users.db` with 20 fake users (`user1` through `user20`, passwords like `fast-pass-1!`) plus one deliberately weak account, `weakuser / welcome4`, used for the Mandatory Failure Case.

``` 
python -m app.seed
```

You should see `db seeded!` printed. `users.db` is in `.gitignore` on purpose, so it stays local to your machine and never gets pushed.

If you ever change a seeded password, `seed.py` only inserts users that don't already exist, so changes won't apply to an existing database. Delete and reseed:

``` 
rm users.db          # Windows: Remove-Item users.db
python -m app.seed
```

## Run the server

From the project root (not inside `app/`):

```
uvicorn app.main:app --reload
```

Then open one of these in a browser:

- `http://127.0.0.1:8000/`
- `http://127.0.0.1:8000/login-serv-vuln1.html`
- `http://127.0.0.1:8000/signup-page.html`
- `http://127.0.0.1:8000/change-pass.html`
- `http://127.0.0.1:8000/docs` (test any route by hand, no HTML needed)

### Quick checks, with PROTECTED = True

- Sign up a new user → "Account created"
- Sign up the same username again → "Username or Email already taken"
- Sign up with password fast-pass-5! → rejected as breached
- Log in as `weakuser / welcome4` → "Login successful"
- Log in with a wrong password 4 times in a row on the same account → the 4th attempt returns HTTP 429, "Account temporarily locked"

If signup or login fails with a 500 error on a fresh clone, confirm you ran the seed step above and that `data/breached_passwords.txt` exists at the project root.

## Run the attack script

In a second terminal, with the server still running in the first:

```
python attack/stuff.py
```

This reads `attack/guesses.txt` (`username:password` pairs) and tries each one against `/login`. It prints each attempt and a summary:

```
HIT: weakuser:welcome4
fail (401): user5:wrongguess
fail (401): user1:notreal
fail (401): admin:admin123
BLOCKED: weakuser:wrongpass

--- summary ---
attempts: 5
hits: 1
blocked (429): 1
time: 1.24s
```

A `HIT` means the login succeeded. `fail (401)` means wrong credentials. `BLOCKED` means a defense stopped the request, either the per-IP limiter or the per-account lockout.

To reproduce the full demo:
    1. Set `PROTECTED = False` in `app/main.py`.
    2. Restart the server (`uvicorn app.main:app --reload`).
    3. Run `python attack/stuff.py` and confirm every attempt returns a plain hit or fail, no 429s (blocked).
    5. Set `PROTECTED = True` and restart the server again.
    6. Run `python attack/stuff.py` again and confirm the same attack now gets blocked.

To try your own guesses, edit `attack/guesses.txt`, one username:password pair per line.

```
weakuser:welcome4
admin:admin123
```

## Project structure

```
Credential-Stuffing-Defense-Login/
├── README.md
├── requirements.txt
├── .gitignore
├── app/
│   ├── main.py                # FastAPI app, routes, db setup, PROTECTED switch
│   ├── breached_passwords.py  # breach check, logging
│   ├── limiter.py             # per-IP rate limiter setup
│   └── seed.py                # seeds users.db with fake + weak accounts
├── data/
│   └── breached_passwords.txt # synthetic breached-password list
├── static/
│   ├── signup-page.html / signer.css
│   ├── login-serv-vuln1.html / logger.css
│   └── change-pass.html / change-pass.css
└── attack/
    ├── stuff.py        # attack script
    └── guesses.txt     # username:password pairs for the Mandatory Failure Case
```