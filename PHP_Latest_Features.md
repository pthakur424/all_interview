# Latest PHP Features (PHP 8.x) Interview Questions

## 1. PHP 8.0 Features

### Q1: Explain Named Arguments

**Answer:**

```php
// Traditional positional arguments
function createUser(string $name, string $email, int $age = 18, bool $active = true) {
    // Implementation
}

createUser('John', 'john@example.com', 25, false);

// Named arguments (PHP 8.0+)
createUser(
    name: 'John',
    email: 'john@example.com',
    active: false,
    age: 25  // Order doesn't matter
);

// Benefits:
// 1. Self-documenting code
// 2. Skip optional parameters
// 3. Order independence
```

### Q2: Explain Attributes (Annotations)

**Answer:**

```php
// PHP 8.0+ Attributes replace docblock annotations
#[Route('/api/users', methods: ['GET', 'POST'])]
class UserController {
    #[Authorize(roles: ['admin'])]
    #[Cache(ttl: 3600)]
    public function index() {
        // Implementation
    }
}

// Attribute class definition
#[Attribute]
class Route {
    public function __construct(
        public string $path,
        public array $methods = ['GET']
    ) {}
}

#[Attribute]
class Authorize {
    public function __construct(public array $roles) {}
}

// Reading attributes using Reflection
$reflection = new ReflectionClass(UserController::class);
$attributes = $reflection->getAttributes(Route::class);
foreach ($attributes as $attribute) {
    $route = $attribute->newInstance();
    echo $route->path;  // '/api/users'
}
```

### Q3: Explain Union Types

**Answer:**

```php
// PHP 8.0+ Union Types
function processValue(string|int|float $value): string|int {
    if (is_string($value)) {
        return strtoupper($value);
    }
    return $value * 2;
}

// Property types
class User {
    public string|int $id;  // Can be string or int
    
    public function setId(string|int $id): void {
        $this->id = $id;
    }
}

// Nullable union
function process(?string|int $value): void {
    // $value can be string, int, or null
}
```

### Q4: Explain Match Expression

**Answer:**

```php
// PHP 8.0+ Match Expression (better than switch)
$status = 'pending';

// Old switch
switch ($status) {
    case 'pending':
        $message = 'Waiting for approval';
        break;
    case 'approved':
        $message = 'Active';
        break;
    case 'rejected':
        $message = 'Denied';
        break;
    default:
        $message = 'Unknown';
}

// New match (strict comparison, returns value)
$message = match($status) {
    'pending' => 'Waiting for approval',
    'approved' => 'Active',
    'rejected' => 'Denied',
    default => 'Unknown'
};

// Multiple conditions
$result = match(true) {
    $age < 18 => 'Minor',
    $age < 65 => 'Adult',
    default => 'Senior'
};

// Match with expressions
$result = match($user->getRole()) {
    'admin', 'super_admin' => 'Full Access',
    'editor' => 'Edit Access',
    'viewer' => 'Read Only',
    default => 'No Access'
};
```

### Q5: Explain Constructor Property Promotion

**Answer:**

```php
// Before PHP 8.0
class User {
    private string $name;
    private string $email;
    private int $age;
    
    public function __construct(string $name, string $email, int $age) {
        $this->name = $name;
        $this->email = $email;
        $this->age = $age;
    }
}

// PHP 8.0+ Constructor Property Promotion
class User {
    public function __construct(
        private string $name,
        private string $email,
        private int $age
    ) {}
    
    // Properties are automatically created and assigned
}

// Mixed promotion
class User {
    private string $name;
    
    public function __construct(
        string $name,
        private string $email,  // Promoted
        private int $age         // Promoted
    ) {
        $this->name = $name;  // Manual assignment
    }
}
```

## 2. PHP 8.1 Features

### Q6: Explain Enums

**Answer:**

```php
// PHP 8.1+ Enums
enum Status: string {
    case PENDING = 'pending';
    case APPROVED = 'approved';
    case REJECTED = 'rejected';
    
    // Methods in enums
    public function color(): string {
        return match($this) {
            self::PENDING => 'yellow',
            self::APPROVED => 'green',
            self::REJECTED => 'red',
        };
    }
    
    public function isPending(): bool {
        return $this === self::PENDING;
    }
}

// Usage
$status = Status::APPROVED;
echo $status->value;        // 'approved'
echo $status->color();      // 'green'
echo $status->name;         // 'APPROVED'

// Backed enums (with values)
enum Priority: int {
    case LOW = 1;
    case MEDIUM = 2;
    case HIGH = 3;
}

// Pure enums (without values)
enum Direction {
    case NORTH;
    case SOUTH;
    case EAST;
    case WEST;
}

// Enum in switch/match
$message = match($status) {
    Status::PENDING => 'Waiting',
    Status::APPROVED => 'Active',
    Status::REJECTED => 'Denied'
};
```

### Q7: Explain Readonly Properties

**Answer:**

```php
// PHP 8.1+ Readonly Properties
class User {
    public readonly string $id;
    public readonly DateTime $createdAt;
    
    public function __construct(string $id) {
        $this->id = $id;
        $this->createdAt = new DateTime();
    }
    
    // Can only be set once (in constructor or property declaration)
}

$user = new User('123');
// $user->id = '456';  // Error: Cannot modify readonly property

// Readonly class (PHP 8.2+)
readonly class User {
    public function __construct(
        public string $name,
        public string $email
    ) {}
}
```

### Q8: Explain Intersection Types

**Answer:**

```php
// PHP 8.1+ Intersection Types
interface Loggable {
    public function log(string $message): void;
}

interface Cacheable {
    public function cache(): void;
}

// Function accepts object that implements BOTH interfaces
function process(Loggable&Cacheable $object): void {
    $object->log('Processing');
    $object->cache();
}

// Class implementing both
class Service implements Loggable, Cacheable {
    public function log(string $message): void {}
    public function cache(): void {}
}

process(new Service());  // OK
```

### Q9: Explain Never Return Type

**Answer:**

```php
// PHP 8.1+ Never return type
function redirect(string $url): never {
    header("Location: $url");
    exit();  // Never returns
}

function throwException(string $message): never {
    throw new Exception($message);
    // Code after throw is unreachable
}

// Difference from void:
// - void: Function returns nothing, but execution continues
// - never: Function never returns (always throws or exits)
```

## 3. PHP 8.2 Features

### Q10: Explain Readonly Classes

**Answer:**

```php
// PHP 8.2+ Readonly Classes
readonly class User {
    public function __construct(
        public string $name,
        public string $email,
        public DateTime $createdAt
    ) {}
    
    // All properties are automatically readonly
    // Cannot have untyped properties
    // Cannot have static properties
}

$user = new User('John', 'john@example.com', new DateTime());
// $user->name = 'Jane';  // Error: Cannot modify readonly property
```

### Q11: Explain Disjunctive Normal Form (DNF) Types

**Answer:**

```php
// PHP 8.2+ DNF Types
// Combination of intersection and union types

interface A {}
interface B {}
class C implements A, B {}

// DNF: (A&B)|string
function process((A&B)|string $value): void {
    // $value can be:
    // - Object implementing both A and B
    // - String
}

process(new C());  // OK
process('string'); // OK
```

### Q12: Explain Standalone null, false, and true Types

**Answer:**

```php
// PHP 8.2+ Standalone types
class Response {
    public function __construct(
        public true $success,      // Must be exactly true
        public false $error,        // Must be exactly false
        public null $data = null    // Must be exactly null
    ) {}
}

// Useful for strict boolean flags
function setEnabled(true $enabled): void {
    // Can only be called with true, not just any truthy value
}
```

## 4. Performance Improvements

### Q13: Explain JIT (Just-In-Time) Compilation

**Answer:**

```php
// PHP 8.0+ JIT Compilation
// Opcache configuration in php.ini:

[opcache]
opcache.enable=1
opcache.jit_buffer_size=100M
opcache.jit=tracing  # or 'function'

// JIT modes:
// - off: No JIT
// - on: JIT all functions
// - tracing: JIT hot paths (recommended)
// - function: JIT functions called multiple times

// Benefits:
// - 2-3x performance improvement for CPU-intensive code
// - Better for mathematical computations
// - Minimal impact on typical web applications
```

### Q14: Explain Performance Improvements in PHP 8.x

**Answer:**

**PHP 8.0:**
- JIT compilation
- Improved type system
- Attributes (faster than docblocks)
- Match expressions (faster than switch)

**PHP 8.1:**
- Enums (more efficient than constants)
- Readonly properties (compile-time optimization)
- Fibers (async support)

**PHP 8.2:**
- Readonly classes
- Performance improvements in various functions
- Better memory management

**Benchmark Example:**
```php
// PHP 7.4 vs PHP 8.0+ performance
// Typical improvements:
// - Array operations: 10-20% faster
// - String operations: 5-15% faster
// - Object operations: 10-30% faster
// - JIT-enabled code: 2-3x faster
```

## 5. Best Practices with Latest Features

### Q15: Modern PHP Code Examples

**Answer:**

```php
// Modern PHP 8.2+ Class
readonly class User {
    public function __construct(
        public string $name,
        public string $email,
        public DateTime $createdAt,
        public Status $status = Status::PENDING
    ) {}
    
    public function isActive(): bool {
        return $this->status === Status::APPROVED;
    }
}

// Modern Service with Dependency Injection
class UserService {
    public function __construct(
        private UserRepository $repository,
        private EmailService $emailService
    ) {}
    
    public function createUser(string $name, string $email): User {
        $user = new User(
            name: $name,
            email: $email,
            createdAt: new DateTime()
        );
        
        $this->repository->save($user);
        $this->emailService->sendWelcome($user);
        
        return $user;
    }
}

// Modern Error Handling
function processUser(int|string $id): User|false {
    try {
        return match(gettype($id)) {
            'integer' => $this->repository->findById($id),
            'string' => $this->repository->findByEmail($id),
            default => throw new InvalidArgumentException()
        };
    } catch (UserNotFoundException $e) {
        return false;
    }
}
```

