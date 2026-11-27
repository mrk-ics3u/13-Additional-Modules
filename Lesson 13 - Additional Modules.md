# Lesson 13 - Additional Modules

Today you work on your own. There is no example code. You will learn new
modules from **support documentation**: official documentation, tutorial
websites and videos. This is practice for one of the criteria on the upcoming
assignment:

> I can work independently, using support documentation, to design and write
> functioning computer programs.

Learn from documentation and tutorials, not from AI tools.

## Importing a module that comes with Python

Many modules come with Python (the standard library). We have already used
`math`. Import them at the top of your program, below the header:

```python
import datetime
```

The full list is in the official documentation:
https://docs.python.org/3/library/

## Installing a new module

Other modules have to be installed before Python can import them. In VS Code,
open a terminal (**Terminal > New Terminal**) and type:

```
pip install requests
```

On some computers the command is `pip3` instead:

```
pip3 install requests
```

If neither works, try `python -m pip install requests` (or `python3 -m pip ...`).

Once it is installed, import it like any other module:

```python
import requests
```

Installable modules are listed at https://pypi.org, and each one links to its
own documentation.

**Never name your own file after a module** (for example `random.py`). Python
would import your file instead of the real module.

## Lab

That is it for the lesson. Move on to Lab 13, in `README.md`.
