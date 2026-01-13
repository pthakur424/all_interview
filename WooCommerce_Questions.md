# WooCommerce Interview Questions for 10+ Years Experience

## 1. WooCommerce Fundamentals

### Q1: Explain WooCommerce Hooks: Actions and Filters

**Answer:**

```php
// WooCommerce Action Hooks
// Product hooks
add_action('woocommerce_before_single_product', 'custom_before_product');
add_action('woocommerce_after_single_product', 'custom_after_product');
add_action('woocommerce_before_single_product_summary', 'custom_before_summary');
add_action('woocommerce_single_product_summary', 'custom_in_summary', 5);
add_action('woocommerce_after_single_product_summary', 'custom_after_summary');

// Cart hooks
add_action('woocommerce_add_to_cart', 'custom_add_to_cart', 10, 6);
add_action('woocommerce_cart_item_removed', 'custom_item_removed', 10, 2);
add_action('woocommerce_cart_emptied', 'custom_cart_emptied');

// Checkout hooks
add_action('woocommerce_before_checkout_form', 'custom_before_checkout');
add_action('woocommerce_checkout_process', 'custom_checkout_validation');
add_action('woocommerce_checkout_order_processed', 'custom_order_processed', 10, 3);
add_action('woocommerce_thankyou', 'custom_thankyou', 10, 1);

// Order hooks
add_action('woocommerce_new_order', 'custom_new_order', 10, 1);
add_action('woocommerce_order_status_changed', 'custom_status_changed', 10, 4);
add_action('woocommerce_payment_complete', 'custom_payment_complete', 10, 1);

// WooCommerce Filter Hooks
// Product filters
add_filter('woocommerce_product_get_price', 'custom_product_price', 10, 2);
add_filter('woocommerce_product_get_regular_price', 'custom_regular_price', 10, 2);
add_filter('woocommerce_product_get_sale_price', 'custom_sale_price', 10, 2);
add_filter('woocommerce_get_price_html', 'custom_price_html', 10, 2);

// Cart filters
add_filter('woocommerce_add_to_cart_quantity', 'custom_add_to_cart_quantity', 10, 5);
add_filter('woocommerce_cart_item_price', 'custom_cart_item_price', 10, 3);
add_filter('woocommerce_cart_item_subtotal', 'custom_cart_item_subtotal', 10, 3);

// Checkout filters
add_filter('woocommerce_checkout_fields', 'custom_checkout_fields');
add_filter('woocommerce_checkout_fields', 'custom_remove_checkout_field', 10, 1);
add_filter('woocommerce_default_address_fields', 'custom_address_fields');

// Order filters
add_filter('woocommerce_order_item_name', 'custom_order_item_name', 10, 3);
add_filter('woocommerce_order_item_display_meta_key', 'custom_meta_key', 10, 3);
```

### Q2: Explain WooCommerce Product Customization

**Answer:**

```php
// Add Custom Product Fields
add_action('woocommerce_product_options_general_product_data', 'add_custom_product_fields');
function add_custom_product_fields() {
    global $woocommerce, $post;
    
    echo '<div class="product_custom_field">';
    
    woocommerce_wp_text_input([
        'id' => '_custom_product_field',
        'label' => 'Custom Field',
        'placeholder' => 'Enter custom value',
        'desc_tip' => 'true',
        'description' => 'This is a custom product field'
    ]);
    
    woocommerce_wp_textarea_input([
        'id' => '_custom_product_textarea',
        'label' => 'Custom Textarea',
        'placeholder' => 'Enter description'
    ]);
    
    woocommerce_wp_checkbox([
        'id' => '_custom_product_checkbox',
        'label' => 'Custom Checkbox',
        'description' => 'Enable custom feature'
    ]);
    
    woocommerce_wp_select([
        'id' => '_custom_product_select',
        'label' => 'Custom Select',
        'options' => [
            'option1' => 'Option 1',
            'option2' => 'Option 2',
            'option3' => 'Option 3'
        ]
    ]);
    
    echo '</div>';
}

// Save Custom Fields
add_action('woocommerce_process_product_meta', 'save_custom_product_fields');
function save_custom_product_fields($post_id) {
    $custom_field = $_POST['_custom_product_field'];
    if (!empty($custom_field)) {
        update_post_meta($post_id, '_custom_product_field', esc_attr($custom_field));
    }
    
    $custom_textarea = $_POST['_custom_product_textarea'];
    if (!empty($custom_textarea)) {
        update_post_meta($post_id, '_custom_product_textarea', esc_textarea($custom_textarea));
    }
    
    $custom_checkbox = isset($_POST['_custom_product_checkbox']) ? 'yes' : 'no';
    update_post_meta($post_id, '_custom_product_checkbox', $custom_checkbox);
    
    $custom_select = $_POST['_custom_product_select'];
    if (!empty($custom_select)) {
        update_post_meta($post_id, '_custom_product_select', esc_attr($custom_select));
    }
}

// Display Custom Fields on Frontend
add_action('woocommerce_single_product_summary', 'display_custom_product_fields', 25);
function display_custom_product_fields() {
    global $product;
    
    $custom_field = get_post_meta($product->get_id(), '_custom_product_field', true);
    if (!empty($custom_field)) {
        echo '<div class="custom-field">';
        echo '<strong>Custom Field:</strong> ' . esc_html($custom_field);
        echo '</div>';
    }
}

// Add Custom Product Tabs
add_filter('woocommerce_product_tabs', 'add_custom_product_tab');
function add_custom_product_tab($tabs) {
    $tabs['custom_tab'] = [
        'title' => 'Custom Tab',
        'priority' => 50,
        'callback' => 'custom_product_tab_content'
    ];
    return $tabs;
}

function custom_product_tab_content() {
    global $product;
    $custom_content = get_post_meta($product->get_id(), '_custom_product_textarea', true);
    echo '<h2>Custom Tab Content</h2>';
    echo '<p>' . wp_kses_post($custom_content) . '</p>';
}
```

### Q3: Explain WooCommerce Cart Customization

**Answer:**

```php
// Modify Cart Item Data
add_filter('woocommerce_add_cart_item_data', 'add_custom_cart_item_data', 10, 3);
function add_custom_cart_item_data($cart_item_data, $product_id, $variation_id) {
    if (isset($_POST['custom_field'])) {
        $cart_item_data['custom_field'] = sanitize_text_field($_POST['custom_field']);
    }
    return $cart_item_data;
}

// Display Custom Data in Cart
add_filter('woocommerce_get_item_data', 'display_custom_cart_item_data', 10, 2);
function display_custom_cart_item_data($item_data, $cart_item) {
    if (isset($cart_item['custom_field'])) {
        $item_data[] = [
            'name' => 'Custom Field',
            'value' => $cart_item['custom_field']
        ];
    }
    return $item_data;
}

// Modify Cart Item Price
add_action('woocommerce_before_calculate_totals', 'modify_cart_item_price', 10, 1);
function modify_cart_item_price($cart) {
    foreach ($cart->get_cart() as $cart_item_key => $cart_item) {
        $product = $cart_item['data'];
        $original_price = $product->get_price();
        
        // Apply custom discount
        $discount = 0.1; // 10% discount
        $new_price = $original_price * (1 - $discount);
        
        $cart_item['data']->set_price($new_price);
    }
}

// Add Custom Fee to Cart
add_action('woocommerce_cart_calculate_fees', 'add_custom_cart_fee');
function add_custom_cart_fee() {
    if (is_admin() && !defined('DOING_AJAX')) {
        return;
    }
    
    $cart_total = WC()->cart->get_subtotal();
    
    if ($cart_total > 100) {
        $fee = 5.00; // $5 fee for orders over $100
        WC()->cart->add_fee('Processing Fee', $fee);
    }
}

// Validate Cart Before Checkout
add_action('woocommerce_check_cart_items', 'validate_cart_items');
function validate_cart_items() {
    $cart = WC()->cart->get_cart();
    
    foreach ($cart as $cart_item_key => $cart_item) {
        $product = $cart_item['data'];
        
        // Check if product is in stock
        if (!$product->is_in_stock()) {
            wc_add_notice('Some products are out of stock', 'error');
            return false;
        }
        
        // Custom validation
        if ($product->get_id() === 123 && $cart_item['quantity'] > 5) {
            wc_add_notice('Maximum 5 items allowed for this product', 'error');
            return false;
        }
    }
}
```

### Q4: Explain WooCommerce Checkout Customization

**Answer:**

```php
// Add Custom Checkout Fields
add_filter('woocommerce_checkout_fields', 'add_custom_checkout_fields');
function add_custom_checkout_fields($fields) {
    // Add to billing fields
    $fields['billing']['billing_custom_field'] = [
        'label' => 'Custom Field',
        'placeholder' => 'Enter custom value',
        'required' => true,
        'class' => ['form-row-wide'],
        'clear' => true
    ];
    
    // Add to shipping fields
    $fields['shipping']['shipping_custom_field'] = [
        'label' => 'Shipping Custom Field',
        'placeholder' => 'Enter value',
        'required' => false,
        'class' => ['form-row-wide'],
        'clear' => true
    ];
    
    // Add custom section
    $fields['custom_section'] = [
        'custom_field_1' => [
            'label' => 'Custom Field 1',
            'required' => true,
            'class' => ['form-row-first']
        ],
        'custom_field_2' => [
            'label' => 'Custom Field 2',
            'required' => false,
            'class' => ['form-row-last']
        ]
    ];
    
    return $fields;
}

// Validate Custom Checkout Fields
add_action('woocommerce_checkout_process', 'validate_custom_checkout_fields');
function validate_custom_checkout_fields() {
    if (empty($_POST['billing_custom_field'])) {
        wc_add_notice('Please enter custom field', 'error');
    }
    
    if (strlen($_POST['billing_custom_field']) < 5) {
        wc_add_notice('Custom field must be at least 5 characters', 'error');
    }
}

// Save Custom Checkout Fields
add_action('woocommerce_checkout_update_order_meta', 'save_custom_checkout_fields');
function save_custom_checkout_fields($order_id) {
    if (!empty($_POST['billing_custom_field'])) {
        update_post_meta($order_id, '_billing_custom_field', sanitize_text_field($_POST['billing_custom_field']));
    }
}

// Display Custom Fields in Admin
add_action('woocommerce_admin_order_data_after_billing_address', 'display_custom_checkout_fields_admin');
function display_custom_checkout_fields_admin($order) {
    $custom_field = get_post_meta($order->get_id(), '_billing_custom_field', true);
    if (!empty($custom_field)) {
        echo '<p><strong>Custom Field:</strong> ' . esc_html($custom_field) . '</p>';
    }
}

// Display Custom Fields in Email
add_action('woocommerce_email_order_meta', 'add_custom_fields_to_emails', 10, 3);
function add_custom_fields_to_emails($order, $sent_to_admin, $plain_text) {
    $custom_field = get_post_meta($order->get_id(), '_billing_custom_field', true);
    if (!empty($custom_field)) {
        if ($plain_text) {
            echo "Custom Field: $custom_field\n";
        } else {
            echo '<p><strong>Custom Field:</strong> ' . esc_html($custom_field) . '</p>';
        }
    }
}
```

### Q5: Explain WooCommerce Order Management

**Answer:**

```php
// Create Order Programmatically
function create_woocommerce_order($customer_id, $products) {
    $order = wc_create_order();
    
    foreach ($products as $product_data) {
        $product_id = $product_data['product_id'];
        $quantity = $product_data['quantity'];
        $order->add_product(wc_get_product($product_id), $quantity);
    }
    
    $order->set_customer_id($customer_id);
    $order->set_address([
        'first_name' => 'John',
        'last_name' => 'Doe',
        'email' => 'john@example.com',
        'phone' => '123-456-7890',
        'address_1' => '123 Main St',
        'city' => 'New York',
        'state' => 'NY',
        'postcode' => '10001',
        'country' => 'US'
    ], 'billing');
    
    $order->set_address([
        'first_name' => 'John',
        'last_name' => 'Doe',
        'address_1' => '123 Main St',
        'city' => 'New York',
        'state' => 'NY',
        'postcode' => '10001',
        'country' => 'US'
    ], 'shipping');
    
    $order->calculate_totals();
    $order->set_status('processing');
    $order->save();
    
    return $order;
}

// Get Order Data
function get_order_data($order_id) {
    $order = wc_get_order($order_id);
    
    $data = [
        'id' => $order->get_id(),
        'order_number' => $order->get_order_number(),
        'status' => $order->get_status(),
        'date_created' => $order->get_date_created()->date('Y-m-d H:i:s'),
        'total' => $order->get_total(),
        'subtotal' => $order->get_subtotal(),
        'tax_total' => $order->get_total_tax(),
        'shipping_total' => $order->get_shipping_total(),
        'customer_id' => $order->get_customer_id(),
        'billing_email' => $order->get_billing_email(),
        'billing_phone' => $order->get_billing_phone(),
        'payment_method' => $order->get_payment_method(),
        'items' => []
    ];
    
    foreach ($order->get_items() as $item_id => $item) {
        $product = $item->get_product();
        $data['items'][] = [
            'product_id' => $item->get_product_id(),
            'name' => $item->get_name(),
            'quantity' => $item->get_quantity(),
            'total' => $item->get_total(),
            'price' => $item->get_subtotal() / $item->get_quantity()
        ];
    }
    
    return $data;
}

// Update Order Status
add_action('woocommerce_order_status_changed', 'handle_order_status_change', 10, 4);
function handle_order_status_change($order_id, $old_status, $new_status, $order) {
    if ($new_status === 'completed') {
        // Send custom email
        wp_mail(
            $order->get_billing_email(),
            'Order Completed',
            'Your order #' . $order->get_order_number() . ' has been completed.'
        );
    }
    
    if ($new_status === 'cancelled') {
        // Restore stock
        foreach ($order->get_items() as $item) {
            $product = $item->get_product();
            $qty = $item->get_quantity();
            wc_update_product_stock($product->get_id(), $qty, 'increase');
        }
    }
}
```

### Q6: Explain WooCommerce Product Variations

**Answer:**

```php
// Add Custom Variation Fields
add_action('woocommerce_product_after_variable_attributes', 'add_custom_variation_fields', 10, 3);
function add_custom_variation_fields($loop, $variation_data, $variation) {
    woocommerce_wp_text_input([
        'id' => '_custom_variation_field[' . $loop . ']',
        'label' => 'Custom Variation Field',
        'value' => get_post_meta($variation->ID, '_custom_variation_field', true),
        'wrapper_class' => 'form-row form-row-first'
    ]);
}

// Save Custom Variation Fields
add_action('woocommerce_save_product_variation', 'save_custom_variation_fields', 10, 2);
function save_custom_variation_fields($variation_id, $loop) {
    $custom_field = $_POST['_custom_variation_field'][$loop];
    if (!empty($custom_field)) {
        update_post_meta($variation_id, '_custom_variation_field', esc_attr($custom_field));
    }
}

// Display Custom Variation Data on Frontend
add_filter('woocommerce_available_variation', 'add_custom_variation_data', 10, 3);
function add_custom_variation_data($variation_data, $product, $variation) {
    $custom_field = get_post_meta($variation->get_id(), '_custom_variation_field', true);
    $variation_data['custom_field'] = $custom_field;
    return $variation_data;
}

// Modify Variation Price
add_filter('woocommerce_variation_prices_price', 'modify_variation_price', 10, 3);
function modify_variation_price($price, $variation, $product) {
    // Add 10% to variation price
    return $price * 1.1;
}
```

