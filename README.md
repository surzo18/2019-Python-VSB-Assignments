# Python labs and a Django project

**Coursework archive · VŠB, Ostrava · 2019** · Twelve practical lessons, from Python functions and graphics to network programming, web development and machine learning.

<img width="480" src="ReadmeImages/SpaceInvaders.png" alt="Original screenshot from the graphical programming exercise">

## Where to start

| Topic | Exercises |
|---|---|
| Fundamentals | [FizzBuzz](labs/01/) · [Functions I](labs/02/) · [Functions II](labs/03/) |
| Events and graphics | [Vectors and observers](labs/04/) · [Game exercise](labs/05/) |
| Data and networking | [Web scraping](labs/06/) · [Client and server sockets](labs/07/) |
| Algorithms | [Shortest path](labs/08/) · [Tic-tac-toe](labs/09/) |
| Web and data science | [Django](labs/10/) · [Machine learning](labs/11/) · [Notebooks](labs/12/) |

## Semester project

Start with the [Django project](Semestral%20Project/mysite/), then look at [the application](Semestral%20Project/mysite/todo/) and [management entry point](Semestral%20Project/mysite/manage.py).

## Local environment

Use a fresh virtual environment for each group of exercises. From the repository root:

```sh
python -m venv .venv
```

Activate it using `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in a POSIX shell. Install the packages required by the exercise you choose. Examples use different frameworks, including Pygame and Django. The [drawing exercise](labs/11/mnist-draw/requirements.txt) has a separate dependency list.

The original lab environment dates from the course. Versions of Python and packages may need to be matched to the specific exercise. Use local sample data only.
