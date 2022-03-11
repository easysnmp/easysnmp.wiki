# Tools used here
* Pyenv
* Pipenv

You are more than welcome to use your system-managed version of Python 2.7 if desired. However I highly recommend using virtualenvs to ensure that your package dependencies do not conflict with other packages you may have installed.

# Steps

These steps assume that your working directory is where Easysnmp has been cloned/extracted to.

1. Create a local Python 2.7 installation with debug symbols
   * `pyenv install 2.7.18 --debug`
2. Create the virtual environment (and enter a shell)
   * `pipenv --python /home/$USER/.pyenv/versions/2.7.18-debug/bin/python2.7 shell`
3. Ensure Pip is installed properly with dependencies
   * `curl https://bootstrap.pypa.io/pip/2.7/get-pip.py | python`
   * `pip install six`
   * `pip install --upgrade setuptools`
4. Build easysnmp and install using a symbolic link
   * `python setup.py build --debug`
   * `pip install -e .`

# Running tests

`python -m pytest -c ./setup-py2.7.cfg`
