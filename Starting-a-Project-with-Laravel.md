1. Create a base project

   ```bash
   $  /Users/ram/composer.phar create-project laravel/laravel curator --prefer-dist
   ```
1. Change directory to the project

   ```bash
   $ cd curator/
   ```
1.  Add [Confide](https://github.com/zizaco/confide) and [Entrust](https://github.com/zizaco/entrust)

   ```bash
   $ /Users/ram/composer.phar require zizaco/confide='~4.0'
   $ /Users/ram/composer.phar require zizaco/entrust='~1.2'
   ```
1. Add datatable support
   
   ```bash
   $ /Users/ram/composer.phar require bllim/datatables="~1.3"
   ```

1. Add [generators]() support for development

   ```bash
   $ /Users/ram/composer.phar require --dev way/generators="~2.0"
   ```
1. Add [phpunit]() support for development

   ```bash
   $ /Users/ram/composer.phar require --dev phpunit/phpunit="~4.0"
   ```
1. Add [Mockery]() support for development and mock objects

   ```bash
   $ /Users/ram/composer.phar require --dev "mockery/mockery"="~0.9"
   ```
1. Add [Woodling]() support for development

   ```bash
   $ /Users/ram/composer.phar require --dev "summerstreet/woodling"="~0.1.6"
   ```
1. Add [IDE Helper]() support for development

   ```bash
   $ /Users/ram/composer.phar require --dev "barryvdh/laravel-ide-helper"="~1.11"
   ```