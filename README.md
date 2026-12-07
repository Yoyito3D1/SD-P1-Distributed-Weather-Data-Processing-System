# Distributed weather data processing: gRPC vs RabbitMQ

Simulated air-quality sensors stream readings to a pool of processing servers, which score them and
store the results in Redis; a proxy aggregates each 10-second window and pushes the averages to
terminals. The same pipeline is built twice, with **direct communication (gRPC) and indirect
communication (RabbitMQ)**, to compare the two styles.

University project for Distributed Systems (Sistemes Distribuïts), Universitat Rovira i Virgili.

## Features

- Two independent implementations of one pipeline: `grpcPythonProject-main/` and `rabbitMqProject-main/`.
- Sensors that send a temperature/humidity reading and a CO2 reading every 2 seconds.
- Processing servers (three in the gRPC version) that turn raw readings into an air "wellness" score and a pollution score.
- A load balancer (gRPC version) that spreads requests over the three servers.
- A competing-consumers queue (RabbitMQ version): start as many processors as you like and RabbitMQ
  shares the messages between them.
- A proxy that computes the mean and standard deviation of each score over a 10-second tumbling
  window and sends the result to two terminals.

## How it works

```
                gRPC version                                   RabbitMQ version

 sensor.py (2 air + 2 CO2 processes)               sensor.py (one process per sensor)
     │ SendMeteoData / SendPollutionData               │ publish JSON to "data_queue"
     ▼                                                 ▼
 servidor_load_balancer.py :50051                  RabbitMQ  data_queue
     │ round robin, 5 requests per server              │ each message goes to one consumer
     ▼                                                 ▼
 servidor_processor.py :50052-50054                processor.py (x N)
     │ score, then SET m<ts> / p<ts>                   │ score, then SET m<ts> / p<ts>
     ▼                                                 ▼
 Redis  ◀──── every 10 s: servidor_proxy.py        Redis  ◀──── every 10 s: proxy.py
                   │ SendResults                                     │ publish text
                   ▼                                                 ▼
 servidor_terminales.py :50057, :50058             terminal.py terminal1_queue / terminal2_queue
```

1. Each sensor uses `MeteoDataDetector` (in `meteo_utils.py`) to generate a reading and stamps it with the
   current Unix time.
2. **gRPC:** the sensor calls `LoadBalancerService` (defined in `meteoServer.proto`). The load balancer
   forwards each call to one of three `ProcessService` servers, moving to the next server every 5 requests.
   **RabbitMQ:** the sensor publishes the reading as JSON to `data_queue`, and every running
   `processor.py` takes messages from it.
3. The processor scores the reading with `MeteoDataProcessor` and stores it in Redis under
   `m<timestamp>` (wellness) or `p<timestamp>` (pollution).
4. Every 10 seconds the proxy reads all keys, computes mean and standard deviation per type, sends
   them to both terminals (`TerminalService.SendResults` in gRPC, one queue per terminal in RabbitMQ)
   and flushes Redis for the next window.

`meteo_utils.py`, the sensor simulator and the scoring functions, came with the assignment.

## Design decisions and what I learned

- **Who knows whom.** In the gRPC version every hop is a hard-coded address: the sensors know the
  load balancer, the load balancer knows the three server ports, the proxy knows both terminals.
  Adding a processor means editing code. In the RabbitMQ version the sensors and processors only know
  the queue name, so processors can be added or removed while it runs. That difference is the point of
  the assignment.
- **Synchronous calls vs a buffer.** A gRPC sensor waits until the load balancer and the processor have
  both answered. With RabbitMQ the sensor returns as soon as the broker has the message, and slow
  processors only make the queue longer.
- **Redis as the meeting point.** Processors never talk to the proxy. They write to Redis, and the
  proxy reads a whole window at once, which keeps the processors stateless.
- **A lock around the round robin.** The gRPC server handles calls on a thread pool, so
  `select_next_server` updates its counter and index inside a lock.
- **What I'd change now.** Keys are stamped to the second, so two readings of the same type in the same
  second overwrite each other. The proxy reads the keys and then flushes the whole database, so a
  reading that lands in between is lost. The broker, Redis and the proxy are each a single point of
  failure in both versions, and the RabbitMQ queues are not declared durable.

## Run it locally

You need Linux (the start scripts open `gnome-terminal` windows), Python 3, and Redis on
`localhost:6379`. The RabbitMQ version also needs a RabbitMQ broker on `localhost`.

Python packages used by the code: `grpcio`, `grpcio-tools`, `redis`, `numpy`, `scipy` and, for the
RabbitMQ version, `pika`. (`requirements.txt` lists only the first two.)

```bash
# gRPC version
cd grpcPythonProject-main
./script.sh        # load balancer, processors, sensors, terminals, proxy

# RabbitMQ version
cd rabbitMqProject-main
./script.sh        # 4 sensors, 2 processors, proxy, 2 terminals
```

To regenerate the gRPC stubs after editing the `.proto` file:

```bash
python3 -m grpc_tools.protoc -I./ --python_out=. --grpc_python_out=. --pyi_out=. ./meteoServer.proto
```

`tools/` holds small helpers to inspect Redis (`prueba.py`), inspect a queue (`cola.py`) and empty
Redis (`redisflush.py`).

## Project structure

```
grpcPythonProject-main/
  meteoServer.proto          Messages and the three services: LoadBalancer, Process, Terminal
  sensor.py                  Starts 2 air and 2 pollution sensor processes
  servidor_load_balancer.py  gRPC server on :50051; logic in load_balancer_service.py
  servidor_processor.py      Three processor servers on :50052-50054; logic in processor_service.py
  servidor_proxy.py          10-second tumbling window over Redis
  servidor_terminales.py     Two terminal servers on :50057-50058; logic in terminal_service.py
  meteo_utils.py             Sensor simulator and scoring (provided)
  script.sh                  Starts everything
rabbitMqProject-main/
  sensor.py, processor.py, proxy.py, terminal.py, script.sh
  tools/                     Redis and queue inspection helpers
```
