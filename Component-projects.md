This is the list of actively maintained Asphalt component projects.

The values on the "supported async back-ends" column have the following meanings:

* agnostic: no async code, works on any back-end
* asyncio: asyncio only
* asyncio + trio: works on asyncio and trio both

|Name|Description|Upstream libraries|Supported async back-ends|Notes|
|---|---|---|---|---|
|[asphalt-exceptions](https://github.com/asphalt-framework/asphalt-exceptions)|Support for reporting exceptions to 3rd party services|[sentry-sdk](https://pypi.org/project/sentry-sdk/), [raygun](https://pypi.org/project/raygun4py/)|agnostic||
|[asphalt-kafka](https://github.com/asphalt-framework/asphalt-kafka)|Kafka integration|[aiokafka](https://pypi.org/project/aiokafka/)|asyncio||
|[asphalt-mailer](https://github.com/asphalt-framework/asphalt-mailer)|Email sending support|[smtpproto](https://pypi.org/project/smtpproto/)|asyncio + trio||
|[asphalt-mongodb](https://github.com/asphalt-framework/asphalt-mongodb)|MongoDB client|[motor](https://pypi.org/project/motor/)|asyncio||
|[asphalt-redis](https://github.com/asphalt-framework/asphalt-redis)|Redis client|[redis](https://pypi.org/project/redis/)|asyncio||
|[asphalt-py4j](https://github.com/asphalt-framework/asphalt-py4j)|Run Java code from Python|[py4j](https://pypi.org/project/py4j/)|agnostic||
|[asphalt-serialization](https://github.com/asphalt-framework/asphalt-serialization)|Serialization support (pickle, JSON, etc.)|[cbor2](https://pypi.org/project/cbor2/), [msgpack](https://pypi.org/project/msgpack/), [ruamel.yaml](https://pypi.org/project/ruamel.yaml/)|agnostic||
|[asphalt-sqlalchemy](https://github.com/asphalt-framework/asphalt-sqlalchemy)|SQLAlchemy client for relational databases|[SQLAlchemy](https://pypi.org/project/SQLAlchemy/)|asyncio|Synchronous drivers work on Trio|
|[asphalt-templating](https://github.com/asphalt-framework/asphalt-templating)|Template rendering support|[mako](https://pypi.org/project/Mako/), [jinja2](https://pypi.org/project/Jinja2/), [tornado](https://pypi.org/project/tornado/), [Django](https://pypi.org/project/Django/)|agnostic||
|[asphalt-web](https://github.com/asphalt-framework/asphalt-web)|Web application support|[asgiref](https://pypi.org/project/asgiref/), [aiohttp](https://pypi.org/project/aiohttp/), [starlette](https://pypi.org/project/starlette/), [fastapi](https://pypi.org/project/fastapi/), [litestar](https://pypi.org/project/litestar/), [Django](https://pypi.org/project/Django/), [Hypercorn](https://pypi.org/project/Hypercorn/)|asyncio + trio|aiohttp and Django only work with asyncio|
