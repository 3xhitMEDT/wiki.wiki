# Getting started
The `autoload.php` from the `assets/php` folder must always be imported. The command `require_once` is used for this. First comes the constant variable `__DIR__` which selects the folder of the file. This is followed by a relative path to the file.<br>
Example: `require_once __DIR__ . '/assets/php/autload.php'`

# Components of the autoload
* basefunctions
  * PRODUCTIVE
  * dump
  * redirect
* Database

## basefunctions
### PRODUCTIVE
The base functions include the constant `PRODUCTIVE`, which indicates whether the system is in productive mode or not

### dump
The dump can be called with the function `fun_dump(text, to)`. If the system is in productive mode, the path is specified in 'to'. If the system is not in productive mode, 'text' is output.

### redirect
The redirect can be called with the function `fun_redirect(to)`. This redirects the user to 'to'.
If the function is called after the beginning of the HTML part (open Html tag), the program is aborted.

## Database
A database connection is automatically created, which can be accessed from anywhere using the variable `$var_dbConnection`.
If you want to use the variable in a function, the first line in the function must be `global $var_dbConnection;`.

# Serve/Test
To serve the PHP project, the command `php -S localhost:80` must be executed in the terminal in the root directory of the project.