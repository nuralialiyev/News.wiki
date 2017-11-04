OpenStack Style Guidelines
OpenStack has a set of style guidelines for clarity. OpenStack is a very large code base (over 1 Million lines of python), spanning dozens of git trees, with over a thousand developers contributing every 12 months. As such common style helps developers understand code in reviews, move between projects smoothly, and overall make the code more maintainable.
Step 0
Step 1: Read pep8
Step 2: Read pep8 again
Step 3: Read on
General
[H903] Use only UNIX style newlines (\n), not Windows style (\r\n)
It is preferred to wrap long lines in parentheses and not a backslash for line continuation.
[H201] Do not write except:, use except Exception: at the very least. When catching an exception you should be as specific so you don't mistakenly catch unexpected exceptions.
[H101] Include your name with TODOs as in # TODO(yourname). This makes it easier to find out who the author of the comment was.
[H105] Don't use author tags. We use version control instead.
[H106] Don't put vim configuration in source files (off by default).
[H904] Delay string interpolations at logging calls (off by default).
Do not shadow a built-in or reserved word. Shadowing built -in or reserved words makes the code harder to understand.