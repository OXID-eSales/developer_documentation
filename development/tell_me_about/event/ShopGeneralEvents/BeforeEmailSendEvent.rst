BeforeEmailSendEvent
====================

Namespace:

.. code-block:: php

    OxidEsales\EshopCommunity\Internal\Transition\ShopEvents\BeforeEmailSendEvent

This event will be dispatched by ``Email::send()`` before the email is sent. Subscribers may change the ``Email``
object that ``getEmail()`` returns.

Usage example: a module changes the body of every email before it is sent.
