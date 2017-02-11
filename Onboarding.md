# PHP
PHP version 7.1
### Windows
http://windows.php.net/download#php-7.1

Look for: VC14 x64 Non Thread Safe (2016-Dec-02 07:19:37)

1. After installing, copy php.ini-development and rename the copy to php.ini

1. Open php.ini

1. Uncomment the lines `extension=php_mbstring.dll`, `extension=php_openssl.dll`, `extension_dir = "ext"`, `extension=php_pdo_pgsql.dll`, and `extension=php_pgsql.dll`

1. Save

1. Install Visual C++ Redistributable for Visual Studio 2015 https://www.microsoft.com/en-us/download/confirmation.aspx?id=48145

# NodeJS
https://nodejs.org/en/download/

# Composer
### Windows
https://getcomposer.org/Composer-Setup.exe

Select your php.exe during setup

# Laravel
In your terminal, run: `composer global require "laravel/installer=~1.1"`

You should now have access to the laravel command.  If you don't, try closing all terminal windows and file explorer windows. You may also need to add the /bin directory of composer to your PATH if it didn't happen automatically.

Add to PATH: http://www.howtogeek.com/118594/how-to-edit-your-system-path-for-easy-command-line-access/

For more information, visit: https://laravel.com/docs/4.2
