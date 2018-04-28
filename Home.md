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

## Using Heroku
1. Install Gunicorn web server `pipenv install gunicorn`
1. Install the heroku CLI toolkit
    1. `sudo add-apt-repository "deb https://cli-assets.heroku.com/branches/stable/apt ./"`
    1. `curl -L https://cli-assets.heroku.com/apt/release.key | sudo apt-key add -`
    1. `sudo apt-get update`
    1. `sudo apt-get install heroku`
1. Log into heroku `heroku login`
1. Create a heroku app for the project
    1. In the project root `heroku create`
    1. Add a Procfile with the content `web: gunicorn --chdir todo-list index:app`
1. Deploy to heroku `git push heroku master`

## Installing MongoDB for Local Development

[Official Instruction Here](https://docs.mongodb.com/v3.4/tutorial/install-mongodb-on-ubuntu/#install-mongodb-community-edition)
