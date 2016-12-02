# Previous Requirements
We recommend (but it is not mandatory) the following development environment:

1. **Development OS:** Windows 10.
1. **Development IDE:** PhpStorm.
1. **Web stack:** XAMPP. This software has a web server, php, and a mariaDB database.
1. **Git:** GitHub. You first need to create an account at GitHub.com and then download and install the GitHub software.

## Setting up GitHub in PhpStorm
File->Settings->Version Control->GitHub

Choose the Auth Type: Token

Create API token

Log in with your credentials.

## Setting up git in PhpStorm

File->Default Settings->Version Control->git

Setting the path for Windows 10:

`C:\Users\<username>\AppData\Local\GitHub\PortableGit_<numbersandletters>\cmd\git.exe`

## Importing the GitHub repository as a PhpStorm project
We need to create a new project from a GitHub repository.

VCS->Checkout from Version Control->GitHub

You choose the desired repository and clone it to your PhpStorm's Projects. For more information click [here](https://www.jetbrains.com/help/phpstorm/2016.2/cloning-a-repository-from-github.html).

## Setting the PHP interpreter
File->Languages&Frameworks->PHP->CLI Interpreter->...->+ (Green plus)->PHP executable->Other Local...

Specify the path to the PHP executable:

`path\to\xampp\php\php.exe`

## PHP Code Sniffer
PhpStorm provides code style check through integration with the PHP Code Sniffer tool, which validates the code for consistence with a coding standard of your choice.

Open an administrator cmd window and type

`>cd c:\path\to\xampp\php`

`>pear install PHP_CodeSniffer`

Once it's installed you need to tell PhpStorm to use it.

File->Languages&Frameworks->PHP->Code Sniffer->Configuration->...

Specify the path to the Code Sniffer file:

`path\to\xampp\php\phpcs.bat`

## API
We use Swagger with the addition of a plugin.

File->Default Settings->Plugins->Browse repositories->Swagger Plugin->Install