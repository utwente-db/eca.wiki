----
usage: neca.py [-h] [-t] [-l LEVEL] [-s] [-p PORT] [-i IP] [file]

The Neca HTTP server.

positional arguments:
  file                  The rules file to load (defaults to simple.py).

optional arguments:
  -h, --help            show this help message and exit
  -t, --trace           Trace the execution of rules.
  -l LEVEL, --log LEVEL
                        The log level to use. One of 'debug', 'info',
                        'warning', 'error', 'critical' (defaults to 'warning')
  -s, --server          Start HTTP server instead of directly executing the
                        module.
  -p PORT, --port PORT  The port to bind the HTTP server to (default to
                        '8080')
  -i IP, --ip IP        The IP to bind the HTTP server to (defaults to
                        'localhost'
----