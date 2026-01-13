# Laravel Events, Listeners, Queues & Jobs Interview Questions

## 1. Events and Listeners

### Q1: Explain Laravel Events and Event Listeners

**Answer:**

```php
// Create Event
php artisan make:event OrderShipped

class OrderShipped
{
    use Dispatchable, InteractsWithSockets, SerializesModels;
    
    public function __construct(
        public Order $order
    ) {}
}

// Create Listener
php artisan make:listener SendShipmentNotification

class SendShipmentNotification
{
    public function handle(OrderShipped $event)
    {
        Mail::to($event->order->user->email)->send(
            new OrderShippedMail($event->order)
        );
    }
}

// Register in EventServiceProvider
protected $listen = [
    OrderShipped::class => [
        SendShipmentNotification::class,
        UpdateInventory::class,
        LogShipment::class,
    ],
];

// Dispatch Event
event(new OrderShipped($order));
OrderShipped::dispatch($order);

// Event Subscribers
class UserEventSubscriber
{
    public function handleUserLogin($event) {}
    
    public function handleUserLogout($event) {}
    
    public function subscribe($events)
    {
        $events->listen(
            UserLoggedIn::class,
            [UserEventSubscriber::class, 'handleUserLogin']
        );
        
        $events->listen(
            UserLoggedOut::class,
            [UserEventSubscriber::class, 'handleUserLogout']
        );
    }
}

// Register Subscriber
protected $subscribe = [
    UserEventSubscriber::class,
];
```

### Q2: Explain Queued Events and Listeners

**Answer:**

```php
// Queue Event Listener
class SendShipmentNotification implements ShouldQueue
{
    use Queueable;
    
    public $tries = 3;
    public $timeout = 120;
    public $backoff = [60, 120, 300];
    
    public function handle(OrderShipped $event)
    {
        Mail::to($event->order->user->email)->send(
            new OrderShippedMail($event->order)
        );
    }
    
    public function failed(OrderShipped $event, $exception)
    {
        // Handle failure
    }
}

// Queue Event Itself
class OrderShipped implements ShouldQueue
{
    use Dispatchable, InteractsWithSockets, SerializesModels;
    
    public $connection = 'redis';
    public $queue = 'emails';
    
    public function __construct(public Order $order) {}
}

// Dispatch to Specific Queue
OrderShipped::dispatch($order)->onQueue('high-priority');

// Delay Event
OrderShipped::dispatch($order)->delay(now()->addMinutes(10));
```

### Q3: Explain Event Broadcasting (WebSockets)

**Answer:**

```php
// Broadcast Event
class OrderShipped implements ShouldBroadcast
{
    use Dispatchable, InteractsWithSockets, SerializesModels;
    
    public function __construct(public Order $order) {}
    
    public function broadcastOn()
    {
        return new PrivateChannel('orders.' . $this->order->user_id);
        // Or
        return [
            new Channel('orders'),
            new PrivateChannel('user.' . $this->order->user_id),
        ];
    }
    
    public function broadcastWith()
    {
        return [
            'order_id' => $this->order->id,
            'status' => $this->order->status,
        ];
    }
    
    public function broadcastAs()
    {
        return 'order.shipped';
    }
}

// Presence Channels
class UserJoined implements ShouldBroadcast
{
    public function broadcastOn()
    {
        return new PresenceChannel('chat');
    }
}

// Frontend (JavaScript)
Echo.private(`orders.${userId}`)
    .listen('OrderShipped', (e) => {
        console.log(e.order);
    });

Echo.join('chat')
    .here((users) => {
        // Users currently in channel
    })
    .joining((user) => {
        // User joined
    })
    .leaving((user) => {
        // User left
    });
```

## 2. Queues and Jobs

### Q4: Explain Job Classes and Queue Configuration

**Answer:**

```php
// Create Job
php artisan make:job ProcessOrder

class ProcessOrder implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;
    
    public $tries = 3;
    public $timeout = 120;
    public $maxExceptions = 3;
    public $backoff = [60, 120, 300];
    
    public function __construct(
        public Order $order
    ) {}
    
    public function handle()
    {
        // Process order
        $this->order->process();
        
        // Chain jobs
        ProcessPayment::dispatch($this->order)
            ->chain([
                SendConfirmation::class,
                UpdateInventory::class,
            ]);
    }
    
    public function failed(Throwable $exception)
    {
        // Handle failure
        Log::error('Order processing failed', [
            'order_id' => $this->order->id,
            'error' => $exception->getMessage(),
        ]);
    }
    
    public function retryUntil()
    {
        return now()->addMinutes(10);
    }
}

// Dispatch Job
ProcessOrder::dispatch($order);
ProcessOrder::dispatch($order)->onQueue('high-priority');
ProcessOrder::dispatch($order)->delay(now()->addMinutes(5));
ProcessOrder::dispatch($order)->afterResponse();

// Queue Configuration
// config/queue.php
'connections' => [
    'database' => [
        'driver' => 'database',
        'table' => 'jobs',
        'queue' => 'default',
        'retry_after' => 90,
    ],
    
    'redis' => [
        'driver' => 'redis',
        'connection' => 'default',
        'queue' => env('REDIS_QUEUE', 'default'),
        'retry_after' => 90,
        'block_for' => null,
    ],
    
    'sqs' => [
        'driver' => 'sqs',
        'key' => env('AWS_ACCESS_KEY_ID'),
        'secret' => env('AWS_SECRET_ACCESS_KEY'),
        'prefix' => env('SQS_PREFIX', 'https://sqs.us-east-1.amazonaws.com/your-account-id'),
        'queue' => env('SQS_QUEUE', 'default'),
        'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    ],
],
```

### Q5: Explain Job Batching

**Answer:**

```php
use Illuminate\Bus\Batch;
use Illuminate\Support\Facades\Bus;
use Throwable;

// Create Batch
$batch = Bus::batch([
    new ProcessOrder($order1),
    new ProcessOrder($order2),
    new ProcessOrder($order3),
])->then(function (Batch $batch) {
    // All jobs completed successfully
    Mail::to('admin@example.com')->send(new BatchCompletedMail($batch));
})->catch(function (Batch $batch, Throwable $e) {
    // First batch job failure detected
    Log::error('Batch failed', ['error' => $e->getMessage()]);
})->finally(function (Batch $batch) {
    // Batch finished executing
    Log::info('Batch completed', ['id' => $batch->id]);
})->dispatch();

// Access Batch in Job
class ProcessOrder implements ShouldQueue
{
    public $batchId;
    
    public function handle()
    {
        $batch = Bus::findBatch($this->batchId);
        
        if ($batch->cancelled()) {
            return;
        }
        
        // Process order
        $this->order->process();
    }
}

// Cancel Batch
$batch->cancel();

// Check Batch Status
$batch = Bus::findBatch($batchId);
$batch->processedJobs();
$batch->totalJobs();
$batch->pendingJobs();
$batch->failedJobs();
$batch->finished();
$batch->cancelled();
```

### Q6: Explain Job Chaining and Job Middleware

**Answer:**

```php
// Job Chaining
ProcessOrder::withChain([
    new ProcessPayment($order),
    new SendConfirmation($order),
    new UpdateInventory($order),
])->dispatch();

// Conditional Chaining
ProcessOrder::dispatch($order)
    ->chain([
        new ProcessPayment($order),
    ])
    ->chainIf($order->requiresPayment, [
        new SendInvoice($order),
    ]);

// Job Middleware
class RateLimited
{
    public function handle($job, $next)
    {
        Redis::throttle('key')
            ->allow(10)
            ->every(60)
            ->then(function () use ($job, $next) {
                $next($job);
            }, function () {
                $job->release(10);
            });
    }
}

// Apply Middleware
class ProcessOrder implements ShouldQueue
{
    public function middleware()
    {
        return [new RateLimited];
    }
}

// Global Job Middleware (AppServiceProvider)
public function boot()
{
    Queue::createUsing(function ($connection, $queue, $payload) {
        return new Job(
            $connection, $queue, $payload
        )->onConnection('redis')->onQueue('high');
    });
}
```

### Q7: Explain Queue Workers and Supervisor

**Answer:**

```bash
# Start Queue Worker
php artisan queue:work

# Specific Connection/Queue
php artisan queue:work redis --queue=high,default

# Process Single Job
php artisan queue:work --once

# Stop After Processing Current Job
php artisan queue:work --stop-when-empty

# Maximum Jobs
php artisan queue:work --max-jobs=1000

# Maximum Time
php artisan queue:work --max-time=3600

# Supervisor Configuration
# /etc/supervisor/conf.d/laravel-worker.conf
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /path/to/artisan queue:work redis --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=www-data
numprocs=8
redirect_stderr=true
stdout_logfile=/path/to/storage/logs/worker.log
stopwaitsecs=3600
```

### Q8: Explain Failed Jobs and Retry Logic

**Answer:**

```php
// Failed Job Handling
class ProcessOrder implements ShouldQueue
{
    public $tries = 3;
    public $maxExceptions = 3;
    public $timeout = 120;
    
    public function handle()
    {
        // Job logic
    }
    
    public function failed(Throwable $exception)
    {
        // Handle permanent failure
        Log::error('Job failed permanently', [
            'order_id' => $this->order->id,
            'error' => $exception->getMessage(),
        ]);
        
        // Notify admin
        Mail::to('admin@example.com')->send(
            new JobFailedMail($this->order, $exception)
        );
    }
    
    public function retryUntil()
    {
        return now()->addMinutes(10);
    }
    
    public function backoff()
    {
        return [60, 120, 300];  // Wait 1min, 2min, 5min between retries
    }
}

// Retry Failed Jobs
php artisan queue:retry all
php artisan queue:retry 5
php artisan queue:retry 5 10 15

// Flush Failed Jobs
php artisan queue:flush

// View Failed Jobs
php artisan queue:failed

// Delete Failed Job
php artisan queue:forget 5

// Retry Failed Job in Code
use Illuminate\Support\Facades\Queue;

Queue::connection('redis')->retryJob($jobId);
```

