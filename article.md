# Clean Architecture in .NET: When does it make sense?

Clean Architecture separates business logic from infrastructure concerns, which can make an application easier to understand, test, and maintain. The question is whether every ASP.NET Core application needs the multiple projects, layers, and interfaces that often come with it.

Consider a small Order Processing API. Customers can place orders, the application validates the items, calculates the total, and saves everything to a database.

A Minimal API endpoint using Entity Framework Core seems like a reasonable place to start. The requirements are straightforward, and introducing additional architectural layers might not provide much value yet.

Then the requirements change. The application might need discount rules, order cancellations, or more complex business workflows. Does that justify moving to Clean Architecture, or would a simpler approach still be enough?

To explore that decision, I'll compare two implementations of the same API: a straightforward Minimal API and a version built with Clean Architecture. Both handle the same core order processing, so the comparison can focus on what the additional structure provides and what it costs. The complete source code for both is in the [Engineering Playground repository](https://github.com/NGeorgievKolev/engineering-playground) on GitHub.

## Starting with a simple API

In the first version, a customer can create an order containing one or more products. The application needs to validate the request, retrieve the product prices, calculate the total amount, and save the order to a database. A Minimal API endpoint that works directly with Entity Framework Core covers all of that without separate application and infrastructure projects or additional abstractions.

Keeping things simple doesn't mean ignoring code quality. The endpoint still needs proper validation and code that's easy to understand and change. Here's a simplified version of it:

```csharp
app.MapPost("/orders", async (
    CreateOrderRequest request,
    AppDbContext db) =>
{
    // Validate the request and load products...

    var order = new Order
    {
        CreatedAtUtc = DateTime.UtcNow
    };

    foreach (var item in request.Items)
    {
        var product = products[item.ProductId];

        order.Items.Add(new OrderItem
        {
            ProductId = product.Id,
            Quantity = item.Quantity,
            UnitPrice = product.Price
        });
    }

    order.Total = order.Items.Sum(
        item => item.UnitPrice * item.Quantity);

    db.Orders.Add(order);
    await db.SaveChangesAsync();

    return Results.Created($"/orders/{order.Id}", new
    {
        order.Id,
        order.Total
    });
});
```

The endpoint handles the entire process, from validating the request to calculating the total and saving the order. It uses `AppDbContext` directly, with no repository interface, application service, or separate infrastructure layer involved.

For a small application with limited business rules, I think this is a reasonable approach. You can follow the entire operation without jumping between multiple files or projects.

The trade-off is that the endpoint is responsible for more than handling HTTP requests. It also contains logic related to order creation and persistence. That's manageable while the requirements are simple. With more business rules, I'd start to question whether those responsibilities should stay together.

## When complexity grows

The initial implementation works well and is easy enough to follow. The next version introduces two additional requirements. Orders with a subtotal above €200 should receive a 10% discount. Customers should also be able to cancel their orders, but only while an order is still pending.

Neither requirement is particularly difficult to implement. A few conditions in the existing endpoints could cover them, and for an application of this size, that might still be a perfectly reasonable solution.

The challenge appears when business rules start changing or interacting with one another. Discount policies might become more complicated, order statuses might introduce additional restrictions, and the same rules might need to be applied in different parts of the application. Keeping everything inside HTTP endpoints can then become harder to manage.

That doesn't automatically call for Clean Architecture. Before adding layers, I'd look at which responsibilities would benefit from being separated.

### Business rules inside the endpoint

With these requirements in place, the `POST /orders` endpoint calculates a discount based on the order subtotal, while the cancellation endpoint checks whether an order is still pending before updating its status. In the simple implementation, the discount calculation looks like this:

```csharp
order.Discount = order.Subtotal > 200m
    ? decimal.Round(
        order.Subtotal * 0.10m,
        2,
        MidpointRounding.AwayFromZero)
    : 0m;

order.Total = order.Subtotal - order.Discount;
```

There's nothing inherently wrong with keeping this logic in the endpoint. But changing or reusing the discount policy would mean revisiting the HTTP request-handling code.

The cancellation rule raises a similar question. Whether an order can be cancelled is a business decision, even when the check sits inside an endpoint.

This is where I'd consider moving business rules away from request handling. A small application service or a method on the domain entity might be enough. I want the code to stay understandable as the requirements evolve, without adding more structure than the application needs.

## Introducing Clean Architecture

A few new business rules aren't enough on their own to justify restructuring the entire application. The discount calculation could move into a service and the cancellation rule into the `Order` entity, and the result would still be a perfectly reasonable single-project application.

What interests me about Clean Architecture is not the number of projects or interfaces, but the direction of dependencies. Business logic shouldn't need to depend on the frameworks and infrastructure around it.

### The dependency rule

One of the central ideas behind Clean Architecture is that dependencies should point inward, toward the business logic. In this implementation, the Domain contains the entities and rules that describe how orders behave. It doesn't reference ASP.NET Core, Entity Framework Core, or SQLite.

The Application layer coordinates operations such as creating and cancelling orders. It depends on the Domain and defines interfaces for the external capabilities it needs, including order persistence and product pricing.

Infrastructure implements those interfaces using Entity Framework Core and SQLite. The API handles incoming HTTP requests, calls the application use cases, and translates their results into HTTP responses.

The Application layer doesn't need to know which database sits behind its interfaces. Infrastructure depends on the application contracts, not the other way around. This gives business rules a clear place and makes it possible to test them without involving the HTTP pipeline or a database.

These boundaries come with additional code and configuration. Simply splitting a project into multiple assemblies doesn't guarantee better architecture.

### Moving business rules into the Domain

Order cancellation is a good example. The original Minimal API checks the order status directly inside the endpoint. That works, but the rule is part of the HTTP request-handling code. In the Clean Architecture version, the `Order` entity is responsible for deciding whether it can be cancelled:

```csharp
public void Cancel()
{
    if (Status != OrderStatus.Pending)
    {
        throw new InvalidOperationException(
            "Only pending orders can be cancelled.");
    }

    Status = OrderStatus.Cancelled;
}
```

Now the order protects its own state. The cancellation rule doesn't depend on HTTP status codes or database operations, which makes it possible to test it directly. A pending order can be cancelled, while attempting to cancel an already cancelled order throws an exception.

I think this is a meaningful improvement, but it doesn't take four separate projects to achieve it. A domain method like this can work just as well in a small, single-project application. Clean Architecture becomes more interesting when the goal is to preserve these boundaries consistently as the application grows.

### Coordinating operations in the Application layer

The Domain decides whether an order can be cancelled, but it doesn't need to know how orders are loaded or saved. Coordinating those steps is the job of the Application layer. Its `CancelOrder` use case depends on an `IOrderRepository` interface rather than working directly with Entity Framework Core:

```csharp
public async Task<CancelOrderResult> ExecuteAsync(
    int orderId,
    CancellationToken cancellationToken = default)
{
    var order = await repository.GetByIdAsync(
        orderId,
        cancellationToken);

    if (order is null)
        return CancelOrderResult.NotFound;

    if (order.Status == OrderStatus.Cancelled)
        return CancelOrderResult.AlreadyCancelled;

    order.Cancel();

    await repository.SaveChangesAsync(cancellationToken);

    return CancelOrderResult.Success;
}
```

The use case coordinates the operation: it retrieves the order, handles expected outcomes, asks the domain entity to perform the cancellation, and saves the result.

The business rule still lives in `Order.Cancel()`. The use case checks for an already cancelled order so it can return an explicit result, while the domain entity remains responsible for protecting its own state.

The API can then translate `Success`, `NotFound`, or `AlreadyCancelled` into the appropriate HTTP response without making the Application layer depend on HTTP concepts. A fake repository is enough to test the use case, and the Domain tests can verify the cancellation rule independently.

In exchange, the solution now has an interface, a use case, a result type, dependency injection configuration, and separate projects. For a small API, that might be more structure than necessary. For an application with growing workflows and changing business rules, the separation may become much more valuable.

## When is Clean Architecture worth the complexity?

Both versions can create orders, apply discounts, and handle cancellations. The first uses a straightforward Minimal API with Entity Framework Core. The second separates the application into Domain, Application, Infrastructure, and API layers. The biggest difference is where responsibilities live.

In the simple implementation, the endpoints handle HTTP requests, business decisions, and database operations. Everything is close together, which makes the application easy to follow when the requirements are small.

In the Clean Architecture version, those responsibilities are separated. The Domain owns the business rules, the Application layer coordinates operations, and Infrastructure handles persistence.

This makes it easier to reason about business behavior independently of HTTP and database concerns. Separate tests cover the Domain and Application layers in isolation, and integration tests cover the EF Core implementation.

That separation has a cost. What started as a single ASP.NET Core project has grown into multiple projects, interfaces, use cases, repository implementations, and dependency injection configuration. That's a considerable amount of structure for an API that creates and cancels orders.

If I were building a small internal API with a few stable business rules, I probably wouldn't start with the full Clean Architecture setup. A well-organized Minimal API, perhaps with a small application service and some domain methods, would likely be enough.

On the other hand, if the application were expected to support more complex workflows, frequently changing business policies, or multiple ways of interacting with the same business logic, I would be more inclined to introduce explicit architectural boundaries.

Clean Architecture doesn't automatically make an application better. It's a way to manage certain kinds of complexity, but its value depends on the problems the application actually has.

## Final thoughts

Clean Architecture is a valuable approach, but I wouldn't introduce it automatically into every .NET application. As this Order Processing API shows, a simple implementation can be perfectly reasonable when the requirements are straightforward. Adding more layers doesn't necessarily make the code better.

What matters is understanding when the current structure starts getting in the way. If business rules become harder to maintain, responsibilities start overlapping, or testing requires too much setup, introducing clearer boundaries might be worth the additional complexity. But if the application is small, easy to understand, and simple to change, there's nothing wrong with keeping it that way.

For me, good architecture isn't about following a particular template. It's about making decisions that fit the problem I'm trying to solve.

And sometimes, the simplest solution really is the right one.