# jQuery AJAX (Synchronous & Asynchronous) Interview Questions

## 1. jQuery AJAX Fundamentals

### Q1: Explain jQuery AJAX Methods: $.ajax(), $.get(), $.post()

**Answer:**

```javascript
// $.ajax() - Most Flexible
$.ajax({
    url: '/api/users',
    method: 'GET',
    dataType: 'json',
    success: function(response) {
        console.log(response);
    },
    error: function(xhr, status, error) {
        console.error('Error:', error);
    },
    complete: function() {
        console.log('Request completed');
    }
});

// $.get() - Shorthand for GET
$.get('/api/users', function(data) {
    console.log(data);
})
.done(function(data) {
    console.log('Success:', data);
})
.fail(function(xhr, status, error) {
    console.error('Error:', error);
})
.always(function() {
    console.log('Always executed');
});

// $.post() - Shorthand for POST
$.post('/api/users', {
    name: 'John',
    email: 'john@example.com'
}, function(data) {
    console.log(data);
});

// With Promise
$.post('/api/users', { name: 'John' })
    .done(function(data) {
        console.log('Success:', data);
    })
    .fail(function(xhr) {
        console.error('Error:', xhr.responseText);
    });
```

### Q2: Explain Synchronous vs Asynchronous AJAX

**Answer:**

```javascript
// ASYNCHRONOUS (Default) - Non-blocking
$.ajax({
    url: '/api/users',
    method: 'GET',
    async: true,  // Default
    success: function(data) {
        console.log('Data received:', data);
    }
});
console.log('This executes immediately, before AJAX completes');

// SYNCHRONOUS - Blocking (Deprecated, but still works)
$.ajax({
    url: '/api/users',
    method: 'GET',
    async: false,  // Synchronous
    success: function(data) {
        console.log('Data received:', data);
    }
});
console.log('This executes AFTER AJAX completes');

// ⚠️ WARNING: Synchronous requests are deprecated
// They block the browser UI and can cause poor user experience
// Use async/await or promises instead

// Modern Approach with Promises (Asynchronous)
async function fetchUsers() {
    try {
        const response = await $.ajax({
            url: '/api/users',
            method: 'GET'
        });
        console.log('Users:', response);
        return response;
    } catch (error) {
        console.error('Error:', error);
    }
}

fetchUsers();
console.log('This executes immediately');
```

### Q3: Explain AJAX with Promises and async/await

**Answer:**

```javascript
// jQuery AJAX returns a Promise-like object (jqXHR)
$.ajax({
    url: '/api/users',
    method: 'GET'
})
.then(function(data) {
    console.log('Success:', data);
    return $.ajax({
        url: '/api/posts',
        method: 'GET'
    });
})
.then(function(posts) {
    console.log('Posts:', posts);
})
.catch(function(error) {
    console.error('Error:', error);
});

// Using async/await with jQuery
async function loadData() {
    try {
        // Sequential requests
        const users = await $.ajax({
            url: '/api/users',
            method: 'GET'
        });
        console.log('Users loaded:', users);
        
        const posts = await $.ajax({
            url: '/api/posts',
            method: 'GET'
        });
        console.log('Posts loaded:', posts);
        
        return { users, posts };
    } catch (error) {
        console.error('Error loading data:', error);
        throw error;
    }
}

// Parallel requests with Promise.all
async function loadDataParallel() {
    try {
        const [users, posts, comments] = await Promise.all([
            $.ajax({ url: '/api/users', method: 'GET' }),
            $.ajax({ url: '/api/posts', method: 'GET' }),
            $.ajax({ url: '/api/comments', method: 'GET' })
        ]);
        
        console.log('All data loaded:', { users, posts, comments });
        return { users, posts, comments };
    } catch (error) {
        console.error('Error:', error);
    }
}
```

### Q4: Explain AJAX Error Handling

**Answer:**

```javascript
// Error Handling with $.ajax()
$.ajax({
    url: '/api/users',
    method: 'GET',
    success: function(data) {
        console.log('Success:', data);
    },
    error: function(xhr, status, error) {
        console.error('Status:', status);
        console.error('Error:', error);
        console.error('Response:', xhr.responseText);
        console.error('Status Code:', xhr.status);
        
        // Handle different status codes
        if (xhr.status === 404) {
            console.error('Resource not found');
        } else if (xhr.status === 500) {
            console.error('Server error');
        } else if (xhr.status === 401) {
            console.error('Unauthorized');
            window.location.href = '/login';
        }
    },
    statusCode: {
        404: function() {
            alert('Page not found');
        },
        500: function() {
            alert('Server error');
        },
        401: function() {
            alert('Unauthorized');
        }
    }
});

// Error Handling with Promises
$.ajax({
    url: '/api/users',
    method: 'GET'
})
.done(function(data) {
    console.log('Success:', data);
})
.fail(function(xhr, status, error) {
    if (xhr.status === 0) {
        console.error('Network error');
    } else if (xhr.status === 404) {
        console.error('Not found');
    } else if (xhr.status >= 500) {
        console.error('Server error');
    }
})
.always(function() {
    console.log('Request completed');
});

// Error Handling with async/await
async function fetchWithErrorHandling() {
    try {
        const response = await $.ajax({
            url: '/api/users',
            method: 'GET'
        });
        return response;
    } catch (xhr) {
        if (xhr.status === 404) {
            throw new Error('Resource not found');
        } else if (xhr.status === 500) {
            throw new Error('Server error');
        } else {
            throw new Error('Request failed: ' + xhr.statusText);
        }
    }
}
```

### Q5: Explain AJAX with CSRF Token (Laravel)

**Answer:

```javascript
// Method 1: Include CSRF token in meta tag
// In blade template
<meta name="csrf-token" content="{{ csrf_token() }}">

// In JavaScript
$.ajaxSetup({
    headers: {
        'X-CSRF-TOKEN': $('meta[name="csrf-token"]').attr('content')
    }
});

// Now all AJAX requests include CSRF token
$.ajax({
    url: '/api/users',
    method: 'POST',
    data: { name: 'John' }
});

// Method 2: Include in each request
$.ajax({
    url: '/api/users',
    method: 'POST',
    headers: {
        'X-CSRF-TOKEN': $('meta[name="csrf-token"]').attr('content')
    },
    data: { name: 'John' }
});

// Method 3: Include in form data
$.ajax({
    url: '/api/users',
    method: 'POST',
    data: {
        _token: $('meta[name="csrf-token"]').attr('content'),
        name: 'John',
        email: 'john@example.com'
    }
});

// Laravel Blade Helper
$.ajax({
    url: '/api/users',
    method: 'POST',
    data: {
        _token: '{{ csrf_token() }}',
        name: 'John'
    }
});
```

### Q6: Explain AJAX File Upload

**Answer:**

```javascript
// HTML
<input type="file" id="fileInput" multiple>

// JavaScript - FormData
$('#fileInput').on('change', function() {
    const formData = new FormData();
    const files = this.files;
    
    for (let i = 0; i < files.length; i++) {
        formData.append('files[]', files[i]);
    }
    
    formData.append('_token', $('meta[name="csrf-token"]').attr('content'));
    
    $.ajax({
        url: '/api/upload',
        method: 'POST',
        data: formData,
        processData: false,  // Important!
        contentType: false,   // Important!
        xhr: function() {
            const xhr = new window.XMLHttpRequest();
            
            // Upload progress
            xhr.upload.addEventListener('progress', function(e) {
                if (e.lengthComputable) {
                    const percentComplete = (e.loaded / e.total) * 100;
                    console.log('Upload progress:', percentComplete + '%');
                    $('#progressBar').css('width', percentComplete + '%');
                }
            }, false);
            
            return xhr;
        },
        success: function(response) {
            console.log('Upload successful:', response);
        },
        error: function(xhr, status, error) {
            console.error('Upload failed:', error);
        }
    });
});

// Laravel Controller
public function upload(Request $request)
{
    $request->validate([
        'files.*' => 'required|file|max:10240',  // 10MB max
    ]);
    
    $uploadedFiles = [];
    
    foreach ($request->file('files') as $file) {
        $path = $file->store('uploads');
        $uploadedFiles[] = $path;
    }
    
    return response()->json([
        'success' => true,
        'files' => $uploadedFiles
    ]);
}
```

### Q7: Explain AJAX Polling and Long Polling

**Answer:**

```javascript
// Simple Polling - Check every X seconds
function pollData() {
    $.ajax({
        url: '/api/notifications',
        method: 'GET',
        success: function(data) {
            updateNotifications(data);
        },
        complete: function() {
            // Poll again after 5 seconds
            setTimeout(pollData, 5000);
        }
    });
}

// Start polling
pollData();

// Long Polling - Server holds request until data available
function longPoll() {
    $.ajax({
        url: '/api/notifications/poll',
        method: 'GET',
        timeout: 30000,  // 30 seconds timeout
        success: function(data) {
            updateNotifications(data);
            // Immediately poll again
            longPoll();
        },
        error: function(xhr, status, error) {
            if (status === 'timeout') {
                // Timeout is expected, poll again
                longPoll();
            } else {
                // Real error, wait before retrying
                setTimeout(longPoll, 5000);
            }
        }
    });
}

// Laravel Controller for Long Polling
public function pollNotifications(Request $request)
{
    $startTime = time();
    $timeout = 25;  // 25 seconds
    
    while (time() - $startTime < $timeout) {
        $notifications = Notification::where('user_id', auth()->id())
            ->where('read', false)
            ->where('created_at', '>', $request->last_check)
            ->get();
        
        if ($notifications->count() > 0) {
            return response()->json($notifications);
        }
        
        // Sleep for 1 second before checking again
        sleep(1);
    }
    
    // Timeout - return empty
    return response()->json([]);
}
```

### Q8: Explain AJAX with Loading States and User Feedback

**Answer:**

```javascript
// Show loading spinner during AJAX
function makeRequest() {
    // Show loading
    $('#loadingSpinner').show();
    $('#submitButton').prop('disabled', true);
    
    $.ajax({
        url: '/api/users',
        method: 'POST',
        data: { name: 'John' },
        beforeSend: function() {
            // Additional setup before request
            console.log('Sending request...');
        },
        success: function(data) {
            $('#successMessage').text('Success!').show();
            setTimeout(() => $('#successMessage').hide(), 3000);
        },
        error: function(xhr, status, error) {
            $('#errorMessage').text('Error: ' + error).show();
        },
        complete: function() {
            // Always hide loading
            $('#loadingSpinner').hide();
            $('#submitButton').prop('disabled', false);
        }
    });
}

// Global AJAX Loading Handler
$(document).ajaxStart(function() {
    $('#globalLoader').show();
}).ajaxStop(function() {
    $('#globalLoader').hide();
}).ajaxError(function(event, xhr, settings, error) {
    console.error('AJAX Error:', error);
    showNotification('An error occurred. Please try again.', 'error');
});

// Progress Bar for File Upload
function uploadWithProgress(file) {
    const formData = new FormData();
    formData.append('file', file);
    formData.append('_token', $('meta[name="csrf-token"]').attr('content'));
    
    $.ajax({
        url: '/api/upload',
        method: 'POST',
        data: formData,
        processData: false,
        contentType: false,
        xhr: function() {
            const xhr = new window.XMLHttpRequest();
            
            xhr.upload.addEventListener('progress', function(e) {
                if (e.lengthComputable) {
                    const percent = Math.round((e.loaded / e.total) * 100);
                    $('#progressBar').css('width', percent + '%');
                    $('#progressText').text(percent + '%');
                }
            });
            
            return xhr;
        },
        success: function(response) {
            showNotification('Upload successful!', 'success');
            $('#progressBar').css('width', '0%');
        },
        error: function() {
            showNotification('Upload failed!', 'error');
        }
    });
}
```

### Q9: Explain AJAX Caching and Cache Control

**Answer:**

```javascript
// Disable Caching for AJAX Requests
$.ajax({
    url: '/api/users',
    method: 'GET',
    cache: false,  // Add timestamp to URL
    success: function(data) {
        console.log(data);
    }
});

// Or manually add timestamp
$.ajax({
    url: '/api/users?_=' + new Date().getTime(),
    method: 'GET',
    success: function(data) {
        console.log(data);
    }
});

// Global AJAX Cache Setting
$.ajaxSetup({
    cache: false
});

// Conditional Caching
function fetchData(useCache = true) {
    const cacheKey = 'users_data';
    const cached = sessionStorage.getItem(cacheKey);
    
    if (useCache && cached) {
        const data = JSON.parse(cached);
        const cacheTime = data.timestamp;
        const now = Date.now();
        
        // Use cache if less than 5 minutes old
        if (now - cacheTime < 5 * 60 * 1000) {
            return Promise.resolve(data.data);
        }
    }
    
    return $.ajax({
        url: '/api/users',
        method: 'GET',
        cache: false
    }).then(function(data) {
        // Store in cache
        sessionStorage.setItem(cacheKey, JSON.stringify({
            data: data,
            timestamp: Date.now()
        }));
        return data;
    });
}
```

### Q10: Explain AJAX Abort and Request Cancellation

**Answer:**

```javascript
// Store jqXHR object to abort later
let currentRequest = null;

function searchUsers(query) {
    // Abort previous request if exists
    if (currentRequest) {
        currentRequest.abort();
    }
    
    currentRequest = $.ajax({
        url: '/api/users/search',
        method: 'GET',
        data: { q: query },
        success: function(data) {
            displayResults(data);
        },
        error: function(xhr, status, error) {
            if (status !== 'abort') {
                console.error('Error:', error);
            }
        },
        complete: function() {
            currentRequest = null;
        }
    });
}

// Abort on button click
$('#cancelButton').on('click', function() {
    if (currentRequest) {
        currentRequest.abort();
        console.log('Request cancelled');
    }
});

// Multiple Requests Management
class RequestManager {
    constructor() {
        this.requests = new Map();
    }
    
    add(key, request) {
        // Cancel existing request with same key
        if (this.requests.has(key)) {
            this.requests.get(key).abort();
        }
        this.requests.set(key, request);
        
        // Clean up on completion
        request.always(() => {
            this.requests.delete(key);
        });
    }
    
    cancel(key) {
        if (this.requests.has(key)) {
            this.requests.get(key).abort();
            this.requests.delete(key);
        }
    }
    
    cancelAll() {
        this.requests.forEach(request => request.abort());
        this.requests.clear();
    }
}

const requestManager = new RequestManager();

// Usage
const request = $.ajax({ url: '/api/users', method: 'GET' });
requestManager.add('users', request);
```

