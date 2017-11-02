This is how I set up Mac for development and data analysis.

### Install homebrew
http://brew.sh

`$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

### Setup github
https://help.github.com/articles/set-up-git/

```
$ git config --global user.name "Harry Wang"
$ git config --global user.email "harryjwang@gmail.com"
```
Caching your GitHub password in Git: https://help.github.com/articles/caching-your-github-password-in-git/

### Setup python and pip
python 2.7.10 comes with Mac Sierra: try `$ python`
install pip: `$ sudo easy_install pip`
install python 3 if needed: `$ brew install python3`, test with: `$ python3`

Note that `pip` is for Python 2.7 and `pip3` is for Python 3. These two package managers don’t share their site-package directory. If you want a python package for both pythons, you need to install it twice. Once via pip for Python 2.7 and once via pip3 for python 3.3.

### Setup virtual environment
it's a good idea to create isolated Python environments using virtualenv (https://virtualenv.pypa.io/en/stable/)

`$ sudo pip install virtualenv`

To create a virtual environment:
- go to the folder of the project, such as /datamining
- generate a venv folder for the virtual environment: `$ virtualenv venv`
- activate the environment:`$ source venv/bin/activate`
- install packages only in the newly created environment (if a requirement file is used): `$ pip install -r requirements.txt`

To create a python 3 virtual environment: `$ virtualenv -p python3 venv`

### Setup Atom
https://atom.io

- Install Atom
- Install packages:  
project manager: https://atom.io/packages/project-manager  
pep8 linter: https://atom.io/packages/linter-pep8  
js linter: https://atom.io/packages/linter-jshint  
css linter: https://atom.io/packages/linter-csslint (this linter could be annoying sometimes)  
minimap: https://atom.io/packages/minimap

### Setup MySQL
http://dev.mysql.com/downloads/mysql/

- If you already installed MySQL using DMG file and have problems, follow these steps to uninstall: http://stackoverflow.com/questions/1436425/how-do-you-uninstall-mysql-from-mac-os-x
- Install MySQL using DMG file: http://www.jianshu.com/p/fd3aae701db9 - **MAKE SURE YOU REMEMBER THE INITIAL PASSWORD!!** you need to add mysql to bash: double check that /usr/local/mysql/bin has mysql, then run `vim ~/.bash_profile` add the following line to the file: `PATH=$PATH:/usr/local/mysql/bin`, then `source ~/.bash_profile`, now you can `mysql -uroot -p` and then `You must reset your password using ALTER USER statement before executing this statement` then use `mysqladmin -u root -p password root` to set the password to "root"
- MySQL is added to System Preferences - you can use that to start MySQL automatically
- Install MySQL Workbench

***
