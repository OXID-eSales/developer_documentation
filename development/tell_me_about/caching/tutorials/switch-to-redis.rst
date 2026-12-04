Switching to Redis
==================
.. _redis-caching-tutorial-20240514:

Replace the default cache implementation with the
`Symfony Redis tag-aware adapter <https://symfony.com/doc/current/components/cache/adapters/redis_adapter.html>`__.

|prerequisites|

* You have a running Redis server which is accessible from the PHP application.

  For more information, see `How to Deploy and Run Redis in a Docker Container <https://redis.io/learn/operate/orchestration/docker>`__.

* The Redis server uses the ``noeviction`` or a ``volatile-*`` eviction policy (``maxmemory-policy``). With other
  policies, the tag-aware adapter does not save items.

* PHP has the ``redis`` extension.

|procedure|

1. Create an event subscriber that clears the Redis pool of the shop named by ``ClearShopCacheEvent``. The shop
   dispatches this event for every shop whose cache it clears, which is not always the current shop.

.. code-block:: php

    <?php

    namespace MyVendor\MyComponent\Cache;

    use OxidEsales\EshopCommunity\Internal\Framework\Cache\Event\ClearShopCacheEvent;
    use Redis;
    use Symfony\Component\Cache\Adapter\RedisTagAwareAdapter;
    use Symfony\Component\EventDispatcher\EventSubscriberInterface;

    class ClearRedisCacheSubscriber implements EventSubscriberInterface
    {
        public function __construct(private readonly Redis $redis)
        {
        }

        public static function getSubscribedEvents(): array
        {
            return [ClearShopCacheEvent::class => 'clearPool'];
        }

        public function clearPool(ClearShopCacheEvent $event): void
        {
            (new RedisTagAwareAdapter($this->redis, 'cache_items_shop_' . $event->getShopId()))->clear();
        }
    }

2. In :file:`src/Cache/services.yaml`, override the ``Symfony\Component\Cache\Adapter\TagAwareAdapterInterface``
   service and register the subscriber. The key point here is the namespace: it keeps the caches of the shops apart
   and has to match the namespace in the subscriber. In the ``cache.redis.dsn`` parameter, use the DSN of your own
   Redis server.

.. code-block:: yaml

    parameters:
        cache.redis.dsn: 'redis://localhost:6379'

    services:
        _defaults:
            autowire: true

        Redis:
            class: Redis
            factory: ['Symfony\Component\Cache\Adapter\RedisAdapter', 'createConnection']
            arguments: ['%cache.redis.dsn%']

        Symfony\Component\Cache\Adapter\TagAwareAdapterInterface:
            class: Symfony\Component\Cache\Adapter\RedisTagAwareAdapter
            arguments:
                $redis: '@Redis'
                $namespace: 'cache_items_shop_%oxid_esales.current_shop_id%'

        MyVendor\MyComponent\Cache\ClearRedisCacheSubscriber:
            tags: ['kernel.event_subscriber']

3. In the root service YAML file of the component, import the new services:

.. code-block:: yaml

    imports:
        - { resource: src/Cache/services.yaml }

|result|

After the installation of the component, the default filesystem caching is replaced with the new Redis-based caching.
