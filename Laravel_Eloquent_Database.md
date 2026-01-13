# Laravel Eloquent ORM & Database Interview Questions

## 1. Eloquent ORM Advanced

### Q1: Explain Eloquent Relationships: All Types with Examples

**Answer:**

```php
// One-to-One
class User extends Model
{
    public function profile()
    {
        return $this->hasOne(Profile::class);
    }
}

class Profile extends Model
{
    public function user()
    {
        return $this->belongsTo(User::class);
    }
}

// One-to-Many
class User extends Model
{
    public function posts()
    {
        return $this->hasMany(Post::class);
    }
}

class Post extends Model
{
    public function user()
    {
        return $this->belongsTo(User::class);
    }
}

// Many-to-Many
class User extends Model
{
    public function roles()
    {
        return $this->belongsToMany(Role::class)
                    ->withPivot('created_at', 'expires_at')
                    ->withTimestamps();
    }
}

class Role extends Model
{
    public function users()
    {
        return $this->belongsToMany(User::class);
    }
}

// Has-Many-Through
class Country extends Model
{
    public function posts()
    {
        return $this->hasManyThrough(Post::class, User::class);
    }
}

// Polymorphic Relations
class Post extends Model
{
    public function comments()
    {
        return $this->morphMany(Comment::class, 'commentable');
    }
}

class Video extends Model
{
    public function comments()
    {
        return $this->morphMany(Comment::class, 'commentable');
    }
}

class Comment extends Model
{
    public function commentable()
    {
        return $this->morphTo();
    }
}

// Many-to-Many Polymorphic
class Post extends Model
{
    public function tags()
    {
        return $this->morphToMany(Tag::class, 'taggable');
    }
}

class Tag extends Model
{
    public function posts()
    {
        return $this->morphedByMany(Post::class, 'taggable');
    }
}
```

### Q2: Explain Eager Loading, Lazy Loading, and N+1 Problem

**Answer:**

```php
// N+1 Problem (Bad)
$users = User::all();
foreach ($users as $user) {
    echo $user->profile->name;  // N+1 queries
}

// Eager Loading (Good)
$users = User::with('profile')->get();
foreach ($users as $user) {
    echo $user->profile->name;  // Only 2 queries total
}

// Eager Load Multiple
$users = User::with(['profile', 'posts', 'roles'])->get();

// Nested Eager Loading
$users = User::with('posts.comments')->get();

// Lazy Eager Loading
$users = User::all();
$users->load('profile');

// Conditional Eager Loading
$users = User::with(['profile' => function ($query) {
    $query->where('active', true);
}])->get();

// Eager Loading with Constraints
$users = User::with(['posts' => function ($query) {
    $query->where('published', true)->latest();
}])->get();

// Eager Loading Count
$users = User::withCount('posts')->get();
foreach ($users as $user) {
    echo $user->posts_count;
}

// Eager Loading with Conditions
$users = User::withCount(['posts' => function ($query) {
    $query->where('published', true);
}])->get();
```

### Q3: Explain Eloquent Query Scopes: Global and Local

**Answer:**

```php
// Local Scope
class User extends Model
{
    public function scopeActive($query)
    {
        return $query->where('active', true);
    }
    
    public function scopeOfType($query, $type)
    {
        return $query->where('type', $type);
    }
    
    public function scopePopular($query, $minPosts = 10)
    {
        return $query->has('posts', '>=', $minPosts);
    }
}

// Usage
$activeUsers = User::active()->get();
$adminUsers = User::ofType('admin')->get();
$popularUsers = User::popular(20)->get();

// Dynamic Scope
class User extends Model
{
    public function scopeWhereRole($query, $role)
    {
        return $query->where('role', $role);
    }
}

// Global Scope
class ActiveScope implements Scope
{
    public function apply(Builder $builder, Model $model)
    {
        $builder->where('active', true);
    }
}

class User extends Model
{
    protected static function booted()
    {
        static::addGlobalScope(new ActiveScope);
    }
}

// Anonymous Global Scope
protected static function booted()
{
    static::addGlobalScope('active', function (Builder $builder) {
        $builder->where('active', true);
    });
}

// Remove Global Scope
User::withoutGlobalScope(ActiveScope::class)->get();
User::withoutGlobalScopes()->get();
```

### Q4: Explain Eloquent Accessors, Mutators, and Attribute Casting

**Answer:**

```php
// Accessors
class User extends Model
{
    public function getFullNameAttribute()
    {
        return "{$this->first_name} {$this->last_name}";
    }
    
    public function getIsAdminAttribute()
    {
        return $this->role === 'admin';
    }
}

// Usage
$user = User::find(1);
echo $user->full_name;  // Accessor
echo $user->is_admin;   // Boolean accessor

// Mutators
class User extends Model
{
    public function setEmailAttribute($value)
    {
        $this->attributes['email'] = strtolower($value);
    }
    
    public function setPasswordAttribute($value)
    {
        $this->attributes['password'] = Hash::make($value);
    }
}

// Attribute Casting
class User extends Model
{
    protected $casts = [
        'email_verified_at' => 'datetime',
        'is_active' => 'boolean',
        'settings' => 'array',
        'metadata' => 'object',
        'price' => 'decimal:2',
        'created_at' => 'datetime:Y-m-d',
    ];
}

// Custom Casts
class JsonCast implements CastsAttributes
{
    public function get($model, $key, $value, $attributes)
    {
        return json_decode($value, true);
    }
    
    public function set($model, $key, $value, $attributes)
    {
        return json_encode($value);
    }
}

// Usage
protected $casts = [
    'options' => JsonCast::class,
];

// Date Casting
protected $dates = ['deleted_at', 'published_at'];
```

### Q5: Explain Eloquent Events and Observers

**Answer:**

```php
// Model Events
class User extends Model
{
    protected static function booted()
    {
        static::creating(function ($user) {
            $user->uuid = Str::uuid();
        });
        
        static::created(function ($user) {
            Mail::to($user->email)->send(new WelcomeMail($user));
        });
        
        static::updating(function ($user) {
            $user->updated_by = auth()->id();
        });
        
        static::deleting(function ($user) {
            if ($user->is_admin) {
                return false;  // Prevent deletion
            }
        });
    }
}

// Available Events
// retrieved, creating, created, updating, updated
// saving, saved, deleting, deleted, restoring, restored

// Observers
class UserObserver
{
    public function creating(User $user)
    {
        $user->uuid = Str::uuid();
    }
    
    public function created(User $user)
    {
        event(new UserRegistered($user));
    }
    
    public function updating(User $user)
    {
        if ($user->isDirty('email')) {
            $user->email_verified_at = null;
        }
    }
    
    public function deleted(User $user)
    {
        $user->posts()->delete();
    }
}

// Register Observer
User::observe(UserObserver::class);

// Or in AppServiceProvider
public function boot()
{
    User::observe(UserObserver::class);
}
```

### Q6: Explain Database Migrations: Advanced Techniques

**Answer:**

```php
// Basic Migration
Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email')->unique();
    $table->timestamp('email_verified_at')->nullable();
    $table->string('password');
    $table->rememberToken();
    $table->timestamps();
});

// Advanced Column Types
Schema::create('products', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->text('description')->nullable();
    $table->decimal('price', 10, 2);
    $table->integer('stock')->default(0);
    $table->boolean('is_active')->default(true);
    $table->json('metadata')->nullable();
    $table->enum('status', ['draft', 'published', 'archived']);
    $table->date('published_at')->nullable();
    $table->time('start_time')->nullable();
    $table->dateTime('expires_at')->nullable();
    $table->year('year');
    $table->binary('image_data');
    $table->uuid('external_id');
    $table->ipAddress('last_login_ip');
    $table->macAddress('device_mac');
    $table->geometry('location');
    $table->point('coordinates');
    $table->lineString('route');
    $table->polygon('area');
    $table->multiPoint('points');
    $table->timestamps();
    $table->softDeletes();
});

// Indexes
Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('email')->unique();
    $table->index('created_at');
    $table->index(['status', 'created_at']);
    $table->fullText(['title', 'body']);
    $table->spatialIndex('location');
});

// Foreign Keys
Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->foreignId('category_id')->nullable()->constrained()->nullOnDelete();
    $table->string('title');
    $table->text('body');
    $table->timestamps();
    
    // Or explicit
    $table->foreign('user_id')
          ->references('id')
          ->on('users')
          ->onDelete('cascade')
          ->onUpdate('restrict');
});

// Modifying Tables
Schema::table('users', function (Blueprint $table) {
    $table->string('phone')->after('email');
    $table->renameColumn('name', 'full_name');
    $table->dropColumn('old_column');
    $table->dropIndex(['email']);
    $table->dropForeign(['user_id']);
});

// Raw SQL in Migrations
DB::statement('ALTER TABLE users ADD FULLTEXT INDEX fulltext_index (name, email)');
```

### Q7: Explain Database Seeders and Factories

**Answer:**

```php
// Factory Definition
class UserFactory extends Factory
{
    protected $model = User::class;
    
    public function definition()
    {
        return [
            'name' => $this->faker->name(),
            'email' => $this->faker->unique()->safeEmail(),
            'email_verified_at' => now(),
            'password' => Hash::make('password'),
            'remember_token' => Str::random(10),
        ];
    }
    
    public function admin()
    {
        return $this->state(fn (array $attributes) => [
            'role' => 'admin',
        ]);
    }
    
    public function inactive()
    {
        return $this->state(fn (array $attributes) => [
            'is_active' => false,
        ]);
    }
}

// Usage
User::factory()->create();
User::factory()->count(10)->create();
User::factory()->admin()->create();
User::factory()->count(5)->inactive()->create();

// Seeder
class DatabaseSeeder extends Seeder
{
    public function run()
    {
        // Create admin user
        User::factory()->admin()->create([
            'name' => 'Admin User',
            'email' => 'admin@example.com',
        ]);
        
        // Create regular users
        User::factory()->count(50)->create();
        
        // Create users with posts
        User::factory()
            ->count(10)
            ->has(Post::factory()->count(3))
            ->create();
        
        // Using relationships
        User::factory()
            ->hasPosts(5)
            ->hasRoles(2)
            ->create();
    }
}

// Call Other Seeders
public function run()
{
    $this->call([
        UserSeeder::class,
        PostSeeder::class,
        CategorySeeder::class,
    ]);
}
```

### Q8: Explain Query Builder vs Eloquent: When to Use Each

**Answer:**

```php
// Query Builder - Faster, Less Memory
DB::table('users')
    ->where('active', 1)
    ->where('age', '>', 18)
    ->orderBy('created_at', 'desc')
    ->get();

// Eloquent - More Features, Relationships
User::where('active', 1)
    ->where('age', '>', 18)
    ->orderBy('created_at', 'desc')
    ->get();

// When to Use Query Builder:
// 1. Complex joins
DB::table('users')
    ->join('orders', 'users.id', '=', 'orders.user_id')
    ->join('products', 'orders.product_id', '=', 'products.id')
    ->select('users.*', 'orders.total', 'products.name')
    ->get();

// 2. Raw queries
DB::table('users')
    ->selectRaw('count(*) as user_count, status')
    ->whereRaw('DATE(created_at) = ?', [now()->toDateString()])
    ->groupBy('status')
    ->get();

// 3. Performance-critical operations
DB::table('users')->insert([
    ['name' => 'John', 'email' => 'john@example.com'],
    ['name' => 'Jane', 'email' => 'jane@example.com'],
]);

// When to Use Eloquent:
// 1. Relationships
User::with('posts.comments')->get();

// 2. Model events
User::create(['name' => 'John']);  // Triggers events

// 3. Accessors/Mutators
$user->full_name;  // Uses accessor

// 4. Scopes
User::active()->popular()->get();

// Combining Both
$users = DB::table('users')
    ->select('users.*')
    ->join('profiles', 'users.id', '=', 'profiles.user_id')
    ->where('profiles.active', true)
    ->get()
    ->map(fn($user) => User::make((array) $user));
```

