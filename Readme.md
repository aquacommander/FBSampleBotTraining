# PrestaShop 1.7 Back Office sample module

Add old back office controller with legacy and Smarty.
Add new back office controller with Symfony and Twig.
Create new console command.
Use Doctrine DBAL repository.
With simple phpunit test.

==For PrestaShop Development training only.==

### Prerequisites

- You need a shop with **PrestaShop 1.7.5.0** or higher.
- You need access to the **shell** of your server.
- You need **composer**.

You must install the test tools.

  ```
  $cd prestashop_root_directory
  $composer install
  ```

## Installing

- Download or clone module into modules directory of your PrestaShop installation
- Install module from Back Office

## Run the tests

  ```
  $cd prestashop_root_directory/modules/fbsample_botraining
  $./../../vendor/bin/phpunit --testdox
  ```  

## Versioning

We use [SemVer](http://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/aquacommander/FBSampleBotTraining). 

## Licensing

This source file is subject to the Academic Free License (AFL 3.0)
that is available through the world-wide-web at this URL:
http://opensource.org/licenses/afl-3.0.php
If you did not receive a copy of the license and are unable to
obtain it through the world-wide-web, please send an email
to license@prestashop.com so we can send you a copy immediately.
