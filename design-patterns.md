# 🧩 Design Patterns — Encryption Enchanter

## Repository (01 of 10)

Your service asks the repository for an order and never writes a query itself. All the database code lives in one class, so you can swap in a mock for tests or move to another database without touching your business logic.

```ts
interface OrderRepo {
  find(id): Promise<Order>;
  save(order): Promise<void>;
}

async function pay(repo, id) {
  const order = await repo.find(id);
  order.markPaid();
  await repo.save(order);
}
```

## Factory (02 of 10)

The app asks for a payment provider and the factory decides which one to build from config. When the business adds PayPal next quarter, you change the factory and the rest of the codebase doesn't notice.

```ts
const providers = {
  stripe: () => new Stripe(),
  razorpay: () => new Razorpay(),
  paypal: () => new PayPal(),
};

function createPayment(name) {
  return providers[name]();
}

const pay = createPayment(config.psp);
await pay.charge(order);
```

## Singleton (03 of 10)

Every service gets the same config, logger or cache instance instead of building its own. It's handy for shared resources, but once it turns into a global variable your dependencies get hidden and your tests get harder to write.

```ts
class Config {
  static #instance;

  static get() {
    Config.#instance ??= new Config();
    return Config.#instance;
  }
}

const a = Config.get();
const b = Config.get(); // a === b
```

## Strategy (04 of 10)

Each discount rule lives in its own strategy and checkout picks the right one at runtime. Adding a new promotion means adding one more strategy, not another branch in a method that already knows every rule.

```ts
const discounts = {
  premium: (t) => t * 0.8,
  student: (t) => t * 0.85,
  festival: (t) => t - 500,
};

function checkout(cart, type) {
  const apply = discounts[type];
  return apply(cart.total);
}
```

## Observer (05 of 10)

The order service publishes an `OrderPlaced` event and moves on. Inventory, email, loyalty and analytics each listen and react on their own, so adding a new listener never means changing the order service. Kafka and RabbitMQ work the same way.

```ts
// order service
events.emit("OrderPlaced", order);

// everyone else
events.on("OrderPlaced", updateStock);
events.on("OrderPlaced", sendEmail);
events.on("OrderPlaced", addPoints);
events.on("OrderPlaced", trackSale);
```

## Builder (06 of 10)

When an object has a dozen optional fields, you set each one by name and call `build()` at the end. Nobody has to remember which of fifteen constructor arguments is the phone number, and `build()` can check the result before you get it.

```ts
const profile = new ProfileBuilder()
  .name("Asha")
  .email("asha@mail.com")
  .phone("+91 98765 43210")
  .company("Acme")
  .notifications({ email: true })
  .build();
```

## Adapter (07 of 10)

Every vendor returns data in its own shape, with different field names, different casing and sometimes XML. The adapter translates each one into the format your app expects, so an API change upstream only touches the adapter.

```ts
class RazorpayAdapter {
  toPayment(res) {
    return {
      id: res.customer_id,
      amount: res.amount_paise / 100,
      status: res.state,
    };
  }
}
```

## Decorator (08 of 10)

Caching, logging, metrics and auth each wrap the product service instead of living inside it. You stack the wrappers you need and the core service keeps doing its one job. Middleware in most backend frameworks works this way.

```ts
let products = new ProductService();

products = withCache(products);
products = withLogging(products);
products = withMetrics(products);
products = withAuth(products);

await products.get("sku_42");
```

## CQRS (09 of 10)

Commands change data through the write model, and queries read from a separate model that's shaped for fast lookups. Each side can scale on its own, but for a simple CRUD app the extra moving parts usually aren't worth it.

```ts
// command: changes data
async function updateProfile(cmd) {
  await writeDb.save(cmd);
  bus.emit("ProfileUpdated", cmd);
}

// query: reads only
async function getProfile(id) {
  return readDb.profiles.find(id);
}
```

## Circuit Breaker (10 of 10)

After five failures the breaker opens and calls fail fast with a fallback instead of waiting on timeouts. After 30 seconds it lets a few test calls through, and it closes again once the service has recovered.

```ts
// closed -> open -> half-open
const breaker = new Breaker(pay, {
  failureThreshold: 5,
  resetTimeout: 30_000,
});

breaker.fallback(() => queueForRetry());

await breaker.fire(order);
```

---

*Compiled from study material collected by Radu; original series by @lasglowtech.*

Made by Encryption Enchanter — Petcu Radu Valentin
