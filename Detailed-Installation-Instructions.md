## Fireplace and Python installation

Fireplace is written in Python and requires a minimum of Python 3.5 to run.

### Python environment for UNIX/Linux

Use your package manager to install Python 3.5 Do **not** uninstall Python 2.7 or 3.4.3 if your distro runs it as many system scripts are dependent on these files.

Example: `sudo apt-get install python3`

If your distro does not include Python 3.5, build it from source as follows:

```
wget https://www.python.org/ftp/python/3.5.1/Python-3.5.1.tgz
tar zxvf Python-3.5.1.tgz
cd Python-3.5.1
./configure
make
sudo make install
```

Test your install by typing:

`python3 --version`

Ensure that this reports Python 3.5 or later.

Note that you must generally use `python3` and `pip3` (pip is Python's package installer) to use Python 3.5. The default `python` binary usually defaults to 2.7. Do **not** change your `/usr/bin/python` symbolic link to point to a different Python install. This will break many system commands and functions on many distros.

To work around this problem, you can place the following at the end of `~/.profile`:

`alias python=python3`

You must also ensure that the current directory is included in Python's search path so that fireplace can find its own packages. To do this type:

`PYTHONPATH=.`

You can make this the default by placing the following at the end of `~/.profile`:

`export PYTHONPATH=.`

### Python environment for Windows

We recommend using the 64-bit Python 3.5 installer which can be downloaded here: https://www.python.org/ftp/python/3.5.1/python-3.5.1-amd64.exe

You should select `pip` and `Add Python to environment variables` in the installer and accept the default installation directory.

**NOTE**: Do not choose an installation directory with spaces in the pathname. This will cause Python to fail.

Once Python is installed, perform the following steps:

- Click the Start Menu, right-click Computer and choose Properties
- Select Advanced system settings from the left-hand pane
- Click the Environment Variables button
- In the System variables panel, click New...
- Create a variable called `PYTHONHOME` with the value `C:\Python35` (or wherever you installed Python)
- Repeat this process to create a variable called `PYTHONPATH` with the value `.` (a single dot)
- Click OK

Test your Python install as follows:

- Open a command prompt (press START+R, type `cmd` and press Enter)
- Type `python --version` and ensure that `Python 3.5` or later is displayed

### Python package installer installation (pip) (all platforms)

At the prompt, type:

`python -m ensurepip --upgrade`

If pip does not install or upgrade correctly, use the pip bootstrapper as follows:

```
wget https://bootstrap.pypa.io/get-pip.py
```
(Windows users must download the file with a browser)

`python get-pip.py`

### Development environment for Windows

We recommend you use Visual Studio 2015 Community Edition or later to work with fireplace.

Download Visual Studio from https://www.visualstudio.com/ and select `Python Tools for Visual Studio` and `Git extensions (3rd party)` in the installer options.

### Install and test fireplace (all platforms)

You must clone fireplace from GitHub as follows:

`git clone https://github.com/jleclanche/fireplace` (or the fork you wish to use)
`cd fireplace`

(Visual Studio users: you can also use the GitHub extension accessible via Team Explorer to clone the repository)

`pip install hearthstone`

Now test that your fireplace installation works as follows:

`python tests/full_game.py`

You should see a log of a run of Hearthstone being played if everything is working correctly.

### Creating a Visual Studio solution for fireplace (Windows)

- Create a New Solution and select `Other Languages -> Python -> From Existing Python code` in the project type pane. Select your `fireplace` folder as the location and untick both `Create directory for solution` and `Create new Git repository`.
- Add the same folder into the `Enter any search paths your project needs` panel and click Next.
- In the drop-down to select the Python interpreter, choose `Python 64-bit 3.5` and click Next.
- Click Finish.

We recommend you save the solution and project file in a separate branch so that you can re-merge it and get your solution files back when you need to update the repo with new changes from GitHub. This can be done as follows:

- Right-click the master branch in GitHub extensions and select `New Local Branch From...`. Give it a name.
- Stage and commit the `fireplace.sln` and `fireplace.pyproj` files.

To test the solution, right-click on `tests\full_game.py` and choose `Set as Startup File` from the menu. Press CTRL+F5 or choose `Debug -> Start Without Debugging` from the menu bar. You should see the log of a Hearthstone game. If it fails, right-click the `fireplace` project, choose `Properties` and ensure that `Working Directory` in the `General` pane contains `.` (a single dot) and try again.





