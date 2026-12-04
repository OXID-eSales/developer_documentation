Logger Usage
============

OXID eShop provides a `PSR-3 <https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md>`__
compatible logging mechanism.

Usage
-----

In a nutshell, you would log something in your code like this:

.. code:: php

        $logger = Registry::getLogger();
        $logger->warning('Some message ...', [__CLASS__, __FUNCTION__]);

Configuration and extension
---------------------------

The active logging level is defined by the environment variable ``OXID_LOG_LEVEL`` (default: ``error``).

Changing logging level value allows to log system messages selectively, by ignoring less critical ones
(see `PSR-3 log level hierarchy <https://www.php-fig.org/psr/psr-3/#5-psrlogloglevel>`__).


  |example| *setting log level as an environment variable*

.. code:: bash

    export OXID_LOG_LEVEL=warning


setting logging level to ``warning`` will make logging system process events with the following levels:

- ``warning``
- ``error``
- ``critical``
- ``alert``
- ``emergency``

at the same time, ``debug``, ``info`` and ``notice`` events will be ignored.


When operating an OXID eShop, there may be very specific requirements to the logging mechanism.
Being an e-commerce framework, OXID eShop provides a simple and straight forward default logging mechanism.
You may want to use different channels for the different log levels in different environments and each channel may
require its own configuration.
You are able to adapt the logging to your needs by quickly :doc:`implementing a project and environment specific logger <custom_logger_implementation>`.

Example log file entry
----------------------

Under the hood OXID eShop uses the `Monolog implementation <https://github.com/Seldaek/monolog>`__ of the PSR-3 interface.
As the ``\Monolog\Formatter\LineFormatter`` including stack traces is used, the log file contains the default
`Monolog log messages <https://github.com/Seldaek/monolog/blob/master/doc/message-structure.md>`__.

In the example below you can see a typical entry in :file:`source/log/oxideshop.log`. Errors handled by the HTTP
kernel are logged with the ``Uncaught PHP Exception`` prefix at a level that depends on the HTTP status
(see :doc:`../request_handling`):

::

    [2026-12-03 13:05:32] OXID Logger.ERROR: Uncaught PHP Exception Symfony\Component\HttpKernel\Exception\MethodNotAllowedHttpException: "" at RoutingListener.php line 56 {"exception":"[object] (Symfony\\Component\\HttpKernel\\Exception\\MethodNotAllowedHttpException(code: 0):  at /var/www/source/Internal/Framework/Http/Listener/RoutingListener.php:56, Symfony\\Component\\Routing\\Exception\\MethodNotAllowedException(code: 0):  at /var/www/vendor/symfony/routing/Matcher/Dumper/CompiledUrlMatcherTrait.php:42)
    [stacktrace]
    #0 /var/www/vendor/symfony/event-dispatcher/EventDispatcher.php(254): OxidEsales\\EshopCommunity\\Internal\\Framework\\Http\\Listener\\RoutingListener->onKernelRequest(Object(Symfony\\Component\\HttpKernel\\Event\\RequestEvent), 'kernel.request', Object(Symfony\\Component\\EventDispatcher\\EventDispatcher))
    #1 /var/www/vendor/symfony/event-dispatcher/EventDispatcher.php(206): Symfony\\Component\\EventDispatcher\\EventDispatcher::{closure:Symfony\\Component\\EventDispatcher\\EventDispatcher::optimizeListeners():249}(Object(Symfony\\Component\\HttpKernel\\Event\\RequestEvent), 'kernel.request', Object(Symfony\\Component\\EventDispatcher\\EventDispatcher))
    #2 /var/www/vendor/symfony/event-dispatcher/EventDispatcher.php(56): Symfony\\Component\\EventDispatcher\\EventDispatcher->callListeners(Array, 'kernel.request', Object(Symfony\\Component\\HttpKernel\\Event\\RequestEvent))
    #3 /var/www/vendor/symfony/http-kernel/HttpKernel.php(171): Symfony\\Component\\EventDispatcher\\EventDispatcher->dispatch(Object(Symfony\\Component\\HttpKernel\\Event\\RequestEvent), 'kernel.request')
    #4 /var/www/vendor/symfony/http-kernel/HttpKernel.php(77): Symfony\\Component\\HttpKernel\\HttpKernel->handleRaw(Object(Symfony\\Component\\HttpFoundation\\Request), 1)
    #5 /var/www/source/Internal/Framework/Http/ShopRunner.php(28): Symfony\\Component\\HttpKernel\\HttpKernel->handle(Object(Symfony\\Component\\HttpFoundation\\Request))
    #6 /var/www/source/index.php(17): OxidEsales\\EshopCommunity\\Internal\\Framework\\Http\\ShopRunner->run(Object(Closure))
    #7 {main}
    "} []


.. note::

    You can easily change this format by using a :doc:`custom logger implementation <custom_logger_implementation>`.
