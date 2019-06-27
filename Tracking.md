Rez can emit messages to an AMQP-compatible listener such as RabbitMQ whenever a context is resolved.

**Table of contents**

1. [Start RabbitMQ](#start-rabbitmq)
2. [Configure Rez](#configure-rez)
3. [Profit](#profit)

<br>

### Start RabbitMQ

Spin up a RabbitMQ instance using Docker for instant satisfaction.

```bash
$ docker run -ti --rm --name rabbit -p 5672:5672 -p 15672:15672 --hostname rabbit rabbitmq:3.7-management
```

Now go to http://localhost:5672 and proceed to the next step.

<br>

### Configure Rez

Rez doesn't emit any message until you tell about where to find your RabbitMQ instance.

**rezconfig**

```python
context_tracking_host = 'localhost:5672'
context_tracking_amqp = {
    "userid": "guest",
    "password": "guest",
}
```

<br>

### Profit

Now when you resolve an environment, a message is emitted to RabbitMQ.

```bash
$ rez env python
> $
```

![image](https://user-images.githubusercontent.com/2152766/60297239-aa32c280-991f-11e9-97ee-f8b8cd152286.png)
