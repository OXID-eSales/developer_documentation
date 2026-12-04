Rate Limiting
=============

Since OXID eShop 8.0 one rule-driven rate limiter covers every request handled by the shop kernel:
storefront pages, widgets, admin and JSON controllers alike. Requests that routing answers itself
(unknown paths and SEO URLs with ``404``, wrong methods with ``405``, outdated SEO URLs with a redirect)
do not reach it. It is **enabled by default** with a single rule that limits API requests (paths under
``/api/`` and JSON routes) per client IP; storefront pages are not limited unless you add rules.

The limiter replaces the API limiter introduced in OXID eShop 7.5. The parameters of the old limiter
(``oxid_esales.rate_limiter.enabled``, ``limit``, ``interval``, ``policy`` and ``excluded_routes``) have no
effect, and its ``ClientIdentifierProviderInterface`` does not exist. Use the ``api`` rule and the
``oxid_esales.rate_limiter.storefront.*`` parameters instead. All rules use a sliding window, and
``X-RateLimit-*`` headers are only sent with the ``429`` response.

Configuration
-------------

Configure the limiter in :file:`var/configuration/parameters.yaml` (rebuild the container
cache afterwards, for example with ``oe:cache:clear``):

|example|

.. code:: yaml

    parameters:
        oxid_esales.rate_limiter.storefront.enabled: true
        oxid_esales.rate_limiter.storefront.excluded_routes: []
        oxid_esales.rate_limiter.storefront.excluded_ips: []
        oxid_esales.rate_limiter.storefront.rules:
            - { id: api, format: json, key: ip, limit: 100, interval: '60 seconds' }

Parameters
^^^^^^^^^^

``oxid_esales.rate_limiter.storefront.enabled``
    Enable or disable the limiter. Default: ``true``

``oxid_esales.rate_limiter.storefront.rules``
    The list of rules (see below). Default: the single ``api`` rule shown above.
    Overriding replaces the whole list.

``oxid_esales.rate_limiter.storefront.excluded_routes``
    URL paths (exact or ``*`` wildcard) exempt from all rules. Default: ``[]``

``oxid_esales.rate_limiter.storefront.excluded_ips``
    Exact client IP addresses, no CIDR ranges. Default: ``[]``

Client IPs honor the ``oxid_esales.request.trusted_proxies`` parameter.

Rules
-----

Each rule is a map with the following keys:

``id``
    A unique identifier for the rule.

``format`` (optional)
    The request format the rule applies to. ``json`` matches every request to a path under ``/api/``
    and controllers routed with ``#[Route(..., format: 'json')]``; a format declared on the route takes
    precedence over the ``/api/`` default. The ``Accept`` header is not considered.

``cl`` / ``fnc`` (optional)
    The controller key and function the rule applies to. ``fnc`` may be a single value or a list.

A rule with neither ``format`` nor ``cl`` nor ``fnc`` matches **every** request (a blanket limit).

``key``
    How the client is identified for this rule:

    - ``user`` — the logged-in user id, falling back to the client IP for anonymous requests
    - ``ip`` — the client IP
    - ``email`` — the submitted login name combined with the client IP; requests without a
      login name are not counted

``limit`` / ``interval``
    Maximum number of requests per interval, where ``interval`` is a relative time string such as
    ``'60 seconds'`` or ``'5 minutes'``.

Matching rules are checked in a fixed order, ``ip`` rules first, then ``user``, then ``email``, regardless of
their position in the list. A request is rejected as soon as a rule is exceeded; the rules after it are not
charged. Keys are stored hashed — raw IPs, user ids and login names never reach the storage.

Protecting sensitive actions
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For login, pair a per-IP rule with a per-email rule. Limits are illustrative:

|example|

.. code:: yaml

    parameters:
        oxid_esales.rate_limiter.storefront.rules:
            - { id: api,             format: json,                        key: ip,    limit: 100, interval: '60 seconds' }
            - { id: global,          key: user,                                       limit: 100, interval: '60 seconds' }
            - { id: login_ip,        fnc: ['login', 'login_noredirect'], key: ip,     limit: 30,  interval: '5 minutes' }
            - { id: login_email,     fnc: ['login', 'login_noredirect'], key: email,  limit: 5,   interval: '1 minute' }
            - { id: forgotpwd_email, cl: forgotpwd,  fnc: forgotpassword, key: email, limit: 3,   interval: '15 minutes' }
            - { id: register_ip,     cl: register,   fnc: registeruser,   key: ip,    limit: 5,   interval: '10 minutes' }
            - { id: contact_ip,      cl: contact,    fnc: send,           key: ip,    limit: 5,   interval: '10 minutes' }

Response
--------

When a rule is exceeded the shop returns ``429 Too Many Requests`` with ``Retry-After``,
``X-RateLimit-Limit``, ``X-RateLimit-Remaining`` and ``X-RateLimit-Reset`` headers. The body follows
the request's preferred format: an RFC 7807 problem
(``{"type": "https://tools.ietf.org/html/rfc2616#section-10", "title": "An error occurred", "status": 429,
"detail": "Too Many Requests"}``) for ``/api/`` requests, JSON routes and clients sending
``Accept: application/json``, a generic HTML error page otherwise. Rejected requests are logged at level ``info``,
so a flood does not fill the log at the default log level (see ``oxid_esales.http.exceptions``). Storage failures never block requests; they are logged.

Blocked-Request Event
---------------------

On every blocked request the limiter dispatches
``OxidEsales\EshopCommunity\Internal\Framework\RateLimiter\Storefront\Event\RateLimitExceededEvent``.

Storage Backend
---------------

By default counters and locks are stored on the local filesystem, per node. For clustered setups,
override both services in :file:`var/configuration/services.yaml` with shared implementations (for example Redis):

|example|

.. code:: yaml

    services:
        oxid_esales.rate_limiter.storefront.cache:
            class: Symfony\Component\Cache\Adapter\RedisAdapter
            arguments: [ '@my_redis_client', 'rate_limiter', 0 ]

        oxid_esales.rate_limiter.storefront.lock_store:
            class: Symfony\Component\Lock\Store\RedisStore
            arguments: [ '@my_redis_client' ]

With the filesystem backend, schedule ``oe:rate-limiter:prune`` (for example daily, via cron) to
delete expired buckets. Redis needs no pruning. ``RedisAdapter`` is not pruneable, so with the override above,
``oe:rate-limiter:prune`` and ``oe-console list`` fail with a ``TypeError``.
