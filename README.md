# python_keylogger

A small keylogger for Windows, written as a learning exercise.

It records typed keys, the title of the focused window, clipboard changes, and at startup the date, OS, computer name and network adapter addresses. Everything is appended to a local `keylog.txt`. It sends nothing over the network.

Dependencies are in `Project/requirements.txt` (`pynput`, `psutil`, `ifaddr`, `clipboard`). Run `python Project/keylogger.py` on Windows.

Use it only on your own machine. It is not maintained.
