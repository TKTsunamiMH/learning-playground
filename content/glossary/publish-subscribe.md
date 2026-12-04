---
term: Publish/Subscribe
fullName: A distributed messaging pattern where publishers and subscribers are decoupled via a message broker
category: Architecture & Patterns
tags: [architecture, pub-sub, pattern, messaging, event-driven, broker]
date: 2026-12-04
---

## In short
Publish/Subscribe (Pub/Sub) is a messaging pattern where **publishers** send messages without knowing who will receive them, and **subscribers** express interest in messages without knowing who publishes them. A **message broker** in the middle decouples all parties completely. It's the distributed version of the Observer pattern.

## What it means for a C# developer
Instead of direct calls or in-process events, use Pub/Sub when you need loose coupling across services, microservices, or processes:

```csharp
// Without Pub/Sub: OrderService calls EmailService directly (tight coupling)
public class OrderService
{
    private readonly EmailService _emailService;

    public void CreateOrder(Order order)
    {
        // ... create order ...
        _emailService.SendConfirmation(order.Id);  // Direct call
    }
}

// With Pub/Sub: OrderService publishes; EmailService subscribes via broker
public class OrderService
{
    private readonly IMessageBroker _broker;

    public void CreateOrder(Order order)
    {
        // ... create order ...
        _broker.Publish(new OrderCreatedEvent { OrderId = order.Id });  // Async, decoupled
    }
}

public class EmailService
{
    public EmailService(IMessageBroker broker)
    {
        broker.Subscribe<OrderCreatedEvent>(OnOrderCreated);  // Subscribes
    }

    private void OnOrderCreated(OrderCreatedEvent @event)
    {
        // ... send confirmation email ...
    }
}
```

## Pub/Sub vs Observer (in-process)

| Aspect | Observer (in-process) | Pub/Sub (distributed) |
|--------|---|---|
| **Parties** | Publisher directly knows invocation list of observers | Publisher and subscribers unknown to each other |
| **Intermediary** | No (direct call via event) | Yes (message broker) |
| **Scope** | Within one process | Across networks and services |
| **Synchronization** | Synchronous (blocking call) | Asynchronous (message in queue) |
| **Failure** | If subscriber crashes, event propagation fails | Broker stores message; subscriber can retry |
| **Tools** | C# events, delegates | RabbitMQ, Azure Service Bus, Kafka, AWS SNS/SQS |
| **Complexity** | Simple | More infrastructure |

## Example: Pub/Sub with a message broker

```csharp
// (Pseudocode example; not guaranteed to match exact current API)

// Message broker (e.g., RabbitMQ)
public interface IMessageBroker
{
    void Publish<T>(T message) where T : class;
    void Subscribe<T>(Action<T> handler) where T : class;
}

// Publisher
public class OrderService
{
    private readonly IMessageBroker _broker;

    public OrderService(IMessageBroker broker) => _broker = broker;

    public void CreateOrder(Order order)
    {
        // ... validation, persistence ...
        _broker.Publish(new OrderCreatedEvent
        {
            OrderId = order.Id,
            CustomerEmail = order.CustomerEmail
        });
        // Order is created; event is queued for subscribers
    }
}

// Event (message)
public class OrderCreatedEvent
{
    public int OrderId { get; set; }
    public string CustomerEmail { get; set; }
}

// Subscriber 1: Sends email
public class EmailNotificationService
{
    public EmailNotificationService(IMessageBroker broker)
    {
        broker.Subscribe<OrderCreatedEvent>(async @event =>
        {
            await SendEmailAsync(@event.CustomerEmail, $"Order {(@event.OrderId} confirmed");
        });
    }

    private async Task SendEmailAsync(string email, string message)
    {
        // ... send via SMTP ...
    }
}

// Subscriber 2: Updates inventory
public class InventoryService
{
    public InventoryService(IMessageBroker broker)
    {
        broker.Subscribe<OrderCreatedEvent>(@event =>
        {
            DecreaseStock(@event.OrderId);
        });
    }

    private void DecreaseStock(int orderId)
    {
        // ... update database ...
    }
}

// Subscriber 3: Logs analytics
public class AnalyticsService
{
    public AnalyticsService(IMessageBroker broker)
    {
        broker.Subscribe<OrderCreatedEvent>(@event =>
        {
            LogEvent($"Order created: {(@event.OrderId}");
        });
    }

    private void LogEvent(string message) => Console.WriteLine(message);
}

// Usage:
var broker = new RabbitMQBroker();  // or any broker
var orderService = new OrderService(broker);
new EmailNotificationService(broker);
new InventoryService(broker);
new AnalyticsService(broker);

orderService.CreateOrder(new Order { Id = 123, CustomerEmail = "alice@example.com" });
// All subscribers are notified asynchronously
```

## Common Pub/Sub brokers

- **RabbitMQ**: Popular, reliable, durable message queue.
- **Azure Service Bus**: Microsoft cloud; works well with .NET.
- **Kafka**: High-throughput, event streaming.
- **AWS SNS/SQS**: Amazon cloud services.
- **Redis Pub/Sub**: Fast, in-memory (not durable).

## Real-time Pub/Sub: SignalR

For real-time, bidirectional communication:

```csharp
// Server broadcasts to all connected clients
public class ChatHub : Hub
{
    public async Task SendMessage(string user, string message)
    {
        await Clients.All.SendAsync("ReceiveMessage", user, message);
    }
}

// Client subscribes to messages
connection.On("ReceiveMessage", (user, message) =>
{
    Console.WriteLine($"{user}: {message}");
});
```

## When to use Pub/Sub

- **Microservices**: Services don't call each other directly; communicate via broker.
- **Asynchronous workflows**: Task finishes in one service; notify others without blocking.
- **Loose coupling**: Publishers and subscribers evolve independently.
- **Scalability**: Brokers can be distributed and replicated.
- **Event sourcing**: Store all events in a log; replay for rebuilding state.

## When NOT to use Pub/Sub

- **Simple in-process notifications**: Use Observer (C# events) instead; faster, simpler.
- **Request/response**: Pub/Sub is one-way; use a service call or HTTP if you need a response.
- **Ordering guarantees**: Message brokers usually don't guarantee order across subscribers.

## Common mistakes

- **Assuming subscribers are notified immediately**: Pub/Sub is async; messages queue and process later.
- **Not handling failures**: Subscriber crashes, broker restarts, or networks fail; design for resilience.
- **Infinite loops**: Publisher publishes event; subscriber publishes another; publisher publishes again. Add guards.

## Related terms
- [Observer pattern](/glossary/observer-pattern) (in-process version)
- [Event](/glossary/event) (C# in-process implementation)
- [Design pattern](/glossary/design-pattern) (general concept)

## Learn more
- [Observer in .NET Applications](/content/notes/csharp-observer-in-dotnet-applications.md)
- [Observer Pattern Basics](/content/notes/csharp-observer-pattern-basics.md)
- [RabbitMQ documentation](https://www.rabbitmq.com/)
- [Azure Service Bus](https://learn.microsoft.com/en-us/azure/service-bus-messaging/)
- [Apache Kafka](https://kafka.apache.org/)
