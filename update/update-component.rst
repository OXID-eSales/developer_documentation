Update Component
================

The OXID Update Component provides tools for modernizing modules and updating your shop to version 8.0.

Installation
------------

Install the component using Composer:

.. code:: bash

    composer require oxid-esales/oxideshop-update-component:^v3.0.0

Available Commands
------------------

Module Modernization
~~~~~~~~~~~~~~~~~~~~

``oe:update:refactor-module``
    Applies general code refactoring to a module

``oe:update:upgrade-module``
    Upgrades module code to be compatible with OXID eShop 8

Shop Update
~~~~~~~~~~~

``oe:update:migrate-config-file``
    Migrates config.inc.php to .env and parameters.yaml files

``oe:update:migrate-config-database``
    Migrates configuration values from the database to parameters.yaml files

``oe:update:migrate-template-filters``
    Migrates Twig filter usage in template files (e.g. date_format() to date())

``oe:update:migrate-product-images``
    Migrates product images data from oxarticles to the new tables

``oe:update:drop-legacy-oxarticles-image-columns``
    Drops legacy image columns (OXPIC1-12, OXTHUMB, OXICON) from oxarticles table

Theme Configuration
~~~~~~~~~~~~~~~~~~~

``oe:update:migrate-theme-metadata``
    Migrates a theme's theme.php to metadata.yaml and config.yaml

``oe:update:migrate-theme-configuration``
    Migrates theme settings and the active theme state from the oxconfig table to the theme YAML configuration

``oe:update:migrate-theme-templates``
    Rewrites getViewThemeParam() template calls to the typed getThemeSettings() theme setting service

``oe:update:remove-theme-configuration``
    Removes theme configuration data from the oxconfig and oxconfigdisplay tables

Migrating a Theme Step by Step
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A theme is migrated in two parts: first its files are converted in the theme's own source, then the
converted theme is installed in the shop and its settings are moved out of the database. For the
order in which to run the commands above, see
:doc:`Theme Configuration Migration <theme-configuration-migration>`.

For detailed usage instructions, see:

* :doc:`Module Modernization <module-modernization>`
* :doc:`Update to 8.0 <update-to-8-0>`
* :doc:`Theme Configuration Migration <theme-configuration-migration>`

