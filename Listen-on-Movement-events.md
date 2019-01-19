Whenever a `TransportUnit` is moved, a movement event is published to subscribers. On
the consuming side a subscriber can register to this kind of events by binding an
AMQP queue to the `common.tu` exchange with a specific routing key. To retrieve all
movement events the routing key ends with a asterisk wildcard for the Location, like
`tu.event.moved.*`. In this case all movement events are passed down to the binded
listener method:

```
    @RabbitListener(queues = "common.events")
    void handle(TransportUnitMO evt) {
```

To get informed about one specific Location the routing key would look like `tu.event.moved.LOCATION_A`.

But how does it work to use multiple routing keys on an AQMP `TopicExchange` to get notified
about movements on several Locations? This is not foreseen with the routing key naming pattern
and wildcards. To do so, we've to implement multiple queue bindings programatically instead of
defining bindings in a declarative way:

The routing key could be configured like (notice we use colon as separator):
```yaml
owms:
  events:
    common:
      tu:
        routing-key: tu.event.moved.LOCATION_A:tu.event.moved.LOCATION_B:tu.event.moved.LOCATION_C
        exchange-name: common.tu

```
In a Configuration class we could then create multiple bindings using an implementation of
the `AmqpAdmin` interface:

```java
    @PostConstruct
    void bindDynamic() {
        RabbitAdmin ra = new RabbitAdmin(rabbitTemplate);
        Arrays.stream(routingKey.split(":"))
                .forEach( key -> ra.declareBinding(
                        BindingBuilder
                            .bind(movementsQueue())
                            .to(movementsExchange(exchangeName))
                            .with(key))
                );
    }
```