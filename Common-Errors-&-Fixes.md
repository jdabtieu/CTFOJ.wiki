### SMTPAuthenticationError
This error is caused when your email server refuses to log in, whether if it's because of incorrect credentials or a new sign-in location.

1. Make sure your email and password settings.py are correct.
2. Turn on less secure access in the Google Account you are sending emails from.
3. While signed into Gmail, go to the following link https://accounts.google.com/DisplayUnlockCaptcha and then trigger sending an email again.
4. Google will sometimes turn off less secure access automatically if you haven't sent emails in a while. If this error appears out of nowhere, check the settings.

### ModuleNotFoundError: No module named 'settings'
This error is caused if settings.py doesn't exist.

1. Execute `$ cp default_settings.py settings.py`.
2. Edit the email credentials as stated in the file.

### FileNotFoundError: [Errno 2] No such file or directory: 'secret_key.txt'
This error is caused if the secret_key.txt file is missing. This should be generated each time daily_tasks.py is run.

1. Run daily-tasks.py (`$ python3 daily_tasks.py`).
2. If that doesn't work, make sure daily-tasks.py is being executed in the correct directory and run it again.

### DeprecationWarning (involving 'safe_str_cmp')
This error is caused by Flask-WTF using a deprecated Werkzeug function. It should be fixed in a future release of Flask-WTF, but in the meantime, you can run
```
python3 -W ignore::DeprecationWarning application.py
```
instead of
```
python3 application.py
```
(use `python` instead of `python3` on Windows).