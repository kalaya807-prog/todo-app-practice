# CI fix notes

1. Python 3.7 is not on the new Ubuntu runners. Moved to 3.11.
2. numpy 1.16.0 does not install on Python 3.11. Moved to 1.26.4 (only this package).
3. Tests imported todo_app (the package is todo) and called mark_done (now complete_task). Fixed the tests, not the app.
4. The green build was lying: the cache key venv-Linux never changes and install is skipped on a cache hit. requirements.txt said pytest 8.3.4, but 7.4.4 was used.
5. Fix: setup-python pip cache keyed on requirements.txt, install on every run, pip freeze check, Python 3.11 and 3.12.
