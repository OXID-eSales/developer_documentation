Implement a custom PSR-3 logger
===============================

OXID eShop takes its logger from the DI container as the service ``Psr\Log\LoggerInterface``. To change the
implementation, register your own service under that id in :file:`var/configuration/services.yaml` of your project
(a module can do the same in its :file:`services.yaml`; see :doc:`../dic/project_configuration` for the configuration
folders and their loading order) and rebuild the container cache:

.. code:: bash

    ./vendor/bin/oe-console oe:cache:clear

The service must be an instance of a PSR-3 compatible logging implementation.
Of course you can write your own implementation.
But you can also use `Monolog <https://github.com/Seldaek/monolog>`__ as a base. It offers plenty of possibilities
with lots of existing Handlers, Formatters or Processors.


Code example
------------

The following example builds the logger in a factory and registers it as the shop logger. It uses
`Monolog <https://github.com/Seldaek/monolog>`__ and the ``ENVIRONMENT`` variable from :file:`.env`.
It is just a quick sketch to give you an idea of what is possible.

.. code:: yaml

    services:
        MyProject\Logging\LoggerFactory: ~

        Psr\Log\LoggerInterface:
            factory: ['@MyProject\Logging\LoggerFactory', 'create']
            public: true

.. code:: php

    namespace MyProject\Logging;

    use Monolog\Formatter\LineFormatter;
    use Monolog\Handler\BrowserConsoleHandler;
    use Monolog\Handler\PushoverHandler;
    use Monolog\Handler\StreamHandler;
    use Monolog\Logger;
    use Psr\Log\LoggerInterface;
    use Psr\Log\LogLevel;
    use Psr\Log\NullLogger;

    class LoggerFactory
    {
        public function create(): LoggerInterface
        {
            $exceptionFormatter = new LineFormatter();
            $exceptionFormatter->includeStacktraces(true);

            /**
             * In development environments everything is logged to the browser console
             */
            if ('DEV' === getenv('ENVIRONMENT')) {
                // See custom formatter example below
                // $exceptionFormatter = new \MyNamespace\ExceptionFormatter();
                // $exceptionFormatter->includeStacktraces(true);

                $debugHandler = new BrowserConsoleHandler(LogLevel::DEBUG);
                $debugHandler->setFormatter($exceptionFormatter);

                $logger = new Logger('MyShop logger');
                $logger->pushHandler($debugHandler);

                return $logger;
            }

            /**
             * In testing environments nothing is logged.
             * This may not make a lot of sense, depending on the use case.
             */
            if ('TEST' === getenv('ENVIRONMENT')) {
                return new NullLogger();
            }

            /**
             * In staging and production errors go to a file, and really critical stuff is sent to an
             * instant messaging channel like Pushover or Slack as well.
             */
            $errorHandler = new StreamHandler(getenv('LOG_FILE'), LogLevel::ERROR);
            $errorHandler->setFormatter($exceptionFormatter);

            $logger = new Logger('MyShop logger');
            $logger->pushHandler($errorHandler);

            if ('PROD' === getenv('ENVIRONMENT')) {
                $logger->pushHandler(
                    new PushoverHandler(
                        getenv('PUSHOVER_TOKEN'),
                        [getenv('PUSHOVER_PRIMARY_SUPPORT_LEVEL_USER'), getenv('PUSHOVER_CTO_USER')],
                        'Critical error on shop XY. Your immediate action required.',
                        LogLevel::CRITICAL
                    )
                );
            }

            /**
             * You may use a processor, which enriches the log record with contextual information,
             * like the Session ID, shop ID or the current memory usage.
             */
            // $logger->pushProcessor(new \MyNamespace\Processor());

            return $logger;
        }
    }


Changing the default log Monolog message structure
--------------------------------------------------

The `message structure <https://github.com/Seldaek/monolog/blob/master/doc/message-structure.md>`__ used by Monolog can easily be
`customized by configuration <https://github.com/Seldaek/monolog/blob/master/doc/01-usage.md#customizing-the-log-format>`__.

If the configuration options are not sufficient for you needs, you can also implement a custom LineFormatter like this:

.. code:: php

    /**
     * This code is for PHP versions 7.x ONLY
     */
    class ExceptionFormatter extends LineFormatter
    {

        /**
         * {@inheritdoc}
         */
        public function format(array $record)
        {
           if ($record['context'][0] instanceof \Throwable) {
                /** @var \Exception $exception */
                $exception = $record['context'][0];

                /** @var DateTime $dateTime */
                $dateTime = $record['datetime'];
                $timestamp = $dateTime->format("Y-m-d\TH:i:s.uO");
                $exceptionClass = get_class($exception);
                $file = $exception->getFile();
                $line = $exception->getLine();
                $code = $exception->getCode();
                $message = $exception->getMessage();

                $output = "[$timestamp] [{$record['level_name']}] [type $exceptionClass] [file {$file}] [line {$line}] [code {$code}] [message {$message}]" . PHP_EOL;

                $trace = $exception->getTraceAsString();
                $lines = explode(PHP_EOL, $trace);
                foreach ($lines as $line) {
                    $output .= "[$timestamp] [{$record['level_name']}] [stacktrace] " . $line . PHP_EOL;
                }
            }

            return $output;
        }
    }

    // You would use it instead of the default formatter in the example above
    $exceptionFormatter = new \MyNamespace\ExceptionFormatter();
    $exceptionFormatter->includeStacktraces(true);


Creating a custom logger for a module
-------------------------------------

Sometimes you need a custom logger inside a module. You can create a Logger inside the module easily like this:

.. code:: php

    namespace VendorName\ModuleName\Core;

    use Monolog\Handler\StreamHandler;
    use Monolog\Logger;
    use OxidEsales\Eshop\Core\Registry;
    use Psr\Log\LogLevel;

    class MyCustomLogger
    {
        public function getLogger(): Logger
        {
            $logger = new Logger('mycustomlogger');
            $logger->pushHandler(
                new StreamHandler(Registry::getConfig()->getLogsDir() . 'mycustomlogger.log', LogLevel::INFO)
            );

            return $logger;
        }
    }


You can use the logger like this:

.. code:: php

    $logger = (new VendorName\ModuleName\Core\MyCustomLogger())->getLogger();
    $logger->error('This is an error!');
