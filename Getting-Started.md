# Previous Requirements
We recommend (but it is not mandatory) the following development environment:

1. **Development OS:** Windows 10
1. **Development IDE:** PhpStorm.
1. **Web stack:** XAMPP. This software has a web server, php, and a mariaDB database.
1. **Git:** You first need to create an account at GitHub.com and then download and install the GitHub software.

## Setting up git in PhpStorm
Configure git:

File->Default Settings-> Version Control->git

Setting the path for Windows 10:

C:\Users\<username>\AppData\Local\GitHub\PortableGit_<numbersandletters>\cmd\git.exe

## Codestyle
Options available

1. [Php Sniffer Tool](https://www.jetbrains.com/help/phpstorm/2016.2/using-php-code-sniffer-tool.html)
1. [Php Checkstyle](https://github.com/PHPCheckstyle/phpcheckstyle)
1. [Php Code checker](http://phpcodechecker.com/)
1. [Php Beautifier](http://www.cleancss.com/php-beautify/?_ga=1.34520289.1710471924.1480661091)


## Google Drive
This approach is not longer used. The reason is that Google Drive support for web servers has been deprecated.
~~For this web app we will use Google Drive for Windows to store the images in a public folder. This means that the images can be accessed by just pointing to a web address. To create a public folder in Google Drive:~~

~~1. Create a new folder and then right click it and share it.~~
~~2. On the sharing options select Advanced Configuration.~~
~~3. Change Who has access to Everyone who has the link.~~

~~That link is going to be used in the application to retrieve the images to display.~~