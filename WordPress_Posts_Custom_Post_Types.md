# WordPress Posts & Custom Post Types Interview Questions

## 1. WordPress Posts

### Q1: Explain WordPress Post Functions: get_post(), WP_Query, get_posts()

**Answer:**

```php
// get_post() - Get single post
$post = get_post($post_id);
echo $post->post_title;
echo $post->post_content;
echo $post->post_date;
echo $post->post_status;
echo $post->post_type;

// With setup_postdata() for template tags
global $post;
$post = get_post($post_id);
setup_postdata($post);
the_title();
the_content();
wp_reset_postdata();

// WP_Query - Advanced querying
$query = new WP_Query([
    'post_type' => 'post',
    'posts_per_page' => 10,
    'post_status' => 'publish',
    'orderby' => 'date',
    'order' => 'DESC',
    'meta_query' => [
        [
            'key' => 'featured',
            'value' => 'yes',
            'compare' => '='
        ]
    ],
    'tax_query' => [
        [
            'taxonomy' => 'category',
            'field' => 'slug',
            'terms' => 'news'
        ]
    ]
]);

if ($query->have_posts()) {
    while ($query->have_posts()) {
        $query->the_post();
        the_title();
        the_content();
    }
    wp_reset_postdata();
}

// get_posts() - Simple array of posts
$posts = get_posts([
    'numberposts' => 5,
    'post_type' => 'post',
    'post_status' => 'publish'
]);

foreach ($posts as $post) {
    setup_postdata($post);
    the_title();
    wp_reset_postdata();
}
```

### Q2: Explain Custom Post Types: Registration, Arguments, and Capabilities

**Answer:**

```php
// Register Custom Post Type
function register_products_post_type() {
    $labels = [
        'name' => 'Products',
        'singular_name' => 'Product',
        'add_new' => 'Add New Product',
        'add_new_item' => 'Add New Product',
        'edit_item' => 'Edit Product',
        'new_item' => 'New Product',
        'view_item' => 'View Product',
        'search_items' => 'Search Products',
        'not_found' => 'No products found',
        'not_found_in_trash' => 'No products found in Trash',
        'menu_name' => 'Products'
    ];
    
    $args = [
        'labels' => $labels,
        'public' => true,
        'publicly_queryable' => true,
        'show_ui' => true,
        'show_in_menu' => true,
        'query_var' => true,
        'rewrite' => ['slug' => 'products'],
        'capability_type' => 'post',
        'has_archive' => true,
        'hierarchical' => false,
        'menu_position' => 5,
        'menu_icon' => 'dashicons-cart',
        'supports' => ['title', 'editor', 'thumbnail', 'excerpt', 'custom-fields'],
        'show_in_rest' => true,  // Gutenberg support
        'rest_base' => 'products',
        'taxonomies' => ['product_category', 'product_tag']
    ];
    
    register_post_type('product', $args);
}
add_action('init', 'register_products_post_type');

// Advanced Arguments
$args = [
    'capability_type' => 'product',  // Custom capabilities
    'capabilities' => [
        'edit_post' => 'edit_product',
        'read_post' => 'read_product',
        'delete_post' => 'delete_product',
        'edit_posts' => 'edit_products',
        'edit_others_posts' => 'edit_others_products',
        'publish_posts' => 'publish_products',
        'read_private_posts' => 'read_private_products'
    ],
    'map_meta_cap' => true,  // Map meta capabilities
    'show_in_nav_menus' => true,
    'can_export' => true,
    'delete_with_user' => false,
    'exclude_from_search' => false
];
```

### Q3: Explain Custom Post Meta: add_post_meta(), get_post_meta(), update_post_meta()

**Answer:**

```php
// Add Post Meta
add_post_meta($post_id, 'product_price', '99.99');
add_post_meta($post_id, 'product_price', '89.99', true);  // Unique key

// Get Post Meta
$price = get_post_meta($post_id, 'product_price', true);  // Single value
$prices = get_post_meta($post_id, 'product_price', false);  // Array of values

// Update Post Meta
update_post_meta($post_id, 'product_price', '79.99');
update_post_meta($post_id, 'product_price', '79.99', '99.99');  // Update specific value

// Delete Post Meta
delete_post_meta($post_id, 'product_price');
delete_post_meta($post_id, 'product_price', '99.99');  // Delete specific value

// Check if Meta Exists
if (metadata_exists('post', $post_id, 'product_price')) {
    // Meta exists
}

// Get All Meta for Post
$all_meta = get_post_meta($post_id);
foreach ($all_meta as $key => $values) {
    echo $key . ': ' . (is_array($values) ? $values[0] : $values);
}

// Meta Query in WP_Query
$query = new WP_Query([
    'post_type' => 'product',
    'meta_query' => [
        'relation' => 'AND',
        [
            'key' => 'product_price',
            'value' => 100,
            'compare' => '<',
            'type' => 'NUMERIC'
        ],
        [
            'key' => 'featured',
            'value' => 'yes',
            'compare' => '='
        ]
    ],
    'meta_key' => 'product_price',
    'orderby' => 'meta_value_num',
    'order' => 'ASC'
]);
```

### Q4: Explain Custom Taxonomies: Registration and Usage

**Answer:**

```php
// Register Custom Taxonomy
function register_product_category() {
    $labels = [
        'name' => 'Product Categories',
        'singular_name' => 'Product Category',
        'search_items' => 'Search Categories',
        'all_items' => 'All Categories',
        'parent_item' => 'Parent Category',
        'parent_item_colon' => 'Parent Category:',
        'edit_item' => 'Edit Category',
        'update_item' => 'Update Category',
        'add_new_item' => 'Add New Category',
        'new_item_name' => 'New Category Name',
        'menu_name' => 'Categories'
    ];
    
    $args = [
        'hierarchical' => true,  // Like categories (false = like tags)
        'labels' => $labels,
        'show_ui' => true,
        'show_admin_column' => true,
        'query_var' => true,
        'rewrite' => ['slug' => 'product-category'],
        'show_in_rest' => true,  // Gutenberg support
        'capabilities' => [
            'manage_terms' => 'manage_product_categories',
            'edit_terms' => 'edit_product_categories',
            'delete_terms' => 'delete_product_categories',
            'assign_terms' => 'assign_product_categories'
        ]
    ];
    
    register_taxonomy('product_category', ['product'], $args);
}
add_action('init', 'register_product_category');

// Get Terms
$terms = get_terms([
    'taxonomy' => 'product_category',
    'hide_empty' => false
]);

foreach ($terms as $term) {
    echo $term->name;
    echo $term->slug;
    echo $term->description;
    echo $term->count;  // Number of posts
}

// Get Terms for Post
$terms = get_the_terms($post_id, 'product_category');
if ($terms && !is_wp_error($terms)) {
    foreach ($terms as $term) {
        echo $term->name;
    }
}

// Get Posts by Taxonomy
$query = new WP_Query([
    'post_type' => 'product',
    'tax_query' => [
        [
            'taxonomy' => 'product_category',
            'field' => 'slug',
            'terms' => 'electronics'
        ]
    ]
]);
```

### Q5: Explain Post Statuses and Transitions

**Answer:**

```php
// Default Post Statuses
// publish, draft, pending, private, trash, auto-draft, inherit (for attachments)

// Register Custom Post Status
function register_custom_post_status() {
    register_post_status('archived', [
        'label' => 'Archived',
        'public' => false,
        'exclude_from_search' => true,
        'show_in_admin_all_list' => true,
        'show_in_admin_status_list' => true,
        'label_count' => _n_noop('Archived <span class="count">(%s)</span>', 'Archived <span class="count">(%s)</span>')
    ]);
}
add_action('init', 'register_custom_post_status');

// Post Status Transitions
add_action('transition_post_status', 'handle_status_change', 10, 3);
function handle_status_change($new_status, $old_status, $post) {
    if ($new_status === 'publish' && $old_status !== 'publish') {
        // Post was just published
        wp_mail('admin@example.com', 'New Post Published', $post->post_title);
    }
}

// Specific Transition Hooks
add_action('draft_to_publish', 'handle_draft_to_publish');
add_action('pending_to_publish', 'handle_pending_to_publish');
add_action('publish_to_trash', 'handle_publish_to_trash');

function handle_draft_to_publish($post) {
    // Post moved from draft to publish
}

// Check Post Status
if (get_post_status($post_id) === 'publish') {
    // Post is published
}

// Change Post Status
wp_update_post([
    'ID' => $post_id,
    'post_status' => 'draft'
]);
```

### Q6: Explain Post Templates and Single Post Display

**Answer:**

```php
// Template Hierarchy for Custom Post Types
// single-{post_type}-{slug}.php
// single-{post_type}.php
// single.php
// singular.php
// index.php

// Example: single-product.php
get_header();
while (have_posts()) {
    the_post();
    ?>
    <article>
        <h1><?php the_title(); ?></h1>
        <?php the_content(); ?>
        <div class="product-meta">
            <p>Price: $<?php echo get_post_meta(get_the_ID(), 'product_price', true); ?></p>
            <?php
            $terms = get_the_terms(get_the_ID(), 'product_category');
            if ($terms) {
                echo '<p>Categories: ';
                foreach ($terms as $term) {
                    echo '<a href="' . get_term_link($term) . '">' . $term->name . '</a> ';
                }
                echo '</p>';
            }
            ?>
        </div>
    </article>
    <?php
}
get_footer();

// Archive Template for Custom Post Type
// archive-{post_type}.php
// archive.php
// index.php

// Example: archive-product.php
get_header();
if (have_posts()) {
    while (have_posts()) {
        the_post();
        ?>
        <div class="product-item">
            <h2><a href="<?php the_permalink(); ?>"><?php the_title(); ?></a></h2>
            <?php the_excerpt(); ?>
        </div>
        <?php
    }
    the_posts_pagination();
}
get_footer();

// Custom Template for Single Post
// In post editor, select "Custom Template" from Template dropdown
// Template file: page-{slug}.php or page-{id}.php
```

### Q7: Explain Post Queries and Performance Optimization

**Answer:**

```php
// Efficient Query with Caching
function get_featured_products() {
    $cache_key = 'featured_products';
    $products = wp_cache_get($cache_key);
    
    if (false === $products) {
        $query = new WP_Query([
            'post_type' => 'product',
            'posts_per_page' => 10,
            'meta_query' => [
                [
                    'key' => 'featured',
                    'value' => 'yes',
                    'compare' => '='
                ]
            ],
            'no_found_rows' => true,  // Skip pagination count (faster)
            'update_post_meta_cache' => false,  // Skip meta cache
            'update_post_term_cache' => false   // Skip term cache
        ]);
        
        $products = $query->posts;
        wp_cache_set($cache_key, $products, '', 3600);  // Cache for 1 hour
    }
    
    return $products;
}

// Pre-get Posts (Modify Main Query)
function modify_main_query($query) {
    if (!is_admin() && $query->is_main_query()) {
        if (is_post_type_archive('product')) {
            $query->set('posts_per_page', 20);
            $query->set('meta_key', 'featured');
            $query->set('orderby', 'meta_value');
            $query->set('order', 'DESC');
        }
    }
}
add_action('pre_get_posts', 'modify_main_query');

// Query Posts with Transients
function get_recent_products() {
    $transient_key = 'recent_products';
    $products = get_transient($transient_key);
    
    if (false === $products) {
        $products = get_posts([
            'post_type' => 'product',
            'posts_per_page' => 5,
            'orderby' => 'date',
            'order' => 'DESC'
        ]);
        set_transient($transient_key, $products, HOUR_IN_SECONDS);
    }
    
    return $products;
}
```

