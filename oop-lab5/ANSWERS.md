# Lab 5 — UML Class Diagrams

## Step 1

```mermaid
classDiagram
    class Restaurant {
        -name: string
        -address: string
        +getName() string
    }
```

## Step 4

**Prediction 1**

| Line | Will it be underlined in red? Which symbol tells you? | The error message |
|---|---|---|
| (a) | Yes. The `<<abstract>>` symbol shows that `MenuItem` is an abstract class. | Cannot create an instance of an abstract class. |
| (b) | Yes. The `#` symbol means `category()` is protected, so it cannot be called from this test line. | Property 'category' is protected and only accessible within class 'Dish' and its subclasses. |
| (c) | Yes. The `-` symbol means `name` is private, so it can only be read inside `Customer`. | Property 'name' is private and only accessible within class 'Customer'. |

## Step 5

**Question 1**

- (a) Yes. `0..*` at the `Order` end means one customer can have zero orders or many orders.
- (b) No. `1` at the `Customer` end means each order belongs to exactly one customer.
- (c) Yes. `0..*` at the `OrderLine` end means Bissap can appear in several order lines.
- (d) No. `1` at the `MenuItem` end means each order line refers to exactly one menu item.

## Step 6

**Question 2**

A list of `MenuItem` objects would have to repeat the same item to represent multiple portions. An `OrderLine` stores the item and the quantity ordered together.

## Step 7

**Question 3**

An `Order` owns its `OrderLine` objects, so the filled diamond is on the `Order` side, while each `OrderLine` refers to a `MenuItem` that exists independently and can appear in other orders.

## Step 8

**Question 4**

- (a) The code is correct. Each `Order` stores its customer. Two orders can both store `awa`, even if Awa has no list of orders.
- (b) The diagram does not match a new order. Just after `new Order(awa)`, the list is empty. I would change `1..*` to `0..*` at the `OrderLine` end and keep `1` at the `Order` end.

## Step 10

**Prediction 2**

```text
Moussa
undefined Moussa Médina
```

**Question 5**

Line 88 removes Moussa from Plateau. Line 89 adds the same `moussa` object to Médina, and line 90 still calls his `moveTo()` method. He exists after leaving the first zone. Also, `addCourier()` just adds him to a list, so two zones can both have him in their lists.

## Step 11

**Question 6**

`Dispatcher` would need a field such as `private zone: DeliveryZone` to keep the zone after `assign()` finishes. In this code, the zone is only a parameter.

## Part B diagram

```mermaid
classDiagram
    direction TB
    class Trackable {
        <<interface>>
        +location() string
    }
    class Courier {
        -name: string
        -position: string
        +Courier(name: string, position: string)
        +getName() string
        +moveTo(place: string) void
        +location() string
    }
    class DeliveryBike {
        -plate: string
        -gpsFix: string
        +DeliveryBike(plate: string, gpsFix: string)
        +location() string
    }
    class DeliveryZone {
        -name: string
        -couriers: Courier[]
        +DeliveryZone(name: string)
        +getName() string
        +addCourier(courier: Courier) void
        +removeCourier(courier: Courier) boolean
        +firstAvailable() Courier | undefined
    }
    class Dispatcher {
        +assign(orderRef: string, zone: DeliveryZone) string | undefined
    }
    Trackable <|.. Courier
    Trackable <|.. DeliveryBike
    DeliveryZone "0..*" o-- "0..*" Courier : has
    Dispatcher ..> DeliveryZone : uses
    Dispatcher ..> Courier : uses
```

## Step 12

**Question 7**

| Relationship | Line number in `dispatch.ts` | That line of code |
|---|---:|---|
| `Courier` realizes `Trackable` | 5 | `class Courier implements Trackable {` |
| `DeliveryBike` realizes `Trackable` | 27 | `class DeliveryBike implements Trackable {` |
| `DeliveryZone` keeps references to couriers | 43 | `private couriers: Courier[] = [];` |
| `Dispatcher` uses `DeliveryZone` | 70 | `assign(orderRef: string, zone: DeliveryZone): string \| undefined {` |
| `Dispatcher` uses `Courier` | 73 | `` return `${courier.getName()} takes ${orderRef} in ${zone.getName()}`; `` |

## Step 13

**Prediction 3**

```text
6500 5000
26500 25000
```

Fatou gets only Awa's first line, the two portions of thieb. Both orders point to the same line, so changing its quantity to 10 changes Fatou's total too.

## Step 14

**Question 8**

One line now belongs to two orders. `getLines()` gives out the actual list and its lines. `addExistingLine()` takes one of those lines and puts it in another order without making a new one.

## Step 15

With `copyFrom()`, Fatou gets her own two lines. After Awa changes the thieb quantity, Awa's total is 26500 FCFA and Fatou's total is still 6500 FCFA.

## Step 16

**Question 9**

- **Is-a.** This test fails first. A courier delivers orders. Having a name and phone number does not make that person a customer.
- **Substitution.** Passing Moussa to `new Order(...)` as the customer would say he placed the order, even if he only delivers it.
- **Stability.** Moussa can place an order today and still deliver orders tomorrow. Placing one order changes his role in that sale, not what kind of person he is.

I would draw two separate classes. If both need the same contact details, each can refer to a `ContactDetails` object.

## Step 17

**Question 10**

```mermaid
classDiagram
    direction TB
    PromoCalculator ..> Order : reads
    Menu "1" *-- "1..*" MenuSection : contains
    MenuSection "0..*" o-- "0..*" MenuItem : lists
    Restaurant "0..*" -- "1..*" Courier : works with
```

| # | Relationship | Reason |
|---|---|---|
| 1 | Dependency | `apply()` reads the order to compute the discount and keeps nothing when it finishes. |
| 2 | Composition | The menu creates its sections and each section belongs to that menu alone. |
| 3 | Aggregation | The same Bissap can appear in both Drinks and Lunch deals. |
| 4 | Association | A restaurant works with several couriers, and each courier can work for several restaurants. |

## Part E — first draft


```mermaid
classDiagram
    direction TB
    class Vehicle {
        <<abstract>>
        -plateNumber: string
        -seatingCapacity: number
        +insuranceExpiry() Date
    }
    class Minibus
    class Taxi {
        -farePerKm: number
    }
    class Route {
        -name: string
    }
    class Stop {
        -name: string
    }
    class Driver {
        -name: string
        -licenceNumber: string
        +insuranceExpiry() Date
    }
    class Trip {
        -date: Date
    }
    class Ticket {
        -number: string
        -price: number
    }
    class FareCalculator {
        +ticketPrice(route: Route, stopsTravelled: number) number
    }
    class Insurable {
        <<interface>>
        +insuranceExpiry() Date
    }
    Vehicle <|-- Minibus
    Vehicle <|-- Taxi
    Insurable <|.. Vehicle
    Insurable <|.. Driver
    Minibus "0..*" --> "1" Route : serves
    Trip "0..*" --> "1" Driver : records
    Trip "0..*" --> "1" Vehicle : records
    Trip "0..*" --> "1" Route : records
    Trip "1" *-- "0..*" Ticket : contains
    Route "0..*" o-- "1..*" Stop : lists
    FareCalculator ..> Route : uses
```

## Part E — final

```mermaid
classDiagram
    direction TB
    class Vehicle {
        <<abstract>>
        -plateNumber: string
        -seatingCapacity: number
        +insuranceExpiry() Date
    }
    class Minibus
    class Taxi {
        -farePerKm: number
    }
    class Route {
        -name: string
    }
    class Stop {
        -name: string
    }
    class Driver {
        -name: string
        -licenceNumber: string
        +insuranceExpiry() Date
    }
    class Trip {
        -date: Date
    }
    class Ticket {
        -number: string
        -price: number
    }
    class FareCalculator {
        +ticketPrice(route: Route, stopsTravelled: number) number
    }
    class Insurable {
        <<interface>>
        +insuranceExpiry() Date
    }
    Vehicle <|-- Minibus
    Vehicle <|-- Taxi
    Insurable <|.. Vehicle
    Insurable <|.. Driver
    Minibus "0..*" --> "1" Route : serves one fixed route
    Trip "0..*" --> "1" Driver : records
    Trip "0..*" --> "1" Vehicle : records
    Trip "0..*" --> "1" Route : records
    Trip "1" *-- "0..*" Ticket : contains
    Route "0..*" o-- "1..*" Stop : ordered stops
    FareCalculator ..> Route : uses
```

**Step 22 — Question 11**

| Classes | Relationship | Requirement sentence that justifies it |
|---|---|---|
| `Minibus`, `Vehicle` | Generalization | “Each vehicle is either a minibus (which serves one fixed route) or a taxi (which has a fare per kilometre).” |
| `Taxi`, `Vehicle` | Generalization | “Each vehicle is either a minibus (which serves one fixed route) or a taxi (which has a fare per kilometre).” |
| `Vehicle`, `Insurable` | Realization | “Vehicles and drivers must both be able to report `insuranceExpiry(): Date`.” |
| `Driver`, `Insurable` | Realization | “Vehicles and drivers must both be able to report `insuranceExpiry(): Date`.” |
| `Minibus`, `Route` | Association | “Each vehicle is either a minibus (which serves one fixed route) or a taxi (which has a fare per kilometre).” |
| `Trip`, `Driver` | Association | “A trip records a date, the driver, the vehicle and the route.” |
| `Trip`, `Vehicle` | Association | “A trip records a date, the driver, the vehicle and the route.” |
| `Trip`, `Route` | Association | “A trip records a date, the driver, the vehicle and the route.” |
| `Trip`, `Ticket` | Composition | “A ticket has a number and a price, belongs to exactly one trip, and means nothing without it.” |
| `Route`, `Stop` | Aggregation | “The same stop, for example Colobane, is used by several routes.” |
| `FareCalculator`, `Route` | Dependency | “A fare calculator computes a ticket price from a route and a number of stops travelled. It keeps nothing.” |

- (a) The hardest link to choose was between `Route` and `Stop`. Colobane helped me decide. If one route closes, the other routes still use that same stop, so I chose the hollow diamond.
- (b) I changed `lists` to `ordered stops` because the order of the stops matters on a route. I also changed `serves` to `serves one fixed route` because the number `1` shows how many routes the minibus serves, but the word “fixed” tells us that it stays on that route.
