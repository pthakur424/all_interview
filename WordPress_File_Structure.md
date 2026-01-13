# WordPress File Structure Interview Questions

## 1. WordPress Core Structure

### Q1: Explain WordPress Directory Structure

**Answer:**

```
wordpress/
├── wp-admin/              # Admin area files
│   ├── css/               # Admin stylesheets
│   ├── js/                # Admin JavaScript
│   ├── includes/          # Admin core files
│   └── ...
├── wp-includes/           # Core WordPress files
│   ├── class-wp-*.php     # Core classes
│   ├── functions.php      # Core functions
│   ├── wp-db.php          # Database class
│   ├── wp-query.php       # Query class
│   └── ...
├── wp-content/            # User content (themes, plugins, uploads)
│   ├── themes/            # Theme files
│   │   ├── twentytwentythree/
│   │   └── your-theme/
│   ├── plugins/           # Plugin files
│   │   ├── plugin-name/
│   │   └── ...
│   ├── uploads/          # Media files (year/month structure)
│   ├── mu-plugins/        # Must-use plugins
│   ├── languages/         # Translation files
│   └── upgrade/           # Upgrade files
├── wp-config.php          # Configuration file
├── .htaccess             # Apache configuration
├── index.php             # Main entry point
├── wp-load.php           # Load WordPress
├── wp-blog-header.php    # Blog header
└── wp-settings.php       # WordPress settings
```

### Q2: Explain Theme File Structure and Template Hierarchy

**Answer:**

```
theme-name/
├── style.css             # Theme stylesheet (required, contains header)
├── index.php             # Fallback template (required)
├── functions.php         # Theme functions
├── screenshot.png        # Theme screenshot
│
├── Templates (Template Hierarchy):
│   ├── front-page.php    # Front page template
│   ├── home.php          # Blog posts index
│   ├── single.php        # Single post
│   ├── single-{post-type}.php
│   ├── single-{post-type}-{slug}.php
│   ├── page.php          # Single page
│   ├── page-{slug}.php
│   ├── page-{id}.php
│   ├── archive.php       # Archive template
│   ├── archive-{post-type}.php
│   ├── category.php      # Category archive
│   ├── category-{slug}.php
│   ├── tag.php           # Tag archive
│   ├── tag-{slug}.php
│   ├── taxonomy.php      # Custom taxonomy
│   ├── taxonomy-{taxonomy}.php
│   ├── taxonomy-{taxonomy}-{term}.php
│   ├── author.php        # Author archive
│   ├── author-{nicename}.php
│   ├── date.php          # Date archive
│   ├── search.php        # Search results
│   ├── 404.php           # 404 error page
│   └── index.php         # Fallback (required)
│
├── Template Parts:
│   ├── header.php        # Header template
│   ├── footer.php        # Footer template
│   ├── sidebar.php       # Sidebar template
│   └── template-parts/   # Reusable template parts
│       ├── content.php
│       ├── content-page.php
│       └── content-single.php
│
├── Assets:
│   ├── css/              # Stylesheets
│   │   ├── style.css
│   │   └── custom.css
│   ├── js/               # JavaScript
│   │   ├── main.js
│   │   └── custom.js
│   └── images/           # Theme images
│
└── Includes:
    ├── inc/              # Theme includes
    │   ├── template-functions.php
    │   ├── template-tags.php
    │   └── customizer.php
    └── template-parts/   # Template parts
```

### Q3: Explain Plugin File Structure

**Answer:**

```
plugin-name/
├── plugin-name.php       # Main plugin file (required)
├── readme.txt            # Plugin readme (for WordPress.org)
├── uninstall.php         # Uninstall script
│
├── includes/             # Plugin includes
│   ├── class-plugin-core.php
│   ├── class-plugin-admin.php
│   ├── class-plugin-public.php
│   └── class-plugin-ajax.php
│
├── admin/                # Admin area files
│   ├── css/
│   ├── js/
│   ├── views/
│   └── class-admin.php
│
├── public/              # Frontend files
│   ├── css/
│   ├── js/
│   ├── views/
│   └── class-public.php
│
├── assets/              # Static assets
│   ├── images/
│   ├── fonts/
│   └── icons/
│
├── languages/           # Translation files
│   ├── plugin-name.pot
│   ├── plugin-name-en_US.po
│   └── plugin-name-en_US.mo
│
├── templates/          # Plugin templates
│   ├── single-template.php
│   └── archive-template.php
│
└── vendor/             # Third-party libraries (if using Composer)
    └── ...
```

### Q4: Explain WordPress Configuration Files

**Answer:**

```php
// wp-config.php - Main Configuration
// Database settings
define('DB_NAME', 'database_name');
define('DB_USER', 'database_user');
define('DB_PASSWORD', 'database_password');
define('DB_HOST', 'localhost');
define('DB_CHARSET', 'utf8mb4');
define('DB_COLLATE', '');

// Security keys
define('AUTH_KEY', '...');
define('SECURE_AUTH_KEY', '...');
define('LOGGED_IN_KEY', '...');
define('NONCE_KEY', '...');
define('AUTH_SALT', '...');
define('SECURE_AUTH_SALT', '...');
define('LOGGED_IN_SALT', '...');
define('NONCE_SALT', '...');

// WordPress settings
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
define('WP_DEBUG_DISPLAY', false);
define('SCRIPT_DEBUG', true);

// Memory and limits
define('WP_MEMORY_LIMIT', '256M');
define('WP_MAX_MEMORY_LIMIT', '512M');

// File system
define('FS_METHOD', 'direct');
define('FS_CHMOD_DIR', (0755 & ~ umask()));
define('FS_CHMOD_FILE', (0644 & ~ umask()));

// URLs
define('WP_HOME', 'https://example.com');
define('WP_SITEURL', 'https://example.com');

// Auto-updates
define('WP_AUTO_UPDATE_CORE', true);
define('AUTOMATIC_UPDATER_DISABLED', false);

// Multisite
define('WP_ALLOW_MULTISITE', true);
define('MULTISITE', true);
define('SUBDOMAIN_INSTALL', false);
define('DOMAIN_CURRENT_SITE', 'example.com');
define('PATH_CURRENT_SITE', '/');
define('SITE_ID_CURRENT_SITE', 1);
define('BLOG_ID_CURRENT_SITE', 1);

// .htaccess - Apache Configuration
# BEGIN WordPress
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
</IfModule>
# END WordPress

# Security headers
<IfModule mod_headers.c>
    Header set X-Content-Type-Options "nosniff"
    Header set X-Frame-Options "SAMEORIGIN"
    Header set X-XSS-Protection "1; mode=block"
</IfModule>

# Disable directory browsing
Options -Indexes

# Protect wp-config.php
<Files wp-config.php>
    Order allow,deny
    Deny from all
</Files>
```

### Q5: Explain WordPress File Permissions

**Answer:**

```bash
# Recommended File Permissions

# Directories: 755
find /path/to/wordpress -type d -exec chmod 755 {} \;

# Files: 644
find /path/to/wordpress -type f -exec chmod 644 {} \;

# wp-config.php: 600 (more secure)
chmod 600 wp-config.php

# .htaccess: 644
chmod 644 .htaccess

# wp-content/uploads: 755 (directories), 644 (files)
chmod -R 755 wp-content/uploads
find wp-content/uploads -type f -exec chmod 644 {} \;

# Specific Files
chmod 755 wp-admin/
chmod 755 wp-includes/
chmod 755 wp-content/
chmod 755 wp-content/themes/
chmod 755 wp-content/plugins/

# Ownership
chown -R www-data:www-data /path/to/wordpress
```

### Q6: Explain WordPress Autoloading and File Organization

**Answer:**

```php
// Modern Plugin Structure with Autoloading
// composer.json
{
    "autoload": {
        "psr-4": {
            "MyPlugin\\": "includes/"
        }
    }
}

// Plugin main file
namespace MyPlugin;

// Autoloader
spl_autoload_register(function ($class) {
    $prefix = 'MyPlugin\\';
    $base_dir = plugin_dir_path(__FILE__) . 'includes/';
    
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

// Class structure
// includes/Plugin.php
namespace MyPlugin;

class Plugin {
    public function __construct() {
        new Admin();
        new Public();
    }
}

// includes/Admin.php
namespace MyPlugin;

class Admin {
    // Admin functionality
}

// includes/Public.php
namespace MyPlugin;

class Public {
    // Public functionality
}

// Initialize
new Plugin();
```

