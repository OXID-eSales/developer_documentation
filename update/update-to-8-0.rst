Update to 8.0
=============

This document describes patches and minor updates of OXID eShop. Follow the steps below to update the compilation from
an existing version to a newer version.

.. note::
    Updates should always be installed in a test or development environment. Backup the shop files and the database
    before updating. :doc:`Disable all modules </development/modules_components_themes/module/deactivation/index>` and check whether the shop works in general. After updating, test the shop
    again, paying special attention to the ordering process as well as payment and shipping methods.

.. note::
   To execute commands via the command line, open a shell in the shop root directory and run commands in there.

.. |schritt| image:: ../media/icons/schritt.jpg
               :class: no-shadow

|schritt| Optional: Update Composer
-----------------------------------------------------
Please read the `Composer documentation <https://getcomposer.org/doc/03-cli.md#self-update-selfupdate>`_ for more information.

.. hint::

    The version of the composer must correspond to the supported one in the metapackage.

|schritt| Specifying the target version of the update
-----------------------------------------------------
In the :file:`composer.json` file, the version of the metapackage must be updated.

Example of an update for a Community Edition 7.x.y to 8.0.0:

.. code:: bash

   composer require --no-update oxid-esales/oxideshop-metapackage-ce:v8.0.0

.. hint::

   The name of the metapackage must be adapted to the used shop edition.

|schritt| Updating dependencies
-------------------------------
Specify the :command:`--no-dev` parameter if the development-related files are not required.

.. code:: bash

   composer update --no-plugins --no-scripts --no-dev

|schritt| Obtaining new compilation
-----------------------------------
The following command executes all scripts to obtain the new compilation. For shop files, you will need to confirm
that the update will overwrite the existing files. Theme packages are not copied, their ``assets`` directory is linked
to ``source/out/<theme-id>`` without asking.

.. code:: bash

   composer update --no-dev

.. warning::

    For theme packages with an ``assets`` directory, this command replaces ``source/out/<theme-id>`` with a link
    to that directory. Files in ``source/out/<theme-id>`` are removed.

|schritt| Deleting cache files
----------------------------------

The composer plugin clears the shop cache at the end of ``composer update``. If it shows a warning that the cache
could not be cleared, clear it manually:

.. code:: bash

    rm -rf source/tmp/*

    bin/oe-console oe:cache:clear

|schritt| Migrating database
-----------------------------

.. code:: bash

   ./vendor/bin/oe-console oe:database:migrate

|schritt| Migrating product images
----------------------------------

After migrating the database, an additional step is required to migrate product image data to the new structure using the ``update-component`` command.

.. code:: bash

    ./vendor/bin/oe-console oe:update:migrate-product-images 5000

parameters:

* `batch-size` (optional):

  - Accepts an integer value

  - Default: ``5000``

  - Controls the number of products migrated per transaction

|schritt| Optional: Dropping legacy image columns
-------------------------------------------------

After successfully migrating product images, you can optionally remove the legacy image columns from the ``oxarticles`` table:

.. code:: bash

    ./vendor/bin/oe-console oe:update:drop-legacy-oxarticles-image-columns

.. warning::

    This operation is **irreversible**! Only run this command after verifying that the image migration was successful.
    The command will drop columns: OXPIC1-12, OXTHUMB, OXICON.

Use the ``--force`` option to skip the confirmation prompt:

.. code:: bash

    ./vendor/bin/oe-console oe:update:drop-legacy-oxarticles-image-columns --force

|schritt| Optional: Generating views
------------------------------------
Depending on changes and shop edition you might see the maintenance mode in the shop as long as the views are not
generated again.

.. code:: bash

   ./vendor/bin/oe-eshop-db_views_generate

.. hint::

   Usually required when updating an Enterprise Edition.

This completes the updating process.


.. Intern: oxbaix, Status:
