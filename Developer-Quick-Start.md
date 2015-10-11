Fireplace is mainly a Python project, so setting up a development environment should be straightforward if you are familiar with normal Python tools, but there are a couple of wrinkles to be aware of.

#### Instructions

1. Install Python 3.4 or above, as well as pip, and git. It's also generally useful to set up a [venv](https://docs.python.org/3/library/venv.html) at this time.
2. Clone the repository locally, e.g. `git clone https://github.com/jleclanche/fireplace.wiki.git`
3. Install requirements: `pip install -r /path/to/requirements.txt`
4. Run `boostrap.sh`, if running Bash, or `boostrap.ps1`, if under Powershell. This downloads and initializes card definitions.
5. Check that everything works: from `test` directory, run `py.test`

The `python-hearthstone` dependency is unversioned, so if you run into issues, try upgrading it with `pip install --upgrade --force-reinstall -r /path/to/requirements.txt`