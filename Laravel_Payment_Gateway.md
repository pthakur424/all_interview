# Laravel Payment Gateway Integration Interview Questions

## 1. Payment Gateway Integration

### Q1: Explain Stripe Payment Integration

**Answer:**

```php
// Install: composer require stripe/stripe-php

// Configuration
// config/services.php
'stripe' => [
    'key' => env('STRIPE_KEY'),
    'secret' => env('STRIPE_SECRET'),
    'webhook_secret' => env('STRIPE_WEBHOOK_SECRET'),
],

// Service Class
class StripePaymentService
{
    protected $stripe;
    
    public function __construct()
    {
        \Stripe\Stripe::setApiKey(config('services.stripe.secret'));
        $this->stripe = new \Stripe\StripeClient(config('services.stripe.secret'));
    }
    
    public function createPaymentIntent($amount, $currency = 'usd', $metadata = [])
    {
        return $this->stripe->paymentIntents->create([
            'amount' => $amount * 100,  // Convert to cents
            'currency' => $currency,
            'metadata' => $metadata,
            'automatic_payment_methods' => [
                'enabled' => true,
            ],
        ]);
    }
    
    public function charge($amount, $paymentMethodId, $customerId = null)
    {
        $params = [
            'amount' => $amount * 100,
            'currency' => 'usd',
            'payment_method' => $paymentMethodId,
            'confirm' => true,
            'return_url' => route('payment.return'),
        ];
        
        if ($customerId) {
            $params['customer'] = $customerId;
        }
        
        return $this->stripe->paymentIntents->create($params);
    }
    
    public function createCustomer($email, $name = null)
    {
        return $this->stripe->customers->create([
            'email' => $email,
            'name' => $name,
        ]);
    }
    
    public function createSubscription($customerId, $priceId)
    {
        return $this->stripe->subscriptions->create([
            'customer' => $customerId,
            'items' => [['price' => $priceId]],
            'payment_behavior' => 'default_incomplete',
            'expand' => ['latest_invoice.payment_intent'],
        ]);
    }
    
    public function refund($paymentIntentId, $amount = null)
    {
        $params = ['payment_intent' => $paymentIntentId];
        if ($amount) {
            $params['amount'] = $amount * 100;
        }
        
        return $this->stripe->refunds->create($params);
    }
}

// Controller
class PaymentController extends Controller
{
    public function __construct(
        private StripePaymentService $paymentService
    ) {}
    
    public function createIntent(Request $request)
    {
        $request->validate([
            'amount' => 'required|numeric|min:1',
        ]);
        
        $intent = $this->paymentService->createPaymentIntent(
            $request->amount,
            'usd',
            ['order_id' => $request->order_id]
        );
        
        return response()->json([
            'client_secret' => $intent->client_secret,
        ]);
    }
    
    public function processPayment(Request $request)
    {
        $request->validate([
            'payment_method_id' => 'required',
            'amount' => 'required|numeric',
        ]);
        
        try {
            $payment = $this->paymentService->charge(
                $request->amount,
                $request->payment_method_id,
                auth()->user()->stripe_customer_id
            );
            
            if ($payment->status === 'succeeded') {
                // Update order status
                Order::find($request->order_id)->update([
                    'payment_status' => 'paid',
                    'stripe_payment_intent_id' => $payment->id,
                ]);
                
                return response()->json(['success' => true]);
            }
        } catch (\Stripe\Exception\CardException $e) {
            return response()->json([
                'error' => $e->getError()->message,
            ], 400);
        }
    }
}
```

### Q2: Explain Stripe Webhook Handling

**Answer:**

```php
// Webhook Controller
class StripeWebhookController extends Controller
{
    public function handle(Request $request)
    {
        $payload = $request->getContent();
        $sigHeader = $request->header('Stripe-Signature');
        $endpointSecret = config('services.stripe.webhook_secret');
        
        try {
            $event = \Stripe\Webhook::constructEvent(
                $payload,
                $sigHeader,
                $endpointSecret
            );
        } catch (\Stripe\Exception\SignatureVerificationException $e) {
            return response()->json(['error' => 'Invalid signature'], 400);
        }
        
        // Handle event
        switch ($event->type) {
            case 'payment_intent.succeeded':
                $this->handlePaymentSucceeded($event->data->object);
                break;
                
            case 'payment_intent.payment_failed':
                $this->handlePaymentFailed($event->data->object);
                break;
                
            case 'customer.subscription.created':
                $this->handleSubscriptionCreated($event->data->object);
                break;
                
            case 'customer.subscription.updated':
                $this->handleSubscriptionUpdated($event->data->object);
                break;
                
            case 'customer.subscription.deleted':
                $this->handleSubscriptionDeleted($event->data->object);
                break;
                
            case 'invoice.payment_succeeded':
                $this->handleInvoicePaymentSucceeded($event->data->object);
                break;
                
            case 'invoice.payment_failed':
                $this->handleInvoicePaymentFailed($event->data->object);
                break;
        }
        
        return response()->json(['received' => true]);
    }
    
    protected function handlePaymentSucceeded($paymentIntent)
    {
        $order = Order::where('stripe_payment_intent_id', $paymentIntent->id)->first();
        
        if ($order) {
            $order->update(['payment_status' => 'paid']);
            event(new PaymentSucceeded($order));
        }
    }
    
    protected function handlePaymentFailed($paymentIntent)
    {
        $order = Order::where('stripe_payment_intent_id', $paymentIntent->id)->first();
        
        if ($order) {
            $order->update(['payment_status' => 'failed']);
            event(new PaymentFailed($order));
        }
    }
    
    protected function handleSubscriptionCreated($subscription)
    {
        $user = User::where('stripe_customer_id', $subscription->customer)->first();
        
        if ($user) {
            $user->subscriptions()->create([
                'stripe_subscription_id' => $subscription->id,
                'stripe_price_id' => $subscription->items->data[0]->price->id,
                'status' => $subscription->status,
                'current_period_start' => now()->setTimestamp($subscription->current_period_start),
                'current_period_end' => now()->setTimestamp($subscription->current_period_end),
            ]);
        }
    }
}

// Route (CSRF excluded)
Route::post('/stripe/webhook', [StripeWebhookController::class, 'handle'])
    ->middleware('web')
    ->withoutMiddleware([\App\Http\Middleware\VerifyCsrfToken::class]);
```

### Q3: Explain PayPal Integration

**Answer:**

```php
// Install: composer require paypal/rest-api-sdk-php

// Service Class
class PayPalPaymentService
{
    protected $apiContext;
    
    public function __construct()
    {
        $this->apiContext = new \PayPal\Rest\ApiContext(
            new \PayPal\Auth\OAuthTokenCredential(
                config('services.paypal.client_id'),
                config('services.paypal.secret')
            )
        );
        
        $this->apiContext->setConfig([
            'mode' => config('services.paypal.mode', 'sandbox'),
        ]);
    }
    
    public function createPayment($amount, $currency = 'USD', $returnUrl, $cancelUrl)
    {
        $payer = new \PayPal\Api\Payer();
        $payer->setPaymentMethod('paypal');
        
        $amountObj = new \PayPal\Api\Amount();
        $amountObj->setTotal($amount);
        $amountObj->setCurrency($currency);
        
        $transaction = new \PayPal\Api\Transaction();
        $transaction->setAmount($amountObj);
        $transaction->setDescription('Order Payment');
        
        $redirectUrls = new \PayPal\Api\RedirectUrls();
        $redirectUrls->setReturnUrl($returnUrl)
                    ->setCancelUrl($cancelUrl);
        
        $payment = new \PayPal\Api\Payment();
        $payment->setIntent('sale')
                ->setPayer($payer)
                ->setTransactions([$transaction])
                ->setRedirectUrls($redirectUrls);
        
        try {
            $payment->create($this->apiContext);
            return $payment;
        } catch (\PayPal\Exception\PayPalConnectionException $e) {
            throw new \Exception($e->getData());
        }
    }
    
    public function executePayment($paymentId, $payerId)
    {
        $payment = \PayPal\Api\Payment::get($paymentId, $this->apiContext);
        
        $execution = new \PayPal\Api\PaymentExecution();
        $execution->setPayerId($payerId);
        
        try {
            $result = $payment->execute($execution, $this->apiContext);
            return $result;
        } catch (\PayPal\Exception\PayPalConnectionException $e) {
            throw new \Exception($e->getData());
        }
    }
}

// Controller
class PayPalController extends Controller
{
    public function createPayment(Request $request)
    {
        $payment = app(PayPalPaymentService::class)->createPayment(
            $request->amount,
            'USD',
            route('paypal.success'),
            route('paypal.cancel')
        );
        
        // Store payment ID in session
        session(['paypal_payment_id' => $payment->getId()]);
        session(['order_id' => $request->order_id]);
        
        foreach ($payment->getLinks() as $link) {
            if ($link->getRel() == 'approval_url') {
                return redirect($link->getHref());
            }
        }
    }
    
    public function success(Request $request)
    {
        $paymentId = session('paypal_payment_id');
        $payerId = $request->get('PayerID');
        
        if (!$paymentId || !$payerId) {
            return redirect()->route('payment.failed');
        }
        
        try {
            $payment = app(PayPalPaymentService::class)->executePayment($paymentId, $payerId);
            
            if ($payment->getState() == 'approved') {
                $order = Order::find(session('order_id'));
                $order->update([
                    'payment_status' => 'paid',
                    'paypal_payment_id' => $paymentId,
                ]);
                
                session()->forget(['paypal_payment_id', 'order_id']);
                
                return redirect()->route('order.success', $order);
            }
        } catch (\Exception $e) {
            return redirect()->route('payment.failed');
        }
    }
}
```

### Q4: Explain Payment Gateway Abstraction (Multiple Gateways)

**Answer:**

```php
// Payment Gateway Interface
interface PaymentGatewayInterface
{
    public function charge(float $amount, array $options = []): PaymentResult;
    public function refund(string $transactionId, ?float $amount = null): RefundResult;
    public function createCustomer(array $data): Customer;
    public function createSubscription(string $customerId, string $planId): Subscription;
}

// Stripe Implementation
class StripeGateway implements PaymentGatewayInterface
{
    public function charge(float $amount, array $options = []): PaymentResult
    {
        // Stripe charge logic
    }
    
    public function refund(string $transactionId, ?float $amount = null): RefundResult
    {
        // Stripe refund logic
    }
    
    // ... other methods
}

// PayPal Implementation
class PayPalGateway implements PaymentGatewayInterface
{
    public function charge(float $amount, array $options = []): PaymentResult
    {
        // PayPal charge logic
    }
    
    // ... other methods
}

// Payment Service (Facade)
class PaymentService
{
    protected $gateway;
    
    public function __construct(PaymentGatewayInterface $gateway)
    {
        $this->gateway = $gateway;
    }
    
    public function processPayment(Order $order)
    {
        return $this->gateway->charge(
            $order->total,
            [
                'order_id' => $order->id,
                'customer_id' => $order->user_id,
            ]
        );
    }
    
    public function processRefund(Order $order, ?float $amount = null)
    {
        return $this->gateway->refund(
            $order->transaction_id,
            $amount
        );
    }
}

// Service Provider Binding
class PaymentServiceProvider extends ServiceProvider
{
    public function register()
    {
        $this->app->bind(PaymentGatewayInterface::class, function ($app) {
            $gateway = config('payment.default_gateway', 'stripe');
            
            return match($gateway) {
                'stripe' => new StripeGateway(),
                'paypal' => new PayPalGateway(),
                default => throw new \Exception('Invalid payment gateway'),
            };
        });
    }
}

// Usage in Controller
class OrderController extends Controller
{
    public function __construct(
        private PaymentService $paymentService
    ) {}
    
    public function processPayment(Order $order)
    {
        $result = $this->paymentService->processPayment($order);
        
        if ($result->success) {
            $order->update(['payment_status' => 'paid']);
        }
    }
}
```

### Q5: Explain Payment Security Best Practices

**Answer:**

```php
// 1. Never Store Credit Card Data
// ❌ Bad
$order->card_number = $request->card_number;
$order->cvv = $request->cvv;

// ✅ Good - Use Payment Gateway Tokens
$order->payment_method_id = $request->payment_method_id;

// 2. Validate on Server Side
class PaymentRequest extends FormRequest
{
    public function rules()
    {
        return [
            'amount' => 'required|numeric|min:0.01|max:10000',
            'currency' => 'required|in:USD,EUR,GBP',
            'payment_method_id' => 'required|string',
        ];
    }
}

// 3. Use HTTPS Only
// In .env
APP_URL=https://example.com

// In middleware
if (!app()->environment('local') && !request()->secure()) {
    return redirect()->secure(request()->getRequestUri());
}

// 4. Webhook Signature Verification
public function handleWebhook(Request $request)
{
    $signature = $request->header('X-Webhook-Signature');
    $payload = $request->getContent();
    
    $expectedSignature = hash_hmac('sha256', $payload, config('payment.webhook_secret'));
    
    if (!hash_equals($expectedSignature, $signature)) {
        abort(401, 'Invalid signature');
    }
    
    // Process webhook
}

// 5. Idempotency Keys
class PaymentController extends Controller
{
    public function charge(Request $request)
    {
        $idempotencyKey = $request->header('Idempotency-Key');
        
        if ($idempotencyKey) {
            $existingPayment = Payment::where('idempotency_key', $idempotencyKey)->first();
            
            if ($existingPayment) {
                return response()->json($existingPayment);
            }
        }
        
        $payment = $this->processPayment($request);
        
        if ($idempotencyKey) {
            $payment->idempotency_key = $idempotencyKey;
            $payment->save();
        }
        
        return response()->json($payment);
    }
}

// 6. Rate Limiting
Route::middleware(['throttle:10,1'])->group(function () {
    Route::post('/payment/charge', [PaymentController::class, 'charge']);
});

// 7. Logging (Without Sensitive Data)
Log::info('Payment processed', [
    'order_id' => $order->id,
    'amount' => $order->total,
    'status' => $payment->status,
    // Never log: card numbers, CVV, full payment tokens
]);
```

