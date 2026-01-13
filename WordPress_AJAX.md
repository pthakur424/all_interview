# WordPress AJAX Interview Questions

## 1. WordPress AJAX Fundamentals

### Q1: Explain WordPress AJAX: wp_ajax and wp_ajax_nopriv

**Answer:**

```php
// Logged-in Users AJAX
add_action('wp_ajax_my_action', 'my_ajax_handler');
function my_ajax_handler() {
    // Verify nonce
    check_ajax_referer('my_nonce', 'nonce');
    
    // Get data
    $data = $_POST['data'];
    
    // Process
    $result = process_data($data);
    
    // Return JSON
    wp_send_json_success($result);
    // Or
    wp_send_json_error('Error message');
}

// Non-logged-in Users AJAX
add_action('wp_ajax_nopriv_my_action', 'my_ajax_handler');

// Both logged-in and non-logged-in
add_action('wp_ajax_my_action', 'my_ajax_handler');
add_action('wp_ajax_nopriv_my_action', 'my_ajax_handler');

// JavaScript (jQuery)
jQuery(document).ready(function($) {
    $('#my-button').on('click', function(e) {
        e.preventDefault();
        
        $.ajax({
            url: myAjax.ajaxurl,  // or myAjax.url for REST API
            type: 'POST',
            data: {
                action: 'my_action',
                nonce: myAjax.nonce,
                data: 'some data'
            },
            success: function(response) {
                if (response.success) {
                    console.log(response.data);
                } else {
                    console.error(response.data);
                }
            },
            error: function(xhr, status, error) {
                console.error('AJAX Error:', error);
            }
        });
    });
});

// Localize Script (in functions.php or plugin)
function enqueue_ajax_scripts() {
    wp_enqueue_script('my-ajax-script', get_template_directory_uri() . '/js/ajax.js', ['jquery'], '1.0', true);
    
    wp_localize_script('my-ajax-script', 'myAjax', [
        'ajaxurl' => admin_url('admin-ajax.php'),
        'nonce' => wp_create_nonce('my_nonce')
    ]);
}
add_action('wp_enqueue_scripts', 'enqueue_ajax_scripts');
```

### Q2: Explain WordPress AJAX with REST API

**Answer:**

```php
// Register REST API Route
add_action('rest_api_init', 'register_custom_rest_routes');
function register_custom_rest_routes() {
    register_rest_route('myplugin/v1', '/data', [
        'methods' => 'POST',
        'callback' => 'handle_rest_request',
        'permission_callback' => function() {
            return current_user_can('edit_posts');
        },
        'args' => [
            'data' => [
                'required' => true,
                'type' => 'string',
                'validate_callback' => function($param) {
                    return !empty($param);
                }
            ]
        ]
    ]);
    
    // Public endpoint
    register_rest_route('myplugin/v1', '/public', [
        'methods' => 'GET',
        'callback' => 'handle_public_request',
        'permission_callback' => '__return_true'
    ]);
}

function handle_rest_request($request) {
    $data = $request->get_param('data');
    
    // Process data
    $result = process_data($data);
    
    return new WP_REST_Response([
        'success' => true,
        'data' => $result
    ], 200);
}

function handle_public_request($request) {
    $posts = get_posts([
        'posts_per_page' => 10,
        'post_status' => 'publish'
    ]);
    
    return new WP_REST_Response($posts, 200);
}

// JavaScript
jQuery(document).ready(function($) {
    $.ajax({
        url: myAjax.url + '/myplugin/v1/data',
        method: 'POST',
        beforeSend: function(xhr) {
            xhr.setRequestHeader('X-WP-Nonce', myAjax.nonce);
        },
        data: {
            data: 'some data'
        },
        success: function(response) {
            console.log(response);
        }
    });
});

// Localize with REST API URL
wp_localize_script('my-ajax-script', 'myAjax', [
    'url' => rest_url('myplugin/v1'),
    'nonce' => wp_create_nonce('wp_rest')
]);
```

### Q3: Explain AJAX File Upload in WordPress

**Answer:**

```php
// Handle AJAX File Upload
add_action('wp_ajax_upload_file', 'handle_file_upload');
add_action('wp_ajax_nopriv_upload_file', 'handle_file_upload');

function handle_file_upload() {
    check_ajax_referer('upload_nonce', 'nonce');
    
    if (!function_exists('wp_handle_upload')) {
        require_once(ABSPATH . 'wp-admin/includes/file.php');
    }
    
    $uploadedfile = $_FILES['file'];
    $upload_overrides = ['test_form' => false];
    
    $movefile = wp_handle_upload($uploadedfile, $upload_overrides);
    
    if ($movefile && !isset($movefile['error'])) {
        // Create attachment
        $attachment = [
            'post_mime_type' => $movefile['type'],
            'post_title' => sanitize_file_name($movefile['file']),
            'post_content' => '',
            'post_status' => 'inherit'
        ];
        
        $attach_id = wp_insert_attachment($attachment, $movefile['file']);
        
        require_once(ABSPATH . 'wp-admin/includes/image.php');
        $attach_data = wp_generate_attachment_metadata($attach_id, $movefile['file']);
        wp_update_attachment_metadata($attach_id, $attach_data);
        
        wp_send_json_success([
            'attachment_id' => $attach_id,
            'url' => wp_get_attachment_url($attach_id)
        ]);
    } else {
        wp_send_json_error($movefile['error']);
    }
}

// JavaScript
jQuery(document).ready(function($) {
    $('#file-input').on('change', function(e) {
        var file = this.files[0];
        var formData = new FormData();
        formData.append('file', file);
        formData.append('action', 'upload_file');
        formData.append('nonce', myAjax.nonce);
        
        $.ajax({
            url: myAjax.ajaxurl,
            type: 'POST',
            data: formData,
            processData: false,
            contentType: false,
            xhr: function() {
                var xhr = new window.XMLHttpRequest();
                xhr.upload.addEventListener('progress', function(e) {
                    if (e.lengthComputable) {
                        var percent = (e.loaded / e.total) * 100;
                        $('#progress-bar').css('width', percent + '%');
                    }
                }, false);
                return xhr;
            },
            success: function(response) {
                if (response.success) {
                    console.log('File uploaded:', response.data.url);
                }
            }
        });
    });
});
```

### Q4: Explain AJAX Pagination and Infinite Scroll

**Answer:**

```php
// AJAX Pagination Handler
add_action('wp_ajax_load_posts', 'ajax_load_posts');
add_action('wp_ajax_nopriv_load_posts', 'ajax_load_posts');

function ajax_load_posts() {
    $page = isset($_POST['page']) ? intval($_POST['page']) : 1;
    $posts_per_page = isset($_POST['posts_per_page']) ? intval($_POST['posts_per_page']) : 10;
    
    $args = [
        'post_type' => 'post',
        'posts_per_page' => $posts_per_page,
        'paged' => $page,
        'post_status' => 'publish'
    ];
    
    $query = new WP_Query($args);
    
    if ($query->have_posts()) {
        ob_start();
        while ($query->have_posts()) {
            $query->the_post();
            get_template_part('template-parts/content', 'post');
        }
        wp_reset_postdata();
        $html = ob_get_clean();
        
        wp_send_json_success([
            'html' => $html,
            'max_pages' => $query->max_num_pages,
            'current_page' => $page
        ]);
    } else {
        wp_send_json_error('No more posts');
    }
}

// JavaScript - Infinite Scroll
jQuery(document).ready(function($) {
    var page = 1;
    var maxPages = parseInt($('#max-pages').data('max'));
    var loading = false;
    
    $(window).scroll(function() {
        if ($(window).scrollTop() + $(window).height() >= $(document).height() - 200) {
            if (!loading && page < maxPages) {
                loading = true;
                $('#loading').show();
                
                $.ajax({
                    url: myAjax.ajaxurl,
                    type: 'POST',
                    data: {
                        action: 'load_posts',
                        page: page + 1,
                        posts_per_page: 10
                    },
                    success: function(response) {
                        if (response.success) {
                            $('#posts-container').append(response.data.html);
                            page++;
                            maxPages = response.data.max_pages;
                        }
                    },
                    complete: function() {
                        loading = false;
                        $('#loading').hide();
                    }
                });
            }
        }
    });
});
```

### Q5: Explain AJAX Form Submission

**Answer:**

```php
// Handle AJAX Form Submission
add_action('wp_ajax_contact_form', 'handle_contact_form');
add_action('wp_ajax_nopriv_contact_form', 'handle_contact_form');

function handle_contact_form() {
    check_ajax_referer('contact_form_nonce', 'nonce');
    
    // Validate
    $name = sanitize_text_field($_POST['name']);
    $email = sanitize_email($_POST['email']);
    $message = sanitize_textarea_field($_POST['message']);
    
    $errors = [];
    
    if (empty($name)) {
        $errors[] = 'Name is required';
    }
    
    if (empty($email) || !is_email($email)) {
        $errors[] = 'Valid email is required';
    }
    
    if (empty($message)) {
        $errors[] = 'Message is required';
    }
    
    if (!empty($errors)) {
        wp_send_json_error($errors);
    }
    
    // Send email
    $to = get_option('admin_email');
    $subject = 'New Contact Form Submission';
    $body = "Name: $name\nEmail: $email\nMessage: $message";
    $headers = ['Content-Type: text/html; charset=UTF-8'];
    
    $sent = wp_mail($to, $subject, $body, $headers);
    
    if ($sent) {
        wp_send_json_success('Message sent successfully');
    } else {
        wp_send_json_error('Failed to send message');
    }
}

// JavaScript
jQuery(document).ready(function($) {
    $('#contact-form').on('submit', function(e) {
        e.preventDefault();
        
        var formData = {
            action: 'contact_form',
            nonce: myAjax.nonce,
            name: $('#name').val(),
            email: $('#email').val(),
            message: $('#message').val()
        };
        
        $.ajax({
            url: myAjax.ajaxurl,
            type: 'POST',
            data: formData,
            beforeSend: function() {
                $('#submit-btn').prop('disabled', true).text('Sending...');
            },
            success: function(response) {
                if (response.success) {
                    $('#form-message').html('<div class="success">' + response.data + '</div>');
                    $('#contact-form')[0].reset();
                } else {
                    var errors = '<ul>';
                    $.each(response.data, function(index, error) {
                        errors += '<li>' + error + '</li>';
                    });
                    errors += '</ul>';
                    $('#form-message').html('<div class="error">' + errors + '</div>');
                }
            },
            complete: function() {
                $('#submit-btn').prop('disabled', false).text('Submit');
            }
        });
    });
});
```

