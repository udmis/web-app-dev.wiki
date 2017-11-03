This is how I set up Mac for development and data analysis (with some links to Windows instructions).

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
Mac: python 2.7.10 comes with Mac Sierra: try `$ python`

Windows: download and install from https://www.python.org/downloads/windows/, make sure to include the following option during the installation:

![screenshot 2017-11-02 11 40 49](https://user-images.githubusercontent.com/595772/32336827-bf1b9174-bfc6-11e7-89d3-bc2dd8533b10.png)

Mac: install pip: `$ sudo easy_install pip`

Windows: pip should already be installed above

### Setup virtual environment
it's a good idea to create isolated Python environments using virtualenv (https://virtualenv.pypa.io/en/stable/)

Mac:

`$ sudo pip install virtualenv`

To create a virtual environment:
- go to the folder of the project, such as /datamining
- generate a venv folder for the virtual environment: `$ virtualenv venv`
- activate the environment:`$ source venv/bin/activate`
- install packages only in the newly created environment (if a requirement file is used): `$ pip install -r requirements.txt`
- quit virtual environment: `$ deactivate`

Windows:

`$ pip install virtualenv`

To create a virtual environment:
- go to the folder of the project, such as /datamining
- generate a venv folder for the virtual environment: `$ virtualenv venv`
- activate the environment:`> venv\Scripts\activate`
- install packages only in the newly created environment (if a requirement file is used): `$ pip install -r requirements.txt`
- quit virtual environment: `$ deactivate`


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