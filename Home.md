## Dependencies
* [**RabbitMQ**](http://www.rabbitmq.com/download.html) as message broker middleware. Please check the RabbitMQ installation guide (note that Erlang is needed first).
* **[pika](http://pika.readthedocs.io/en/0.10.0/)** library. Can be installed with _pip_: `pip install pika`
* [**Pyro4**](https://pythonhosted.org/Pyro4/) library. Can be installed with _pip_: `pip install Pyro4`

## Setup
After installing dependencies and making sure that RabbitMQ service has been started, you are ready to go. Server and client can be run independently of each other. In order to play a game, at least one server needs to be started. Clients get information about available servers automatically and can join them once available.

To start a service, run following _python_ scripts:
* `server_launcher.py` - to start a new server
* `ui.py` - to start a new client

## Gameplay