This is the list of actively maintained Asphalt component projects.

The values on the "supported async back-ends" column have the following meanings:

* agnostic: no async code, works on any back-end
* asyncio: asyncio only
* asyncio + trio: works on asyncio and trio both

|Name|Description|Supported async back-ends|Notes|
|---|---|---|---|
|[asphalt-exceptions](https://github.com/asphalt-framework/asphalt-exceptions)|Support for reporting exceptions to 3rd party services|agnostic||
|[asphalt-kafka](https://github.com/asphalt-framework/asphalt-kafka)|Kafka integration|asyncio||
|[asphalt-mailer](https://github.com/asphalt-framework/asphalt-mailer)|Email sending support|asyncio + trio||
|[asphalt-mongodb](https://github.com/asphalt-framework/asphalt-mongodb)|MongoDB client (via motor)|asyncio||
|[asphalt-redis](https://github.com/asphalt-framework/asphalt-redis)|Redis client|asyncio||
|[asphalt-py4j](https://github.com/asphalt-framework/asphalt-py4j)|Run Java code from Python|agnostic||
|[asphalt-serialization](https://github.com/asphalt-framework/asphalt-serialization)|Serialization support (pickle, JSON, etc.)|agnostic||
|[asphalt-sqlalchemy](https://github.com/asphalt-framework/asphalt-sqlalchemy)|SQLAlchemy client for relational databases|asyncio|Synchronous drivers work on Trio|
|[asphalt-templating](https://github.com/asphalt-framework/asphalt-templating)|Template rendering (Jinja2, Mako, etc.) support|agnostic||
|[asphalt-web](https://github.com/asphalt-framework/asphalt-web)|Web application support|asyncio + trio|aiohttp and Django only work with asyncio|
