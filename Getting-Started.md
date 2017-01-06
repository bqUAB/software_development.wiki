# Previous Requirements

We recommend (but it is not mandatory) the following development environment:

1. **Development OS:** Windows 10.
1. **Development IDE:** PhpStorm.
1. **Web stack:** XAMPP. This software has a web server, php, and a mariaDB database (formerly MySQL).
1. **Git:** GitHub. You first need to create an account at GitHub.com and then download and install the GitHub software.

## Setting up GitHub in PhpStorm
1. File->Settings->Version Control->GitHub
1. Choose the "Auth Type:" Token
1. Create API token
1. Log in with your credentials.

## Setting up git in PhpStorm

1. File->Default Settings->Version Control->git
1. Setting the path for Windows 10:
`C:\Users\<username>\AppData\Local\GitHub\PortableGit_<numbersandletters>\cmd\git.exe`

## Importing the GitHub repository as a PhpStorm project
1. Create a new project from a GitHub repository.
1. VCS->Checkout from Version Control->GitHub
1. Choose the desired repository and clone it to your PhpStorm's Projects.
 
For a detailed guide click [here](https://www.jetbrains.com/help/phpstorm/2016.2/cloning-a-repository-from-github.html).

## Setting up the PHP interpreter
1. File->Languages&Frameworks->PHP->CLI Interpreter->...->+ (Green plus)->Other Local...->PHP executable->...
1. Specify the path to the PHP executable:
`path\to\xampp\php\php.exe`

## Setting up PHP Code Sniffer
PhpStorm provides code style check through integration with the PHP Code Sniffer tool, which validates the code for consistence with a coding standard of your choice.

1. Open an administrator cmd window and type:
```
>cd c:\path\to\xampp\php
>pear install PHP_CodeSniffer
```

2. Once it's installed you need to tell PhpStorm to use it.
1. File->Languages&Frameworks->PHP->Code Sniffer->Configuration->...
1. Specify the path to the Code Sniffer file:
`path\to\xampp\php\phpcs.bat`

## Setting up PHP Code Sniffer as a PhpStorm inspection

1. File->Editor->Inspections
1. Select "PHP Code Sniffer validation" check box under the PHP node.
1. Select the Options you prefer.

In this project the options chosen were "Severity: Weak Warning" and the "Coding standard: PSR2" as [recommended](http://stackoverflow.com/questions/21288459/whats-a-good-standard-to-use-with-php-codesniffer/) by the Code Sniffer developer.

## Running Code Sniffer in the batch mode

To run the inspection of the code:

1. Code->Inspect Code.
2. Specify the inspection scope and profile.
3. View the inspection results in the "Inspection" tool window.

## Metrics

To analyze McCabe's [Cyclomatic Complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity/) we use the PhpMetrics plugin.

1. File->Settings->Plugins->Browse repositories->PhpMetrics->Install
2. Code->Run PhpMetrics on selected folder

To analyze Lines of Code (LOC) metrics we use the MetricsReloaded plugin.

1. File->Settings->Plugins->Browse repositories->MetricsReloaded->Install
2. Code->Calculate Metrics

## Setting up PHPUnit
PhpStorm provides unit testing integration with PHPUnit tool, which is a programmer-oriented testing framework for PHP.

## API

We use Swagger with the addition of a plugin.

File->Default Settings->Plugins->Browse repositories->Swagger Plugin->Install