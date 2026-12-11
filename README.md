# Job board: a console client and freelancer system in Python

An Information Systems course project: a small job marketplace that runs in the terminal. A client signs up, posts jobs, and reviews the requests that freelancers send; a freelancer signs up, browses the posted jobs, and asks for one. Everything is stored in text files, so there is no database to install.

The point of the assignment was file and directory handling with the standard library, so the storage layer is written by hand on top of `os` and `json`.

## What it does

- **Accounts.** Sign up with name, email, password and a type, `client` or `freelancer`. Emails are checked for duplicates on sign up, and login matches email and password.
- **Client flow.** Post a job (title and description), then list the requests that arrived for it and accept or refuse each one.
- **Freelancer flow.** List the open jobs, pick one by its id to send a request, or search by title, or leave.
- **Storage.** `users_main.txt` holds the account table as JSON. `jobs.txt` holds posted jobs. Each user also gets a `<name>_<id>.txt` file that acts as their inbox of requests and decisions.
- **Bootstrap.** On first run the program creates the data files it needs instead of failing on a missing file.

## Run it

Python 3, no third-party packages:

```bash
git clone https://github.com/ahmedrp-tech/IS-Course-Project.git
cd IS-Course-Project
python IS.py
```

Data files are created in the working directory, so run it from the project folder.

## Files

| File | Contents |
| --- | --- |
| `IS.py` | The whole program: sign up, login, client menu, freelancer menu, file helpers |

## Limits

- Passwords are stored in plain text in `users_main.txt`. This is a coursework prototype of file handling, not a login system to reuse.
- State is a set of text files in the current directory; there is no locking, so two simultaneous sessions would corrupt them.
- Menus are position-based (`1`, `2`, `3`) and a wrong entry mostly just returns to the menu.
- Written before any exposure to testing or packaging, so it has no tests and no module structure.
