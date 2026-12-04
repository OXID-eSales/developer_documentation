Symfony kernel events
=====================

Namespace:

.. code-block:: php

    Symfony\Component\HttpKernel\KernelEvents

Every request except generated images (:file:`getimg.php`) is handled by the Symfony HTTP kernel, so its standard
events are dispatched through the shop's event dispatcher, for example ``kernel.request``, ``kernel.controller``,
``kernel.response``, ``kernel.exception`` and ``kernel.terminate``. See the
`Symfony documentation <https://symfony.com/doc/current/reference/events.html>`_ for the complete list, the event
objects and when each event fires.

Use ``kernel.response`` to add headers or cookies to the outgoing response. It replaces the former
``BeforeHeadersSendEvent`` and ``ApplicationExitEvent``.

Usage example: a reverse proxy (varnish) module sets its cookies and decides per response whether the
proxy may cache it.

.. code-block:: php

    namespace MyVendor\MyModule\EventSubscriber;

    use Symfony\Component\EventDispatcher\EventSubscriberInterface;
    use Symfony\Component\HttpFoundation\Cookie;
    use Symfony\Component\HttpKernel\Event\ResponseEvent;
    use Symfony\Component\HttpKernel\KernelEvents;

    class ResponseHeadersSubscriber implements EventSubscriberInterface
    {
        public static function getSubscribedEvents(): array
        {
            return [KernelEvents::RESPONSE => 'onKernelResponse'];
        }

        public function onKernelResponse(ResponseEvent $event): void
        {
            if (!$event->isMainRequest()) {
                return;
            }

            $headers = $event->getResponse()->headers;
            $headers->set('X-Cache-Tags', 'start');
            $headers->setCookie(Cookie::create('my_module', 'value'));
        }
    }

Register the subscriber with the ``kernel.event_subscriber`` tag as described in :doc:`../event_example`.

.. Note::

    The error page for an exception is rendered in a sub-request, so ``kernel.response`` fires twice for a
    failed request. Check ``$event->isMainRequest()`` to act once.

.. Note::

    The shop's ``CacheControlListener`` handles ``kernel.response`` after subscribers with the default priority.
    When the response sets cookies, as in the example, or a session is active, it replaces ``public`` and
    ``s-maxage`` with ``private``. On responses that have no cache policy of their own it sets the
    ``Cache-Control`` header from the
    :doc:`container parameter </development/modules_components_themes/project/configuration/container_parameters>`
    ``oxid_esales.http.default_cache_control``.
