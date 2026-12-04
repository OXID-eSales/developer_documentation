Understanding system-wide caching
#################################

Overview of the default PSR-6 caching implementation
====================================================

System-wide caching uses `PSR-6 cache standards <https://www.php-fig.org/psr/psr-6/>`__.

Cache Item Pool Interface
-------------------------

The :class:`CacheItemPoolInterface` offers functions to access, store, and remove cache items. It is utilized by all cache components throughout the system and can be accessed through the DI container.

For more information about the :class:`CacheItemPoolInterface`, see `Psr\Cache\CacheItemPoolInterface <https://www.php-fig.org/psr/psr-6/#cacheitempoolinterface>`__.

Implementation of Interface
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The default implementation is :class:`GenerationalTagAwareAdapter`, which implements the
`PSR-6 standards <https://www.php-fig.org/psr/psr-6/>`__. It keeps the items in a Symfony
:class:`PhpFilesAdapter` wrapped in a :class:`TagAwareAdapter`, in one directory per shop and cache
generation. Clearing the shop cache starts a new generation.

For more information about the Symfony PHP files adapter, see
`PHP Files Cache Adapter <https://symfony.com/doc/current/components/cache/adapters/php_files_adapter.html>`__.

Configuration
^^^^^^^^^^^^^

Default configuration is defined in the corresponding :file:`services.yaml` under :class:`Cache\\Adapter` as such:

.. code-block:: yaml

    Symfony\Component\Cache\Adapter\TagAwareAdapterInterface:

Replacing the Default Implementation
------------------------------------

Override the ``Symfony\Component\Cache\Adapter\TagAwareAdapterInterface`` service.
``Psr\Cache\CacheItemPoolInterface`` and ``Symfony\Contracts\Cache\TagAwareCacheInterface`` are aliases of it.
Keep the caches of the shops apart, for example with ``%oxid_esales.current_shop_id%`` in the namespace.

Clearing the shop cache starts a new generation of the default implementation and dispatches
``ClearShopCacheEvent`` for each cleared shop. A replacement has to clear the pool of that shop on this event.
:ref:`See examples <caching-tutorials-20240514>`


Shop Cache Cleaner Interface
----------------------------

The cleaner contract provides an easy way to clear all or specific shop-related caches.

.. code-block:: php

    public function clear(int $shopId): void;
    public function clearAll(): void;

Implementation of Cleaner Interface
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

:class:`ShopCacheFacade` implements the interface and guarantees the invocation of the appropriate services to purge all caches. It can be used via `DI`

Using the cache pool
====================

|procedure|

1. To use the :class:`CacheItemPoolInterface` is straightforward via Dependency Injection (DI):

.. code-block:: php

    public function __construct(private readonly CacheItemPoolInterface $cache)
    {
    }

.. note::

    To change the default implementation and use, for example, Redis-based caching as the default, follow the instructions in our :ref:`Switching to Redis <redis-caching-tutorial-20240514>` tutorial.

2. To clear shop caches:

.. code-block:: php

    public function __construct(private readonly ShopCacheCleanerInterface $cacheCleaner)
    {
    }

    // Specific shop
    $this->cacheCleaner->clear($shopId);

    // All shop cache clear
    $this->cacheCleaner->clearAll();

For more information, see the tutorials under :ref:`Caching examples <caching-tutorials-20240514>`.

Area specific services
======================

Module caching
--------------

* Caching functionalities for modules

.. code-block:: yaml

    OxidEsales\EshopCommunity\Internal\Framework\Module\Cache\ModuleCacheInterface:

* Subscribing to the module cache invalidation event

.. code-block:: yaml

    oxid_esales.module.cache.invalidate_module_cache_event_subscriber:
