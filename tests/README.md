Run PHPUnit
===========

1. OXID eShop(>=v6.2.4) install with full setup and database.
2. Remove OXID Testing-Library (^v5), because it has a very old phpunit version (v4).
    `composer remove oxid-esales/testing-library --no-scripts`
3. Install PHPUnit ^8.5.52 (requires PHP >=7.2)
    `composer require --dev "phpunit/phpunit:^8.5.52" --no-scripts`
4. Activate Module
5. Run `./source/modules/pc/redirect404/run_module_tests.sh`

System requirements
-------------------

*. OXID eShop Version >CE-v6.2.4
*. PHPUnit ^8.5.52 (PHP >=7.2)


