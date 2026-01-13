# WordPress Plugin Development & Customization Interview Questions

## 1. Plugin Development Fundamentals

### Q1: Explain Plugin Structure and Best Practices

**Answer:**

```php
<?php
/**
 * Plugin Name: My Custom Plugin
 * Plugin URI: https://example.com/my-plugin
 * Description: A custom WordPress plugin
 * Version: 1.0.0
 * Author: Your Name
 * Author URI: https://example.com
 * License: GPL v2 or later
 * License URI: https://www.gnu.org/licenses/gpl-2.0.html
 * Text Domain: my-plugin
 * Domain Path: /languages
 */

// Security check
if (!defined('ABSPATH')) {
    exit; // Exit if accessed directly
}

// Define constants
define('MY_PLUGIN_VERSION', '1.0.0');
define('MY_PLUGIN_PATH', plugin_dir_path(__FILE__));
define('MY_PLUGIN_URL', plugin_dir_url(__FILE__));
define('MY_PLUGIN_BASENAME', plugin_basename(__FILE__));

// Autoloader
spl_autoload_register(function ($class) {
    $prefix = 'MyPlugin\\';
    $base_dir = MY_PLUGIN_PATH . 'includes/';
    
    $len = strlen($prefix);
    if (strncmp($prefix, $class, $len) !== 0) {
        return;
    }
    
    $relative_class = substr($class, $len);
    $file = $base_dir . str_replace('\\', '/', $relative_class) . '.php';
    
    if (file_exists($file)) {
        require $file;
    }
});

// Main plugin class
class MyPlugin {
    private static $instance = null;
    
    public static function get_instance() {
        if (null === self::$instance) {
            self::$instance = new self();
        }
        return self::$instance;
    }
    
    private function __construct() {
        $this->init();
    }
    
    private function init() {
        // Load text domain
        add_action('plugins_loaded', [$this, 'load_textdomain']);
        
        // Initialize components
        if (is_admin()) {
            new MyPlugin\Admin();
        } else {
            new MyPlugin\Frontend();
        }
        
        // Activation/Deactivation hooks
        register_activation_hook(__FILE__, [$this, 'activate']);
        register_deactivation_hook(__FILE__, [$this, 'deactivate']);
    }
    
    public function load_textdomain() {
        load_plugin_textdomain('my-plugin', false, dirname(MY_PLUGIN_BASENAME) . '/languages');
    }
    
    public function activate() {
        // Create database tables
        $this->create_tables();
        
        // Set default options
        add_option('my_plugin_version', MY_PLUGIN_VERSION);
        
        // Flush rewrite rules
        flush_rewrite_rules();
    }
    
    public function deactivate() {
        // Cleanup
        flush_rewrite_rules();
    }
    
    private function create_tables() {
        global $wpdb;
        $charset_collate = $wpdb->get_charset_collate();
        
        $table_name = $wpdb->prefix . 'my_plugin_data';
        
        $sql = "CREATE TABLE $table_name (
            id bigint(20) NOT NULL AUTO_INCREMENT,
            data text NOT NULL,
            created_at datetime DEFAULT CURRENT_TIMESTAMP,
            PRIMARY KEY (id)
        ) $charset_collate;";
        
        require_once(ABSPATH . 'wp-admin/includes/upgrade.php');
        dbDelta($sql);
    }
}
```

### Q2: Explain Plugin Settings API

**Answer:**

```php
// Register Settings
add_action('admin_init', 'register_plugin_settings');
function register_plugin_settings() {
    // Register setting
    register_setting('my_plugin_settings', 'my_plugin_option', [
        'type' => 'string',
        'sanitize_callback' => 'sanitize_text_field',
        'default' => ''
    ]);
    
    // Add settings section
    add_settings_section(
        'my_plugin_section',
        'Plugin Settings',
        'settings_section_callback',
        'my-plugin-settings'
    );
    
    // Add settings field
    add_settings_field(
        'my_plugin_field',
        'Field Label',
        'settings_field_callback',
        'my-plugin-settings',
        'my_plugin_section',
        ['label_for' => 'my_plugin_field']
    );
}

function settings_section_callback() {
    echo '<p>Configure plugin settings below.</p>';
}

function settings_field_callback($args) {
    $value = get_option('my_plugin_option', '');
    echo '<input type="text" id="' . esc_attr($args['label_for']) . '" 
          name="my_plugin_option" value="' . esc_attr($value) . '" class="regular-text">';
}

// Settings Page
add_action('admin_menu', 'add_settings_page');
function add_settings_page() {
    add_options_page(
        'My Plugin Settings',
        'My Plugin',
        'manage_options',
        'my-plugin-settings',
        'settings_page_callback'
    );
}

function settings_page_callback() {
    if (!current_user_can('manage_options')) {
        return;
    }
    
    if (isset($_GET['settings-updated'])) {
        add_settings_error('my_plugin_messages', 'my_plugin_message', 
                          'Settings Saved', 'updated');
    }
    
    settings_errors('my_plugin_messages');
    ?>
    <div class="wrap">
        <h1><?php echo esc_html(get_admin_page_title()); ?></h1>
        <form action="options.php" method="post">
            <?php
            settings_fields('my_plugin_settings');
            do_settings_sections('my-plugin-settings');
            submit_button('Save Settings');
            ?>
        </form>
    </div>
    <?php
}
```

### Q3: Explain Plugin Customization and Hooks

**Answer:**

```php
// Make Plugin Extensible with Hooks
class MyPlugin {
    public function __construct() {
        // Allow others to hook into plugin
        do_action('myplugin_before_init');
        
        $this->init();
        
        do_action('myplugin_after_init');
    }
    
    public function process_data($data) {
        // Allow filtering of data
        $data = apply_filters('myplugin_process_data', $data);
        
        // Process
        $result = $this->do_process($data);
        
        // Allow filtering of result
        $result = apply_filters('myplugin_process_result', $result, $data);
        
        return $result;
    }
    
    public function render_output() {
        do_action('myplugin_before_output');
        
        $output = $this->get_output();
        $output = apply_filters('myplugin_output', $output);
        
        echo $output;
        
        do_action('myplugin_after_output');
    }
}

// Usage in Theme or Other Plugin
// Filter data
add_filter('myplugin_process_data', function($data) {
    $data['custom_field'] = 'custom_value';
    return $data;
});

// Filter result
add_filter('myplugin_process_result', function($result, $data) {
    if (isset($data['special'])) {
        $result = 'Special result';
    }
    return $result;
}, 10, 2);

// Hook into actions
add_action('myplugin_before_output', function() {
    echo '<div class="custom-wrapper">';
});

add_action('myplugin_after_output', function() {
    echo '</div>';
});
```

### Q4: Explain Plugin Security Best Practices

**Answer:**

```php
// 1. Security Checks
if (!defined('ABSPATH')) {
    exit;
}

// 2. Nonce Verification
function handle_form_submission() {
    if (!isset($_POST['my_nonce']) || !wp_verify_nonce($_POST['my_nonce'], 'my_action')) {
        wp_die('Security check failed');
    }
    
    // Process form
}

// 3. Capability Checks
function admin_page_callback() {
    if (!current_user_can('manage_options')) {
        wp_die('You do not have permission to access this page');
    }
    
    // Admin page content
}

// 4. Data Sanitization
function save_settings() {
    $option = sanitize_text_field($_POST['option']);
    $email = sanitize_email($_POST['email']);
    $textarea = sanitize_textarea_field($_POST['textarea']);
    $url = esc_url_raw($_POST['url']);
    $html = wp_kses_post($_POST['html']);
    
    update_option('my_option', $option);
}

// 5. Data Validation
function validate_data($data) {
    $errors = [];
    
    if (empty($data['name'])) {
        $errors[] = 'Name is required';
    }
    
    if (!is_email($data['email'])) {
        $errors[] = 'Valid email is required';
    }
    
    if (!in_array($data['type'], ['type1', 'type2', 'type3'])) {
        $errors[] = 'Invalid type';
    }
    
    return $errors;
}

// 6. Prepared Statements for Database
function get_data($id) {
    global $wpdb;
    
    $table = $wpdb->prefix . 'my_table';
    $id = intval($id);
    
    $result = $wpdb->get_row($wpdb->prepare(
        "SELECT * FROM $table WHERE id = %d",
        $id
    ));
    
    return $result;
}

// 7. File Upload Security
function handle_file_upload() {
    if (!function_exists('wp_handle_upload')) {
        require_once(ABSPATH . 'wp-admin/includes/file.php');
    }
    
    $allowed_types = ['image/jpeg', 'image/png', 'image/gif'];
    $upload_overrides = [
        'test_form' => false,
        'mimes' => [
            'jpg|jpeg|jpe' => 'image/jpeg',
            'png' => 'image/png',
            'gif' => 'image/gif'
        ]
    ];
    
    $file = wp_handle_upload($_FILES['file'], $upload_overrides);
    
    if (isset($file['error'])) {
        wp_die($file['error']);
    }
    
    return $file;
}

// 8. Escape Output
function display_data($data) {
    echo esc_html($data['text']);
    echo esc_url($data['url']);
    echo esc_attr($data['attribute']);
    echo wp_kses_post($data['html']);
}
```

### Q5: Explain Plugin Uninstall and Cleanup

**Answer:**

```php
// uninstall.php
<?php
// If uninstall not called from WordPress, then exit
if (!defined('WP_UNINSTALL_PLUGIN')) {
    exit;
}

// Delete options
delete_option('my_plugin_option');
delete_site_option('my_plugin_option');  // Multisite

// Delete user meta
global $wpdb;
$wpdb->query("DELETE FROM {$wpdb->usermeta} WHERE meta_key LIKE 'my_plugin_%'");

// Delete post meta
$wpdb->query("DELETE FROM {$wpdb->postmeta} WHERE meta_key LIKE 'my_plugin_%'");

// Delete custom tables
$table_name = $wpdb->prefix . 'my_plugin_table';
$wpdb->query("DROP TABLE IF EXISTS $table_name");

// Delete transients
$wpdb->query("DELETE FROM {$wpdb->options} WHERE option_name LIKE '_transient_my_plugin_%'");
$wpdb->query("DELETE FROM {$wpdb->options} WHERE option_name LIKE '_transient_timeout_my_plugin_%'");

// Delete uploaded files
$upload_dir = wp_upload_dir();
$plugin_upload_dir = $upload_dir['basedir'] . '/my-plugin';
if (file_exists($plugin_upload_dir)) {
    // Delete directory and files
    array_map('unlink', glob("$plugin_upload_dir/*"));
    rmdir($plugin_upload_dir);
}

// Remove scheduled events
$timestamp = wp_next_scheduled('my_plugin_cron');
if ($timestamp) {
    wp_unschedule_event($timestamp, 'my_plugin_cron');
}

// Clear cache
if (function_exists('wp_cache_flush')) {
    wp_cache_flush();
}
```

