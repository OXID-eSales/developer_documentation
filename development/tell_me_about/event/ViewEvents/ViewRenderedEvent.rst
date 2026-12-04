ViewRenderedEvent
=================

Namespace:

.. code-block:: php

    OxidEsales\EshopCommunity\Internal\Transition\ShopEvents\ViewRenderedEvent

This event will be dispatched after the shop has rendered the current
page for output. Before this event is sent, all processing of the current request
needs to be finished.

Headers, cookies and the decision whether a reverse proxy (varnish) may cache the response
belong in a ``kernel.response`` subscriber (see :doc:`../ShopGeneralEvents/KernelEvents`).
The event is not dispatched when a controller action returns or sets a ``Response``.
