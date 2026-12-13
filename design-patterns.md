# 🧩 Design Patterns — Encryption Enchanter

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

---

*Compiled from study material collected by Radu; original series by @lasglowtech.*

Made by Encryption Enchanter — Petcu Radu Valentin
