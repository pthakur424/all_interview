# Laravel Interview Questions for 10+ Years Experience

## 1. Laravel Fundamentals

### Q1: Explain Laravel Service Container and Dependency Injection

**Answer:**

```php
// Service Container - IoC Container
// Automatically resolves dependencies

// Binding in Service Provider
class AppServiceProvider extends ServiceProvider
{
    public function register()
    {
        // Simple binding
        $this->app->bind(PaymentGateway::class, function ($app) {
            return new StripePaymentGateway($app['config']['stripe.key']);
        });
        
        // Singleton binding
        $this->app->singleton(CacheManager::class, function ($app) {
            return new CacheManager($app['config']['cache']);
        });
        
        // Interface binding
        $this->app->bind(
            PaymentGatewayInterface::class,
            StripePaymentGateway::class
        );
        
        // Contextual binding
        $this->app->when(OrderController::class)
                  ->needs(PaymentGatewayInterface::class)
                  ->give(StripePaymentGateway::class);
    }
}

// Dependency Injection in Controller
class OrderController extends Controller
{
    public function __construct(
        private PaymentGatewayInterface $paymentGateway,
        private OrderService $orderService
    ) {}
    
    public function store(Request $request)
    {
        $order = $this->orderService->create($request->all());
        $this->paymentGateway->charge($order);
    }
}

// Manual resolution
$paymentGateway = app(PaymentGatewayInterface::class);
$paymentGateway = resolve(PaymentGatewayInterface::class);
```

### Q2: Explain Service Providers and Their Lifecycle

**Answer:**

```php
// Service Provider Structure
class CustomServiceProvider extends ServiceProvider
{
    protected $defer = false;  // Deferred loading
    
    public function register()
    {
        // Register bindings in container
        // Called first, before boot
        $this->app->singleton(CustomService::class, function ($app) {
            return new CustomService();
        });
    }
    
    public function boot()
    {
        // Called after all providers are registered
        // Can access other services here
        $this->loadRoutesFrom(__DIR__.'/routes.php');
        $this->loadMigrationsFrom(__DIR__.'/migrations');
        $this->loadViewsFrom(__DIR__.'/views', 'custom');
        
        // Register middleware
        $this->app['router']->middleware('custom', CustomMiddleware::class);
        
        // Register event listeners
        Event::listen(UserRegistered::class, SendWelcomeEmail::class);
    }
}

// Deferred Service Providers
class DeferredServiceProvider extends ServiceProvider
{
    protected $defer = true;
    
    // Only register when needed
    public function provides()
    {
        return [CustomService::class];
    }
}
```

### Q3: Explain Laravel Routing: Route Model Binding, Route Groups, Route Caching

**Answer:**

```php
// Basic Routing
Route::get('/users', [UserController::class, 'index']);
Route::post('/users', [UserController::class, 'store']);
Route::put('/users/{user}', [UserController::class, 'update']);
Route::delete('/users/{user}', [UserController::class, 'destroy']);

// Route Model Binding
Route::get('/users/{user}', function (User $user) {
    return $user;  // Automatically resolves User model
});

// Custom Route Model Binding
Route::bind('user', function ($value) {
    return User::where('slug', $value)->firstOrFail();
});

// In RouteServiceProvider
public function boot()
{
    Route::model('user', User::class);
    
    // Custom resolution
    Route::bind('user', function ($value) {
        return User::where('email', $value)->firstOrFail();
    });
}

// Route Groups
Route::middleware(['auth', 'verified'])->group(function () {
    Route::get('/dashboard', [DashboardController::class, 'index']);
    Route::resource('orders', OrderController::class);
});

Route::prefix('api/v1')->group(function () {
    Route::get('/users', [UserController::class, 'index']);
});

Route::domain('{account}.example.com')->group(function () {
    Route::get('/dashboard', function ($account) {
        return $account;
    });
});

// Route Caching
php artisan route:cache  // Cache routes
php artisan route:clear   // Clear cache
```

### Q4: Explain Middleware: Types, Custom Middleware, Middleware Groups

**Answer:**

```php
// Create Middleware
php artisan make:middleware CheckAge

class CheckAge
{
    public function handle(Request $request, Closure $next, $minAge = 18)
    {
        if ($request->age < $minAge) {
            return redirect('home');
        }
        
        return $next($request);
    }
}

// Register Middleware
// In app/Http/Kernel.php
protected $middlewareGroups = [
    'web' => [
        \App\Http\Middleware\EncryptCookies::class,
        \App\Http\Middleware\VerifyCsrfToken::class,
        // ...
    ],
    
    'api' => [
        'throttle:api',
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
    ],
];

protected $routeMiddleware = [
    'auth' => \App\Http\Middleware\Authenticate::class,
    'check.age' => \App\Http\Middleware\CheckAge::class,
];

// Apply Middleware
Route::middleware(['auth', 'check.age:21'])->group(function () {
    // Routes
});

// Middleware Parameters
public function handle(Request $request, Closure $next, $role)
{
    if (!$request->user()->hasRole($role)) {
        abort(403);
    }
    return $next($request);
}

// Terminable Middleware
class LogRequest
{
    public function handle(Request $request, Closure $next)
    {
        return $next($request);
    }
    
    public function terminate($request, $response)
    {
        Log::info('Request completed', [
            'url' => $request->url(),
            'status' => $response->status()
        ]);
    }
}
```

### Q5: Explain Request and Response Handling

**Answer:**

```php
// Form Request Validation
class StoreUserRequest extends FormRequest
{
    public function authorize()
    {
        return true;  // Authorization logic
    }
    
    public function rules()
    {
        return [
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:8|confirmed',
        ];
    }
    
    public function messages()
    {
        return [
            'email.unique' => 'This email is already taken.',
        ];
    }
    
    protected function prepareForValidation()
    {
        $this->merge([
            'email' => strtolower($this->email),
        ]);
    }
}

// Controller
public function store(StoreUserRequest $request)
{
    // Request is already validated
    $user = User::create($request->validated());
}

// Response Types
return response('Hello World', 200)
    ->header('Content-Type', 'text/plain');

return response()->json(['name' => 'John'], 200);

return redirect()->route('users.index')
    ->with('success', 'User created!');

return redirect()->back()->withInput();

// File Download
return response()->download($pathToFile);
return response()->download($pathToFile, $name, $headers);

// Streaming
return response()->streamDownload(function () {
    echo 'Streaming content';
}, 'filename.txt');
```

### Q6: Explain Laravel Collections: Methods, Macros, Custom Collections

**Answer:**

```php
// Collection Methods
$users = collect([
    ['name' => 'John', 'age' => 30],
    ['name' => 'Jane', 'age' => 25],
    ['name' => 'Bob', 'age' => 35],
]);

// Filtering
$adults = $users->filter(fn($user) => $user['age'] >= 18);

// Mapping
$names = $users->map(fn($user) => $user['name']);

// Chunking
$chunks = $users->chunk(2);

// Grouping
$grouped = $users->groupBy('age');

// Sorting
$sorted = $users->sortBy('age');

// Reducing
$totalAge = $users->reduce(fn($carry, $user) => $carry + $user['age'], 0);

// Plucking
$names = $users->pluck('name');

// Key By
$keyed = $users->keyBy('name');

// Custom Collection Macros
Collection::macro('toUpper', function () {
    return $this->map(fn($item) => strtoupper($item));
});

// Usage
$collection = collect(['hello', 'world']);
$collection->toUpper();  // ['HELLO', 'WORLD']

// Custom Collection Class
class UserCollection extends Collection
{
    public function active()
    {
        return $this->filter(fn($user) => $user->is_active);
    }
    
    public function byRole($role)
    {
        return $this->filter(fn($user) => $user->role === $role);
    }
}

// In Model
class User extends Model
{
    public function newCollection(array $models = [])
    {
        return new UserCollection($models);
    }
}
```

### Q7: Explain Laravel Facades vs Helper Functions

**Answer:**

```php
// Facades
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;

Cache::put('key', 'value', 3600);
$value = Cache::get('key');

DB::table('users')->where('active', 1)->get();

Log::info('User logged in', ['user_id' => 1]);

// Helper Functions (Recommended)
cache(['key' => 'value'], 3600);
$value = cache('key');

$users = DB::table('users')->where('active', 1)->get();

logger('User logged in', ['user_id' => 1]);

// Facade Real-Time Instance
use Illuminate\Support\Facades\Cache;

$cache = Cache::getFacadeRoot();
$cache->put('key', 'value', 3600);

// Custom Facade
class Payment extends Facade
{
    protected static function getFacadeAccessor()
    {
        return 'payment';
    }
}

// Usage
Payment::charge($amount);
```

### Q8: Explain Laravel Configuration and Environment

**Answer:**

```php
// Environment Configuration
// .env file
APP_NAME=Laravel
APP_ENV=local
APP_DEBUG=true
DB_CONNECTION=mysql
DB_HOST=127.0.0.1

// Accessing Config
config('app.name');
config('database.connections.mysql.host');

// Setting Config
config(['app.timezone' => 'America/New_York']);

// Environment Variables
env('APP_DEBUG', false);  // Second param is default

// Config Files
// config/app.php
return [
    'name' => env('APP_NAME', 'Laravel'),
    'env' => env('APP_ENV', 'production'),
    'debug' => env('APP_DEBUG', false),
];

// Cache Configuration
php artisan config:cache
php artisan config:clear

// Environment Detection
App::environment();
App::environment('local');
App::environment(['local', 'staging']);

// Service Provider Configuration
public function boot()
{
    config(['custom.key' => 'value']);
}
```

## 2. Advanced Laravel Concepts

### Q9: Explain Laravel Package Development

**Answer:**

```php
// Package Structure
packages/vendor/package-name/
├── src/
│   ├── PackageServiceProvider.php
│   ├── Facades/
│   ├── Models/
│   └── Controllers/
├── routes/
├── resources/
├── config/
└── composer.json

// Service Provider
class PackageServiceProvider extends ServiceProvider
{
    public function register()
    {
        $this->mergeConfigFrom(
            __DIR__.'/../config/package.php', 'package'
        );
        
        $this->app->singleton(PackageService::class, function ($app) {
            return new PackageService();
        });
    }
    
    public function boot()
    {
        $this->loadRoutesFrom(__DIR__.'/../routes/web.php');
        $this->loadMigrationsFrom(__DIR__.'/../database/migrations');
        $this->loadViewsFrom(__DIR__.'/../resources/views', 'package');
        
        $this->publishes([
            __DIR__.'/../config/package.php' => config_path('package.php'),
        ], 'config');
    }
}

// Composer.json
{
    "name": "vendor/package",
    "autoload": {
        "psr-4": {
            "Vendor\\Package\\": "src/"
        }
    },
    "extra": {
        "laravel": {
            "providers": [
                "Vendor\\Package\\PackageServiceProvider"
            ]
        }
    }
}
```

### Q10: Explain Laravel Multi-tenancy

**Answer:

```php
// Tenant Identification Middleware
class IdentifyTenant
{
    public function handle(Request $request, Closure $next)
    {
        $tenant = $this->identifyTenant($request);
        
        if (!$tenant) {
            abort(404);
        }
        
        app()->instance('tenant', $tenant);
        $this->setTenantDatabase($tenant);
        
        return $next($request);
    }
    
    protected function identifyTenant($request)
    {
        // By subdomain
        $subdomain = explode('.', $request->getHost())[0];
        return Tenant::where('subdomain', $subdomain)->first();
        
        // By domain
        return Tenant::where('domain', $request->getHost())->first();
        
        // By header
        return Tenant::find($request->header('X-Tenant-ID'));
    }
    
    protected function setTenantDatabase($tenant)
    {
        config(['database.connections.tenant.database' => $tenant->database]);
        DB::purge('tenant');
        DB::setDefaultConnection('tenant');
    }
}

// Tenant Model
class Tenant extends Model
{
    protected $connection = 'landlord';
    
    public function users()
    {
        return $this->hasMany(User::class);
    }
}

// Dynamic Database Connection
DB::connection('tenant')->table('users')->get();
```

