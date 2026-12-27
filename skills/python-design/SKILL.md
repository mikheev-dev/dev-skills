---
name: "python-design"
description: "Python structure and design rules: packages, cohesion, reuse, constants, protocols, docstrings. Use when writing, refactoring, planning or reviewing non-trivial Python code."
---

# Python design

One standard for the agent that writes the code and the agent that reviews it. This file holds the rules. The `design-review` skill holds the review procedure and report format.

Project conventions win over this file. In existing code, apply the rules to what you add or change. Propose wider refactoring separately. Do not apply them to one-off scripts and notebooks.

## Before writing

Write a short design note, in the plan or your reply:

1. **Concepts**: the domain nouns and the rules they own
2. **Modules**: each new file and its responsibility in one sentence without "and"
3. **Reuse**: search the codebase, the installed dependencies and the standard library for what already does this, and name what you will reuse
4. **Dependencies**: which module imports which
5. **Seams**: each external source or service, and whether a second one is expected

Then write the code.

## Rules

### 1. Structure: packages by capability

- Group by what the code is about (`billing/`, `orders/`), not by kind (`utils/`, `helpers/`, `managers/`).
- Within a capability, keep three kinds of code apart:
  - **domain**: rules, calculations, value types. No I/O, no framework imports
  - **application**: use cases that coordinate the steps
  - **infrastructure**: database, HTTP, queues, files, LLM clients
- Dependencies point inward: infrastructure and application may import domain, never the reverse.
- Start with modules (`domain.py`, `service.py`, `storage.py`). Turn a module into a package when it holds several independent concepts. Do not create a directory for one small file.
- Entry points (CLI, route, worker) parse input, call a use case and format output. Wiring of concrete classes happens there.

```text
orders/
    __init__.py      # public API of the package
    domain.py        # Order, OrderLine, pricing rules
    service.py       # checkout use case
    ports.py         # PaymentGateway, OrderStore protocols
    infrastructure/
        http_payments.py
        postgres_store.py
```

Split a module when it has several reasons to change, not because of its line count.

### 2. Cohesion: data and its rules together

- Functions that keep passing the same group of arguments want a type. Use a frozen dataclass for values and a class when there is state or an invariant.
- Put a rule on the type that owns the data. Do not pull fields out and decide elsewhere.
- No raw `dict` or tuple for structured data across module boundaries.
- Stateless logic stays a function. A class with only `__init__` and one method is usually a function.

### 3. Constants and closed sets

- Name a literal when it is used more than once with the same meaning, or when its meaning is not obvious at the point of use.
- Closed set of options: `StrEnum` or `Literal`, not bare strings.
- Keep a constant next to the concept that owns it. No global `constants.py` dump.
- Values that differ between environments are configuration, not constants.
- Leave `0`, `1`, `""` and one-off log text alone.

### 4. Reuse: one home for each piece of knowledge

- Business rule or shared format in two places: extract it now, since the copies must change together.
- Simple code that merely looks similar: leave two copies, extract at the third.
- Prefer the smallest extraction: a function, a constant, a parameter. Not a new layer.
- A function reads at one level of abstraction. Extract a step when it has a name in the domain or needs its own test.
- Never extend a shared function with a boolean flag to fit a new caller. Split it.

### 5. Seams, protocols, composition, inheritance

- **Seam first**: an external source or service is passed in from outside and returns our own domain type, even when there is only one. Its raw format never leaves the adapter. No DI framework.
- **Protocol**: add it when any of these is true:
  - a second implementation exists, or the requirements or plan name one
  - a test fake in the code uses it at an I/O boundary
  - the user asks for extensibility

  Keep it small and define it on the side of the code that uses it, not of the implementation. Otherwise the seam is enough: a protocol can be added later without touching the implementation.
- **Contract apart from implementation**: a protocol lives in a different module from its production implementations, even when there is only one. The errors and result types it mentions stay with the protocol; prompts, vendor formats and parsing helpers go with the implementations. Importing the contract must not import a vendor SDK.
- **No factory, registry or plugin config** until the second implementation is real.
- **Composition**: the default way to share behaviour.
- **Inheritance**: only for a true "is a" relation where subclasses share behaviour and can replace the parent. Use an ABC when the base supplies shared logic. Keep it to one level.
- `if/elif` on a type or mode that keeps gaining cases: a dict of callables, or strategies behind a protocol. A stable two-case switch stays.

Seam without a protocol, for a single source:

```python
def import_orders(source: StripeOrders) -> list[Order]:
    """Return the valid orders from the source."""
    return [order for order in source.fetch() if order.is_valid]
```

When a second source is named, add the protocol and change one annotation. `StripeOrders` stays as it is:

```python
class OrderSource(Protocol):
    """Supplies orders in our own format."""

    def fetch(self) -> Iterable[Order]: ...


def import_orders(source: OrderSource) -> list[Order]: ...
```

### 6. Docstrings and types

- Docstring on every public module, class, function and method. Private code gets one when the reason is not obvious.
- First line says what it does for the caller. Then only what the signature cannot say: units, invariants, side effects, exceptions raised, why it is done this way.
- Do not restate the name or types. Follow the project's style, Google style otherwise.
- Full type hints on public signatures. `Any` only at untyped boundaries.

### 7. Do not reinvent

- Before writing retries, caching, date or URL parsing, validation, chunking or rate limiting, check the standard library and the installed dependencies.
- Do not add a heavy dependency to save a few lines. Ask before adding any new one.

### 8. Readability wins

- The main flow can be followed in one read. Boring and explicit beats clever.
- If applying a rule above makes the code harder to follow than the problem warrants, do not apply it.

### 9. Domain elements worth borrowing

Use these without full DDD:

- **Shared language**: code uses the same terms as the business
- **Value objects**: validated on creation, immutable (`Money`, `TenantId`)
- **Entities** protect their own invariants
- **Domain exceptions**, translated to HTTP or CLI errors at the edge
- **Repository protocol**, only when domain logic needs isolating from storage

Skip aggregates, domain events, CQRS and event sourcing unless the project already uses them or the user asks.

## Example

Before:

```python
def checkout(data):
    total = sum(i["price"] * i["qty"] for i in data["items"])
    if total < 50:
        total += 4.9
    r = requests.post("https://payments/charge", json={"amount": total}, timeout=30)
    db.execute("INSERT INTO orders VALUES (%s, %s)", (data["id"], r.json()["status"]))
```

After, spread over `domain.py`, `ports.py` and `service.py`. The protocols pay off because the tests use in-memory fakes:

```python
# domain.py
FREE_SHIPPING_FROM = Decimal("50")
SHIPPING_FEE = Decimal("4.90")


class PaymentStatus(StrEnum):
    """Outcome of charging an order."""

    PAID = "paid"
    DECLINED = "declined"


@dataclass(frozen=True)
class OrderLine:
    """One product in an order."""

    price: Decimal
    quantity: int

    def __post_init__(self) -> None:
        if self.quantity < 1:
            raise ValueError(f"quantity must be positive: {self.quantity}")


@dataclass(frozen=True)
class Order:
    """Customer order that knows its own price."""

    id: str
    lines: tuple[OrderLine, ...]

    @property
    def total(self) -> Decimal:
        """Amount to charge, including shipping below the free-shipping limit."""
        goods = sum((line.price * line.quantity for line in self.lines), Decimal(0))
        return goods if goods >= FREE_SHIPPING_FROM else goods + SHIPPING_FEE


# ports.py
class PaymentGateway(Protocol):
    """Charges customers."""

    def charge(self, order_id: str, amount: Decimal) -> PaymentStatus: ...


class OrderStore(Protocol):
    """Persists orders with their payment status."""

    def save(self, order: Order, status: PaymentStatus) -> None: ...


# service.py
def checkout(order: Order, payments: PaymentGateway, orders: OrderStore) -> PaymentStatus:
    """Charge the order and store the outcome, including declined payments."""
    status = payments.charge(order.id, order.total)
    orders.save(order, status)
    return status
```

For a ten-line script the first version would be fine.

## Self-check after writing

Work test-first if the project does. Once the tests pass, check your own diff and fix what fails:

- [ ] Each new module's job fits one sentence without "and"
- [ ] Domain logic has no I/O or framework imports, and imports point inward
- [ ] External sources are passed in and return our own types
- [ ] You searched for similar logic, constants, types and library functions
- [ ] No business rule or meaningful literal is repeated
- [ ] No argument group or raw dict that should be a type
- [ ] Each protocol, base class and layer meets a condition in rule 5
- [ ] No module holds both a protocol and its production implementation or the implementation's helpers
- [ ] Public docstrings say something the signature does not
- [ ] The main flow reads in one pass

Then run the project's formatter, linter, type checker and tests.

When reviewing someone else's change, follow the `design-review` skill. If it is not installed, use this checklist read-only and report at most 5 findings with file:line, cost and the smallest fix.

## Let tools check what they can

If the project lacks these, suggest them once and do not add them without agreement:

- Ruff `D` rules for missing docstrings, `PLR2004` for magic values
- `import-linter` for dependency direction
- Pylint `duplicate-code` for copied blocks
- mypy or pyright for types