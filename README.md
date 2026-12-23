# Contact Manager v1

A local college demo built with Flask, SQLite, HTML, CSS and JavaScript. Use sample contacts because anyone with access to the app can view or delete them.

## Run locally

From the project folder with Python 3.10 or newer, run these commands in Windows PowerShell.

```powershell
py -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe app.py
```

On Linux or macOS, use the following commands.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python app.py
```

Open http://127.0.0.1:5000 and press Ctrl+C in the terminal to stop. SQLite creates `data/contacts.db` automatically.

## Run with Docker

Start Docker Desktop or Docker Engine. Stop any local server using port 5000 first.

```sh
docker build -t contact-manager:v1 .
docker run -d --name contact-manager -p 127.0.0.1:5000:5000 -v contacts-data:/app/data contact-manager:v1
```

Open http://127.0.0.1:5000. Docker stores its own copy of the database in the named volume `contacts-data`, separate from the local Python database.

- Stop with `docker stop contact-manager`.
- Restart an existing container with `docker start contact-manager`.
- To replace it, stop it, run `docker rm contact-manager` and repeat the run command with the same volume. Deleting the volume will erase the Docker contacts.

## How it works

Flask reads and writes contacts using parameterized SQL. The template displays them in name order. JavaScript filters the list as you type and asks for confirmation before submitting a deletion.

## Demo and test checklist

1. Try blank fields, a spaces-only name and an invalid email. Each should prevent saving.
2. Add Zoe and Alex with different numbers. Check that Alex appears first and both remain after refreshing.
3. Search for `ALE`, then part of Zoe's number. Check that only the matching contact appears. Try an unmatched search and clear it to restore the list.
4. Click the trash icon and cancel. Check that both remain. Repeat and confirm. Refresh to verify only the selected contact disappeared.
5. Restart the app or replace the Docker container using the same volume. The remaining contact should still appear.
6. Narrow the browser window and check that the form stacks above the list.

## Version history

Use `git log --oneline --decorate` to see local commits and `docker image ls contact-manager` to see image versions. Version 1 requires all fields, limits field lengths and checks email format. Editing is planned for the first update. Phone format checks and duplicate prevention are planned for the second.
