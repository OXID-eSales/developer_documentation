Request Handling
================

Since OXID eShop 8.0 every request to :file:`index.php`, :file:`widget.php` and :file:`admin/oxajax.php` is handled by
the `Symfony HTTP kernel <https://symfony.com/doc/current/components/http_kernel.html>`_. The shop controller builds a
Symfony ``Response``, the entry script sends it, and the standard kernel events are dispatched on the way
(see :doc:`event/ShopGeneralEvents/KernelEvents`).

Returning a Response
--------------------

A controller action may return a ``Symfony\Component\HttpFoundation\Response``. The shop sends it as it is and skips
template rendering. The same applies to ``render()``. Without a return value the controller's template is rendered as
before. A ``Response`` returned by a component action is ignored.

|example|

.. code:: php

    use OxidEsales\Eshop\Application\Controller\FrontendController;
    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\Response;

    class MyController extends FrontendController
    {
        public function export(): Response
        {
            return new JsonResponse(['items' => []]);
        }
    }

File downloads are built with ``OxidEsales\EshopCommunity\Internal\Framework\FileSystem\FileResponseFactoryInterface``.

``ViewControllerInterface`` declares ``setResponse()``, ``hasResponse()`` and ``getResponse()``. A response stored with
``setResponse()`` is sent like a returned one. Controllers extending ``BaseController`` inherit these methods and the
protected ``?Response $response`` property; a class implementing the interface directly has to provide the methods.

Redirects
---------

``\OxidEsales\Eshop\Core\Registry::getUtils()->redirect()`` no longer sends headers. It throws
``OxidEsales\EshopCommunity\Internal\Framework\Http\Exception\RedirectException``, which the kernel turns into the
redirect response. The status codes 301, 302, 303, 307 and 308 are kept, anything else becomes 302.

.. important::

    The exception extends ``\Error`` so that ``catch (\Exception)`` blocks let it pass. Do not catch ``\Throwable``
    around a redirect, or rethrow it.

Routed controllers
------------------

Any public service registered under its class name may declare routes with Symfony's ``#[Route]`` attribute.
The storefront :file:`index.php`, also behind SEO URLs, matches these routes before the legacy ``cl`` resolution, so a
module, component or project can serve its own URLs. :file:`widget.php` and the admin answer ``404`` for them, and the
deprecated :file:`api.php` serves only them. Route parameters are passed to the action.

|example|

.. code:: php

    namespace MyModule\Controller;

    use Symfony\Component\HttpFoundation\JsonResponse;
    use Symfony\Component\HttpFoundation\Response;
    use Symfony\Component\Routing\Attribute\Route;
    use Symfony\Component\Routing\Requirement\Requirement;

    readonly class ProductApiController
    {
        #[Route('/api/products/{id}/', requirements: ['id' => Requirement::DIGITS], methods: ['GET'], format: 'json')]
        public function show(int $id): Response
        {
            return new JsonResponse(['id' => $id]);
        }
    }

.. code:: yaml

    services:
        MyModule\Controller\ProductApiController:
            public: true

Routes are compiled into the container, so rebuild the cache with ``oe:cache:clear`` after changing them.

Symfony's ``#[Cache]`` attribute (``Symfony\Component\HttpKernel\Attribute\Cache``) sets the cache headers of a
routed action.

Paths under ``/api/`` are JSON by default: an unknown path answers ``404`` and a wrong method ``405`` as JSON, and the
default :doc:`rate limiting <rate_limiting>` rule applies to them.

Errors
------

Exceptions that escape a controller are handled by Symfony's ``ErrorListener``. An ``HttpException`` (for example
``NotFoundHttpException`` or ``AccessDeniedHttpException``) keeps its status code and headers, any other exception
answers ``500``. ``RoutingException`` answers ``404``, ``AccessDeniedException`` ``403`` and
``FileTypeNotAllowedException`` ``400``; ``ShopOfflineException`` shows the offline page. Without debug mode, widgets
handle most of their exceptions themselves, see
:ref:`development/tell_me_about/request_handling:Admin AJAX and widgets`.

The response body depends on the request:

- ``/api/`` requests, JSON routes and clients sending ``Accept: application/json`` get an
  `RFC 7807 <https://www.rfc-editor.org/rfc/rfc7807>`_ problem:

  .. code:: json

      {"type": "https://tools.ietf.org/html/rfc2616#section-10", "title": "An error occurred", "status": 404, "detail": "Not Found"}

- HTML clients get the theme's ``message/err_404`` page for ``404``, :file:`source/offline.html` for server errors and
  Symfony's generic error page for other client errors. In the admin every error shows Symfony's generic error page.

With ``OXID_DEBUG_MODE`` enabled every error shows Symfony's exception page, and the JSON problem carries the message,
the exception class and the trace.

Errors are logged at ``critical`` for server errors and ``error`` for client errors; ``RoutingException``,
``NotFoundHttpException``, ``TooManyRequestsHttpException``, ``ShopOfflineException`` and ``AccessDeniedException`` are
logged at ``info``, ``FileTypeNotAllowedException`` at ``warning``. The ``oxid_esales.http.exceptions`` parameter maps
exception classes to a status code and a log level, see
:doc:`container parameters </development/modules_components_themes/project/configuration/container_parameters>`.

Headers and cookies
-------------------

Set headers and cookies on the ``Response``, or subscribe to ``kernel.response``
(see :doc:`event/ShopGeneralEvents/KernelEvents`). ``UtilsServer::setOxCookie()`` queues the cookie on the outgoing
response. The ``oxid_esales.http.security_headers``, ``oxid_esales.http.default_cache_control`` and
``oxid_esales.http.charset`` parameters define the defaults applied to every response. ``public`` and ``s-maxage``
cache policies become ``private`` when the response sets cookies or a session is active.

Admin AJAX and widgets
----------------------

:file:`admin/oxajax.php` runs the AJAX component through the kernel as well; ``ListComponentAjax::processRequest()``
returns the ``Response``. Widgets requested through :file:`widget.php` are built by ``WidgetControl::buildResponse()``,
which ``ShopControl::handleRequest()`` calls. Widgets included in a template are built by
``WidgetControl::buildIncludedWidgetResponse()``.

Without debug mode an exception in a widget, other than an error in its template, is logged at ``error`` and the widget
answers an empty response. Exceptions implementing ``RequestTerminationInterface`` (``RedirectException``,
``AccessDeniedException`` and ``ShopOfflineException``) still end the request. On :file:`widget.php` a
``RoutingException`` answers ``404``.
