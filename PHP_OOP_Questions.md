# PHP OOP Interview Questions for 10+ Years Experience

## 1. Advanced OOP Concepts

### Q1: Explain the difference between Abstract Classes and Interfaces in PHP 8.x. When would you use each?

**Answer:**
- **Abstract Classes:**
  - Can have both abstract and concrete methods
  - Can have properties with default values
  - Can have constructor/destructor
  - Support access modifiers (public, protected, private)
  - A class can extend only one abstract class
  - Use when you have shared code/logic for related classes

- **Interfaces:**
  - Only method signatures (contracts)
  - Cannot have properties (until PHP 8.0, now can have constants)
  - Cannot have constructor/destructor
  - All methods are public by default
  - A class can implement multiple interfaces
  - Use when you need to define a contract that unrelated classes can follow

**Example:**
```php
// Abstract Class
abstract class Vehicle {
    protected $speed = 0;
    
    abstract public function start();
    
    public function getSpeed() {
        return $this->speed;
    }
}

// Interface
interface Flyable {
    public function takeOff();
    public function land();
}

class Airplane extends Vehicle implements Flyable {
    public function start() {
        $this->speed = 100;
    }
    
    public function takeOff() {
        // Implementation
    }
    
    public function land() {
        // Implementation
    }
}
```

### Q2: Explain PHP 8.x Features: Attributes, Named Arguments, Union Types, and Match Expressions

**Answer:**

**Attributes (PHP 8.0):**
```php
#[Route('/api/users', methods: ['GET'])]
class UserController {
    #[Authorize(roles: ['admin', 'user'])]
    public function index() {
        // Method implementation
    }
}
```

**Named Arguments (PHP 8.0):**
```php
function createUser(string $name, string $email, int $age = 18, bool $active = true) {
    // Implementation
}

// Call with named arguments
createUser(name: 'John', email: 'john@example.com', active: false);
```

**Union Types (PHP 8.0):**
```php
function processValue(string|int|float $value): string|int {
    if (is_string($value)) {
        return strtoupper($value);
    }
    return $value * 2;
}
```

**Match Expression (PHP 8.0):**
```php
$result = match($status) {
    'pending' => 'Waiting for approval',
    'approved' => 'Active',
    'rejected' => 'Denied',
    default => 'Unknown status'
};
```

### Q3: Explain Traits in PHP. How do you resolve trait conflicts?

**Answer:**
Traits allow code reuse in single inheritance languages. They solve the "diamond problem" differently than multiple inheritance.

**Trait Conflict Resolution:**
```php
trait TraitA {
    public function method() {
        return 'TraitA';
    }
}

trait TraitB {
    public function method() {
        return 'TraitB';
    }
}

class MyClass {
    use TraitA, TraitB {
        TraitB::method insteadof TraitA;  // Use TraitB's method
        TraitA::method as methodA;        // Alias TraitA's method
    }
}
```

### Q4: Explain Late Static Binding in PHP

**Answer:**
Late Static Binding allows you to reference the called class in a context of static inheritance.

```php
class ParentClass {
    public static function who() {
        echo __CLASS__;
    }
    
    public static function test() {
        static::who();  // Late static binding
        self::who();    // Always ParentClass
    }
}

class ChildClass extends ParentClass {
    public static function who() {
        echo __CLASS__;
    }
}

ChildClass::test();  // Outputs: ChildClass (with static::) or ParentClass (with self::)
```

### Q5: Explain Magic Methods in PHP. Which ones are most important?

**Answer:**
Magic methods are special methods that override default PHP behavior.

**Important Magic Methods:**
```php
class Example {
    // Constructor/Destructor
    public function __construct() {}
    public function __destruct() {}
    
    // Property access
    public function __get($name) {}
    public function __set($name, $value) {}
    public function __isset($name) {}
    public function __unset($name) {}
    
    // Method calls
    public function __call($name, $arguments) {}      // Non-static
    public static function __callStatic($name, $arguments) {}  // Static
    
    // Serialization
    public function __sleep() {}
    public function __wakeup() {}
    public function __serialize(): array {}
    public function __unserialize(array $data): void {}
    
    // String representation
    public function __toString(): string {}
    
    // Object invocation
    public function __invoke(...$args) {}
    
    // Cloning
    public function __clone() {}
}
```

### Q6: Explain Dependency Injection and Service Container Pattern

**Answer:**
Dependency Injection is a design pattern where dependencies are injected rather than created inside the class.

```php
// Without DI (Tight Coupling)
class UserController {
    private $userService;
    
    public function __construct() {
        $this->userService = new UserService();  // Bad
    }
}

// With DI (Loose Coupling)
class UserController {
    private $userService;
    
    public function __construct(UserService $userService) {
        $this->userService = $userService;  // Good
    }
}

// Service Container
class Container {
    private $bindings = [];
    
    public function bind($key, $resolver) {
        $this->bindings[$key] = $resolver;
    }
    
    public function resolve($key) {
        if (isset($this->bindings[$key])) {
            return call_user_func($this->bindings[$key], $this);
        }
        throw new Exception("Binding not found: {$key}");
    }
}
```

### Q7: Explain SOLID Principles in PHP Context

**Answer:**

**S - Single Responsibility Principle:**
```php
// Bad
class User {
    public function save() {}
    public function sendEmail() {}
    public function generateReport() {}
}

// Good
class User {
    public function save() {}
}
class EmailService {
    public function send(User $user) {}
}
class ReportGenerator {
    public function generate(User $user) {}
}
```

**O - Open/Closed Principle:**
```php
// Good - Open for extension, closed for modification
interface PaymentMethod {
    public function pay($amount);
}

class CreditCard implements PaymentMethod {
    public function pay($amount) {}
}

class PayPal implements PaymentMethod {
    public function pay($amount) {}
}
```

**L - Liskov Substitution Principle:**
Subtypes must be substitutable for their base types.

**I - Interface Segregation Principle:**
Clients shouldn't depend on interfaces they don't use.

**D - Dependency Inversion Principle:**
Depend on abstractions, not concretions.

### Q8: Explain PHP 8.x Readonly Properties and Enums

**Answer:**

**Readonly Properties (PHP 8.1):**
```php
class User {
    public readonly string $id;
    public readonly DateTime $createdAt;
    
    public function __construct(string $id) {
        $this->id = $id;
        $this->createdAt = new DateTime();
    }
}
```

**Enums (PHP 8.1):**
```php
enum Status: string {
    case PENDING = 'pending';
    case APPROVED = 'approved';
    case REJECTED = 'rejected';
    
    public function color(): string {
        return match($this) {
            self::PENDING => 'yellow',
            self::APPROVED => 'green',
            self::REJECTED => 'red',
        };
    }
}

// Usage
$status = Status::APPROVED;
echo $status->value;  // 'approved'
echo $status->color();  // 'green'
```

### Q9: Explain Reflection API in PHP

**Answer:**
Reflection API allows inspection of classes, methods, properties at runtime.

```php
class User {
    private $name;
    public function getName() {}
}

$reflection = new ReflectionClass('User');

// Get properties
$properties = $reflection->getProperties();
foreach ($properties as $property) {
    echo $property->getName();
    echo $property->isPrivate() ? 'private' : 'public';
}

// Get methods
$methods = $reflection->getMethods();

// Create instance
$user = $reflection->newInstance();

// Invoke method
$method = $reflection->getMethod('getName');
$method->invoke($user);
```

### Q10: Explain Design Patterns: Factory, Singleton, Observer, Strategy

**Answer:**

**Factory Pattern:**
```php
interface DatabaseConnection {
    public function connect();
}

class MySQLConnection implements DatabaseConnection {
    public function connect() {}
}

class PostgreSQLConnection implements DatabaseConnection {
    public function connect() {}
}

class DatabaseFactory {
    public static function create(string $type): DatabaseConnection {
        return match($type) {
            'mysql' => new MySQLConnection(),
            'postgresql' => new PostgreSQLConnection(),
            default => throw new InvalidArgumentException()
        };
    }
}
```

**Singleton Pattern:**
```php
class Database {
    private static ?self $instance = null;
    
    private function __construct() {}
    
    public static function getInstance(): self {
        if (self::$instance === null) {
            self::$instance = new self();
        }
        return self::$instance;
    }
    
    private function __clone() {}
    public function __wakeup() {
        throw new Exception("Cannot unserialize singleton");
    }
}
```

**Observer Pattern:**
```php
interface Observer {
    public function update($data);
}

class UserObserver implements Observer {
    public function update($data) {
        // Handle update
    }
}

class Subject {
    private $observers = [];
    
    public function attach(Observer $observer) {
        $this->observers[] = $observer;
    }
    
    public function notify($data) {
        foreach ($this->observers as $observer) {
            $observer->update($data);
        }
    }
}
```

**Strategy Pattern:**
```php
interface PaymentStrategy {
    public function pay($amount);
}

class CreditCardPayment implements PaymentStrategy {
    public function pay($amount) {}
}

class PayPalPayment implements PaymentStrategy {
    public function pay($amount) {}
}

class PaymentProcessor {
    private PaymentStrategy $strategy;
    
    public function setStrategy(PaymentStrategy $strategy) {
        $this->strategy = $strategy;
    }
    
    public function process($amount) {
        return $this->strategy->pay($amount);
    }
}
```

