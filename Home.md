# A ToDo App Used to Learn Python Flask Development

## Setup Virtual Python Env
1. Get the pip installer `wget https://bootstrap.pypa.io/get-pip.py -O get-pip.py`
1. Install pip `sudo -H python3 get-pip.py`
1. Install pipenv `sudo -H pip3 install pipenv`
1. cd to the applications root directory
1. Create the virtual env `pipenv --three`
1. Install Flask `pipenv install flask`
1. As I develop in VSCode I install a linter and formatter as dev dependencies `pipenv install pylint --dev` & `pipenv install autopep8 --dev` (**optional**)
1. You will need to tell VSCode where the pipenv environment is stored (**optional**)
    1. Get the path to the virtual env `pipenv --venv`
    1. Put it in your workspace settings as `"python.pythonPath": "_path to env_"`
