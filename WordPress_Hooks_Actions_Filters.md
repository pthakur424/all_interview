# WordPress Hooks (Actions & Filters) Interview Questions

## 1. WordPress Hooks System

### Q1: Explain the Difference Between Actions and Filters

**Answer:**

```php
// ACTIONS - Do something at a specific point
// Don't return values, perform actions
add_action('wp_head', 'add_custom_meta_tags');
add_action('wp_footer', 'add_custom_scripts');
add_action('init', 'register_custom_post_type');

function add_custom_meta_tags() {
    echo '<meta name="custom" content="value">';
}

// FILTERS - Modify data before it's used
// Must return a value, modify existing data
add_filter('the_title', 'modify_post_title');
add_filter('the_content', 'add_custom_content');
add_filter('excerpt_length', 'custom_excerpt_length');

function modify_post_title($title) {
    return 'Prefix: ' . $title;  // Must return
}

function custom_excerpt_length($length) {
    return 30;  // Must return
}

// Key Differences:
// 1. Actions: void return, perform tasks
// 2. Filters: must return value, modify data
// 3. Actions: use do_action() to trigger
// 4. Filters: use apply_filters() to trigger
```

### Q2: Explain Action Hooks: Priority, Arguments, and Multiple Hooks

**Answer:**

```php
// Basic Action Hook
add_action('wp_head', 'my_custom_function');

// With Priority (lower = earlier execution)
add_action('wp_head', 'early_function', 5);
add_action('wp_head', 'late_function', 99);
add_action('wp_head', 'default_priority');  // Default is 10

// With Arguments Count
add_action('save_post', 'my_save_function', 10, 3);
// 3 = number of arguments the function accepts

function my_save_function($post_id, $post, $update) {
    // $post_id, $post, $update are passed by save_post hook
}

// Multiple Functions on Same Hook
add_action('init', 'function_one');
add_action('init', 'function_two');
add_action('init', 'function_three');

// Remove Action
remove_action('wp_head', 'my_custom_function');
remove_action('wp_head', 'my_custom_function', 10);  // With priority

// Remove All Actions
remove_all_actions('wp_head');

// Check if Action Exists
if (has_action('wp_head', 'my_custom_function')) {
    // Action exists
}

// Do Action (Trigger Custom Hook)
do_action('my_custom_hook');
do_action('my_custom_hook', $arg1, $arg2);

// Common Action Hooks
add_action('init', 'function');              // After WordPress loads
add_action('wp_loaded', 'function');         // After WordPress fully loads
add_action('wp_enqueue_scripts', 'function'); // Enqueue scripts/styles
add_action('admin_init', 'function');        // Admin area initialization
add_action('save_post', 'function', 10, 3);  // When post is saved
add_action('wp_head', 'function');           // In <head> section
add_action('wp_footer', 'function');         // In footer
add_action('template_redirect', 'function'); // Before template loads
```

### Q3: Explain Filter Hooks: Chaining, Multiple Filters, and Return Values

**Answer:**

```php
// Basic Filter
add_filter('the_title', 'modify_title');

function modify_title($title) {
    return strtoupper($title);  // Must return
}

// With Priority
add_filter('the_content', 'add_prefix', 5);
add_filter('the_content', 'add_suffix', 99);

function add_prefix($content) {
    return '<div class="prefix">' . $content;
}

function add_suffix($content) {
    return $content . '</div>';
}

// With Arguments
add_filter('excerpt_length', 'custom_length', 10, 1);
add_filter('the_posts', 'modify_posts', 10, 2);

function modify_posts($posts, $query) {
    // Modify $posts array
    return $posts;  // Must return
}

// Chaining Filters (Output of one becomes input of next)
$content = apply_filters('the_content', $content);
// Filter 1 (priority 5) processes $content
// Filter 2 (priority 10) processes Filter 1's output
// Filter 3 (priority 15) processes Filter 2's output

// Remove Filter
remove_filter('the_title', 'modify_title');
remove_filter('the_title', 'modify_title', 10);

// Check if Filter Exists
if (has_filter('the_content', 'modify_content')) {
    // Filter exists
}

// Apply Filters (Trigger Custom Filter)
$value = apply_filters('my_custom_filter', $value);
$value = apply_filters('my_custom_filter', $value, $arg1, $arg2);

// Common Filter Hooks
add_filter('the_title', 'function');           // Post title
add_filter('the_content', 'function');         // Post content
add_filter('the_excerpt', 'function');         // Post excerpt
add_filter('excerpt_length', 'function');      // Excerpt length
add_filter('excerpt_more', 'function');        // Excerpt more link
add_filter('wp_title', 'function');           // Page title
add_filter('body_class', 'function', 10, 2);  // Body classes
add_filter('post_class', 'function', 10, 3);   // Post classes
add_filter('the_posts', 'function', 10, 2);    // Posts array
add_filter('query_vars', 'function');          // Query variables
```

### Q4: Explain Custom Hooks in Themes and Plugins

**Answer:**

```php
// Creating Custom Action Hooks in Plugin
class MyPlugin {
    public function __construct() {
        add_action('wp_footer', [$this, 'output_content']);
    }
    
    public function output_content() {
        // Do something
        do_action('myplugin_before_output');
        
        echo '<div class="my-plugin-content">';
        do_action('myplugin_content_start');
        
        // Plugin content
        echo 'Plugin Content';
        
        do_action('myplugin_content_end');
        echo '</div>';
        
        do_action('myplugin_after_output');
    }
}

// Using Custom Hooks in Theme
add_action('myplugin_before_output', function() {
    echo '<div class="theme-wrapper">';
});

add_action('myplugin_after_output', function() {
    echo '</div>';
});

// Creating Custom Filter Hooks
class MyPlugin {
    public function get_content() {
        $content = 'Default content';
        
        // Allow filtering
        $content = apply_filters('myplugin_content', $content);
        $content = apply_filters('myplugin_content', $content, $this->post_id);
        
        return $content;
    }
}

// Using Custom Filters
add_filter('myplugin_content', function($content) {
    return $content . ' - Modified by theme';
});

add_filter('myplugin_content', function($content, $post_id) {
    if ($post_id === 123) {
        return 'Special content for post 123';
    }
    return $content;
}, 10, 2);
```

### Q5: Explain Hook Execution Order and Dependencies

**Answer:**

```php
// Understanding Hook Execution Order
add_action('init', 'function_1', 1);   // Executes first
add_action('init', 'function_2', 5);   // Executes second
add_action('init', 'function_3', 10);  // Executes third (default)
add_action('init', 'function_4', 15); // Executes fourth
add_action('init', 'function_5', 99);  // Executes last

// Hook Dependencies
function register_custom_post_type() {
    // This must run after init
    register_post_type('custom_type', [...]);
}
add_action('init', 'register_custom_post_type');

function enqueue_scripts() {
    // This must run after wp_enqueue_scripts
    wp_enqueue_script('my-script', 'url');
}
add_action('wp_enqueue_scripts', 'enqueue_scripts');

// Conditional Hook Execution
function conditional_hook() {
    if (is_admin()) {
        add_action('admin_init', 'admin_function');
    } else {
        add_action('wp_enqueue_scripts', 'frontend_function');
    }
}
add_action('init', 'conditional_hook');

// Hook Inside Hook
add_action('init', function() {
    // This runs during init
    add_action('wp_footer', function() {
        // This runs during wp_footer
        echo 'Nested hook';
    });
});
```

### Q6: Explain Advanced Hook Techniques: Closures, Classes, and Namespaces

**Answer:**

```php
// Using Closures (Anonymous Functions)
add_action('wp_head', function() {
    echo '<meta name="custom" content="value">';
});

add_filter('the_title', function($title) {
    return 'Prefix: ' . $title;
});

// Using Classes
class MyThemeHooks {
    public function __construct() {
        add_action('wp_enqueue_scripts', [$this, 'enqueue_scripts']);
        add_filter('the_content', [$this, 'modify_content']);
    }
    
    public function enqueue_scripts() {
        wp_enqueue_style('theme-style', get_stylesheet_uri());
    }
    
    public function modify_content($content) {
        return $content . '<p>Added by class method</p>';
    }
}
new MyThemeHooks();

// Using Namespaces
namespace MyTheme\Hooks;

add_action('init', __NAMESPACE__ . '\\init_function');

function init_function() {
    // Function code
}

// Hook with Namespace
namespace MyPlugin;

class PluginHooks {
    public static function init() {
        add_action('wp_head', [__CLASS__, 'add_meta']);
    }
    
    public static function add_meta() {
        echo '<meta name="plugin" content="value">';
    }
}
PluginHooks::init();

// Dynamic Hook Names
$hook_name = 'myplugin_' . $post_type . '_saved';
add_action($hook_name, 'handle_save');

do_action('myplugin_product_saved', $post_id);
do_action('myplugin_page_saved', $post_id);
```

### Q7: Explain Removing and Modifying Third-Party Hooks

**Answer:**

```php
// Remove Hook from Plugin/Theme
// Must know: hook name, function name, priority

// Remove action
remove_action('wp_head', 'some_plugin_function');
remove_action('wp_head', 'some_plugin_function', 10);

// Remove filter
remove_filter('the_content', 'some_plugin_filter');
remove_filter('the_content', 'some_plugin_filter', 10);

// Remove All Hooks
remove_all_actions('wp_head');
remove_all_filters('the_content');

// Remove Hook with Class Method
remove_action('init', [SomeClass::class, 'method']);
remove_action('init', [$object, 'method']);

// Conditional Removal
if (class_exists('SomePlugin')) {
    remove_action('wp_head', 'SomePlugin::method');
}

// Modify Hook Priority
// Remove and re-add with different priority
remove_action('wp_head', 'function', 10);
add_action('wp_head', 'function', 5);  // Now runs earlier

// Replace Hook Function
remove_filter('the_content', 'original_function', 10);
add_filter('the_content', 'new_function', 10);

// Hook into Hook Removal
add_action('remove_action', function($hook, $function) {
    if ($hook === 'wp_head' && $function === 'unwanted_function') {
        // Log or handle removal
    }
});
```

### Q8: Explain WordPress Hook API Functions

**Answer:**

```php
// Check if Hook Exists
if (has_action('wp_head')) {
    // Action hook exists
}

if (has_filter('the_content')) {
    // Filter hook exists
}

// Check Specific Function
if (has_action('wp_head', 'my_function')) {
    // Specific function is hooked
}

// Get All Hooks
global $wp_filter;
$wp_head_hooks = $wp_filter['wp_head']->callbacks;

// Count Hooks
$action_count = has_action('wp_head');  // Returns count or false
$filter_count = has_filter('the_content');  // Returns count or false

// Check Hook Priority
function get_hook_priority($hook, $function) {
    global $wp_filter;
    if (isset($wp_filter[$hook])) {
        foreach ($wp_filter[$hook]->callbacks as $priority => $callbacks) {
            if (isset($callbacks[$function])) {
                return $priority;
            }
        }
    }
    return false;
}

// List All Functions on Hook
function list_hook_functions($hook) {
    global $wp_filter;
    if (!isset($wp_filter[$hook])) {
        return [];
    }
    
    $functions = [];
    foreach ($wp_filter[$hook]->callbacks as $priority => $callbacks) {
        foreach ($callbacks as $function => $details) {
            $functions[] = [
                'function' => $function,
                'priority' => $priority
            ];
        }
    }
    return $functions;
}

// Debug Hooks
add_action('all', function($hook) {
    if (strpos($hook, 'myplugin_') === 0) {
        error_log("Hook fired: $hook");
    }
});
```

