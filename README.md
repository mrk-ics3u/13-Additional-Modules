# Lab 13 - Exploring Modules

This lab is self-directed. Each task says what your program must do, but not
how. Use documentation and tutorials (**NOT AI**) to figure it out.

For every module you use:

- Import it at the top of the file, below the header.
- Write a comment with the source you used (website address, or video title and channel).
- Write a comment explaining what your code does.

Open `main.py` and complete the following. The output must match the examples
exactly, so check spelling, capitals, spaces and punctuation.

1. Update the header with your information (Name, Purpose, Author, Created, Updated).
2. Use `datetime` to print today's date in this format: `Today is Thursday, November 26, 2026`. The day always has two digits (November 05, not November 5).
3. Ask `Enter your birthday (YYYY-MM-DD): ` (with a space after the colon).
4. Use `datetime` to print the day of the week you were born: `You were born on a Saturday.`
5. Ask `Enter a seed: ` and use the whole number entered to seed `random` (look up `random.seed`).
6. Use `random` to print a random whole number from 1 to 100: `Random number: 42`
7. Use `random` to pick from this list and print `Random colour: orange`

   ```python
   colours = ["red", "orange", "yellow", "green", "blue", "purple"]
   ```

8. Print `Thinking...`, use `time` to pause for 1 second, then print `Done!`
9. Use `statistics` with this list to print the mean, median, mode and standard deviation:

   ```python
   scores = [72, 85, 91, 85, 60, 78, 94]
   ```

   ```
   Mean: 80.71
   Median: 85
   Mode: 85
   Standard deviation: 11.77
   ```

   Round the mean and standard deviation to 2 decimal places with `round()`.
10. Use `calendar` to print the calendar for the month and year of the birthday entered. This goes last.

Example run (birthday `2009-02-14`, seed `7`, on November 26, 2026):

```
Today is Thursday, November 26, 2026
Enter your birthday (YYYY-MM-DD): 2009-02-14
You were born on a Saturday.
Enter a seed: 7
Random number: 42
Random colour: orange
Thinking...
Done!
Mean: 80.71
Median: 85
Mode: 85
Standard deviation: 11.77
   February 2009
Mo Tu We Th Fr Sa Su
                   1
 2  3  4  5  6  7  8
 9 10 11 12 13 14 15
16 17 18 19 20 21 22
23 24 25 26 27 28
```

Seeding makes `random` give the same results every time for the same seed.
That is how the tests can check it. Without the seed, the number changes on every run.

Then open `web.py`:

11. Update the header in `web.py`.
12. Install `requests` (see the lesson notes for the `pip` command).
13. Use `requests` to download https://www.python.org and print its status code: `Status code: 200`

`web.py` is not checked by the tests, since it needs the internet. Run it
yourself and make sure you see `Status code: 200`.

Finished early? Find another module that comes with Python
(https://docs.python.org/3/library/) and use it in `web.py` to do something
useful. Note its source the same way.

Keep track of every source you use. If a module appears in your assignment, you
will have to provide its source.

## Running your program

Open `main.py` (or `web.py`) and press the Run button in the top right corner of VS Code. Your output appears in the terminal at the bottom.

## Checking your work

Press **Ctrl+Shift+B** to run the tests on `main.py`. You will see one line per test:

```
[PASS] 1. Header is filled in
[FAIL] 2. Valentine's Day birthday, seed 7
```

When a test fails it shows what it expected. Fix your code and press Ctrl+Shift+B again. Keep going until all tests pass.

## Reminders

- Fill in every field of the header before you write any code.
- Write comments as you go, especially the source for each module.
- Output is matched exactly, including capitals, spaces and punctuation.
- Never name your own file after a module (`random.py`, `requests.py` and so on). Python would import your file instead of the real one.
- If `import requests` gives a `ModuleNotFoundError`, it is not installed yet. Go back to task 12.
