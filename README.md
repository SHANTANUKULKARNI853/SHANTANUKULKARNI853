import re
from datetime import date

QUOTES = [
    ("Talk is cheap. Show me the code.", "Linus Torvalds"),
    ("First, solve the problem. Then, write the code.", "John Johnson"),
    ("Code is like humor. When you have to explain it, it's bad.", "Cory House"),
    ("Make it work, make it right, make it fast.", "Kent Beck"),
    ("Any fool can write code that a computer can understand. Good programmers write code that humans can understand.", "Martin Fowler"),
    ("Programs must be written for people to read, and only incidentally for machines to execute.", "Harold Abelson"),
    ("Premature optimization is the root of all evil.", "Donald Knuth"),
    ("The best way to predict the future is to invent it.", "Alan Kay"),
    ("Everyone knows that debugging is twice as hard as writing a program in the first place.", "Brian Kernighan"),
    ("Before software can be reusable it first has to be usable.", "Ralph Johnson"),
    ("Perfection is achieved, not when there is nothing more to add, but when there is nothing left to take away.", "Antoine de Saint-Exupery"),
    ("The only way to learn a new programming language is by writing programs in it.", "Dennis Ritchie"),
    ("Software is eating the world.", "Marc Andreessen"),
    ("Good design is as little design as possible.", "Dieter Rams"),
    ("Code never lies, comments sometimes do.", "Ron Jeffries"),
    ("Fix the cause, not the symptom.", "Steve Maguire"),
    ("The function of good software is to make the complex appear to be simple.", "Grady Booch"),
    ("Truth can only be found in one place: the code.", "Robert C. Martin"),
    ("Programming isn't about what you know; it's about what you can figure out.", "Chris Pine"),
    ("A user interface is like a joke. If you have to explain it, it's not that good.", "Martin LeBlanc"),
    ("Deleted code is debugged code.", "Jeff Sickel"),
    ("Simplicity is the soul of efficiency.", "Austin Freeman"),
]

# Same quote all day, a new one each day (UTC), cycling through the list
text, author = QUOTES[date.today().toordinal() % len(QUOTES)]
block = (
    "<!-- QUOTE:START -->\n"
    f'> 💬 *"{text}"* — **{author}**\n'
    "<!-- QUOTE:END -->"
)

with open("README.md", encoding="utf-8") as f:
    readme = f.read()

updated = re.sub(
    r"<!-- QUOTE:START -->.*?<!-- QUOTE:END -->",
    lambda _: block,
    readme,
    flags=re.S,
)

with open("README.md", "w", encoding="utf-8") as f:
    f.write(updated)
