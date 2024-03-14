
This project demonstrates how to setup and use RabbitMQ dead letter queuing for use with a fanout exchange.


# Overview

The diagram below shows the process of the processing and consuming messages through a fanout exchange in RabbitMQ.

<img src="https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/assets/103519731/90f33f52-1e90-4e9a-8a1f-3ba78e8798e0" width="50%"> 

1. The producer publish a message to the fanout exchange, this message is then sent to queue 1 and queue 2.  

2. A consumer picks up the message from queue 1 and processes it, if it fails, then the message is put on Dead Letter Queue 1.  

3. Another consumer picks up the message from queue 2 and processes it, if it fails, then the message is put on Dead Letter Queue 2.

# RabbitMQ Setup

### Docker

RabbitMq is run locally using a Docker image.

The command to run RabbitMQ in Docker is:

`docker run -d --hostname rabbitmqhost --name rabbitmq -p 15672:15672 -p 5672:5672 rabbitmq:3-management`

### RabbitMQ

RabbitMQ is setup as in the diagram below.

<img src="https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/assets/103519731/2c6fefef-cf44-4037-8d34-d803afe044a8" width="50%"> 

The **demo-dead-letter-exchange** binds to **demo-queue-1** and **demo-queue-2** queues.

Both the queues then link to the dead letter exchanges (**demo-dead-letter-exchange-1**, **demo-dead-letter-exchange-2**) via the x-dead-letter-exchange argument in the queues (**demo-queue-1** and **demo-queue-2**).

The two dead letter exchanges (**demo-dead-letter-exchange-1**, **demo-dead-letter-exchange-2**), then bind to the dead letter queues (**demo-dead-letter-queue-1** and **demo-dead-letter-queue-2**).
 
# Exchanges

Three exchanges are setup, one is to receive the published messages, and the other two are to push the failed message through to 
put in the dead letter queues.

<img src="https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/assets/103519731/6dab4846-af5a-40be-bdf8-1641d8aec7e7" width="50%"> 
 
### <u>demo-dead-letter-exchange</u>

The **demo-dead-letter-exchange** is a fanout durable exchange that binds to the **demo-queue-1** and **demo-queue-2** via the **demo-queue** routing key.

<img src="https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/assets/103519731/9bf2210a-a03c-4cb0-a1f0-d7739d543b84" width="40%"> 

### <u>demo-dead-letter-exchange-1</u>

The **demo-dead-letter-exchange-1** is a fanout durable, internal exchange that binds to the **demo-dead-letter-queue-1**.

<img src="https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/assets/103519731/40c3a3f8-9e48-4fd6-9ca1-d880cb89f151" width="40%"> 

### <u>demo-dead-letter-exchange-2</u>

The **demo-dead-letter-exchange-2** is a fanout durable, internal exchange that binds to the **demo-dead-letter-queue-2**.

<img src="https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/assets/103519731/e808bf54-bdd3-43b8-88c7-9f168937c780" width="40%"> 
 
# Queues

Four queues are setup, two are to receive the published messages, and the other two the dead letter queues.

<img src="https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/assets/103519731/10ac7f9d-e677-42ac-888a-b7830f2e8ffa" width="50%"> 

## Main Queues

### <u>demo-queue-1</u>

The **demo-queue-1** queue is a durable queue, that binds to the **demo-dead-letter-exchange**.

The queue takes the arguments:
 
* x-dead-letter-exchange: demo-dead-letter-exchange-1 
* x-queue-mode: lazy 

<img src="https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/assets/103519731/6cbb6a1f-d437-487a-9d06-a8701619bb85" width="50%"> 

### <u>demo-queue-2</u>

The **demo-queue-2** queue is a durable queue, that binds to the **demo-dead-letter-exchange**.

The queue takes the arguments:
 
* x-dead-letter-exchange: demo-dead-letter-exchange-2
* x-queue-mode: lazy 

<img src="https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/assets/103519731/8e745f0f-4663-49bc-8182-c307fb326e18" width="50%"> 
 
## Dead Letter Queues

### <u>demo-dead-letter-queue-1</u>

The **demo-dead-letter-queue-1** queue is a durable queue, that binds to the **demo-dead-letter-exchange-1**.

The queue takes the arguments:
  
* x-queue-mode:lazy 
 
<img src="https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/assets/103519731/085e8265-e8b8-4981-9e90-56c03eab6f59" width="50%"> 

### <u>demo-dead-letter-queue-2</u>

The **demo-dead-letter-queue-2** queue is a durable queue, that binds to the **demo-dead-letter-exchange-2**.

The queue takes the arguments:
  
* x-queue-mode:lazy 

<img src="https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/assets/103519731/acc85d50-b395-4b7b-86f2-72194a50bd53" width="50%"> 

# Project 

The project to demonstrate using RabbitMQ for dead letter queueing is a C# console project.

The project structure is:

<img src="https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/assets/103519731/c8285d31-0e7a-4533-9c09-1e1a9ed7925a)" width="30%"> 

### Producer

The producer class provides functionality to publish a message to the RabbitMq **demo-dead-letter-exchange exchange**, sending with it
the route key **demo-queue**, which will be used to direct the message to the queues **demo-queue-1** and **demo-queue-2**.
 
The code for **Producer.cs** can be found at [code](https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/blob/main/RabbitMqDeadLetterQueue/RabbitMqDeadLetterQueue/Producer.cs)

### Consumer 1

The consumer 1 class consumes messages from the **demo-queue-1** queue.  If the message is processed successfully then message is accepted 
as been successfully consumed, if the message isn't processed successfully then it is rejected and pushed to the **demo-dead-letter-exchange-1** where
is is directed to **demo-dead-letter-queue-1** queue.

The code for **Consumer1.cs** can be found at [code](https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/blob/main/RabbitMqDeadLetterQueue/RabbitMqDeadLetterQueue/Consumer1.cs)

### Consumer 1

The consumer 2 class consumes messages from the **demo-queue-2** queue.  If the message is processed successfully then message is accepted 
as been successfully consumed, if the message isn't processed successfully then it is rejected and pushed to the **demo-dead-letter-exchange-2** where
is is directed to **demo-dead-letter-queue-2** queue.

The code for **Consumer2.cs** can be found at [code](https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/blob/main/RabbitMqDeadLetterQueue/RabbitMqDeadLetterQueue/Consumer2.cs)

### RabbitMQConnection.cs

The RabbitMQConnection class provides the connection to RabbitMQ.

The code for **RabbitMQConnection.cs** can be found at [code](https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/blob/main/RabbitMqDeadLetterQueue/RabbitMqDeadLetterQueue/RabbitMQConnection.cs)

### Program.cs

The Program file is the file that is run on starting the project.  The code in the file creates the connection to RabbitMq, sets up the 
consumers and publishes a message via the Producer, for the consumers to consume.

The code for **Program.cs** can be found at [code](https://github.com/HammerheadShark666/rabbitmq-dead-letter-queue/blob/main/RabbitMqDeadLetterQueue/RabbitMqDeadLetterQueue/Program.cs)

