# Number Guessing Game
A Django learning project with player profiles, guessing sessions, scores and a leaderboard. [Game views](game/views.py), [models](game/models.py) and [settings](number_game/settings.py) show the request/data flow.
## Run and demonstrate
Use a clean Python virtual environment and inspect `requirements.txt` and the settings before installing. The current settings select local SQLite. In an isolated checkout with a fresh test database, use `python manage.py migrate` and `python manage.py runserver`. Demo a round and show its effect on the leaderboard.
## Limits and next steps
Resolve overlapping database dependencies and keep the tracked database out of a fresh deployment. Review it for personal or test-account data before using it in a demo. Package a clean seed and add score/session tests.
