# PHP Arrays & Strings Interview Questions for 10+ Years Experience

## 1. Advanced Array Operations

### Q1: Explain Array Functions: array_map, array_filter, array_reduce, array_walk

**Answer:**

```php
// array_map - Apply callback to each element
$numbers = [1, 2, 3, 4, 5];
$squared = array_map(fn($n) => $n * $n, $numbers);
// Result: [1, 4, 9, 16, 25]

// array_filter - Filter elements
$even = array_filter($numbers, fn($n) => $n % 2 === 0);
// Result: [2, 4] (keys preserved)

// array_reduce - Reduce to single value
$sum = array_reduce($numbers, fn($carry, $item) => $carry + $item, 0);
// Result: 15

// array_walk - Modify array in place
array_walk($numbers, function(&$value, $key) {
    $value *= 2;
});
// Result: [2, 4, 6, 8, 10]
```

### Q2: Explain Array Splice, Slice, Chunk, and Merge Operations

**Answer:**

```php
// array_splice - Remove/replace elements
$arr = [1, 2, 3, 4, 5];
array_splice($arr, 2, 2, [10, 11]);
// Result: [1, 2, 10, 11, 5] - Replaces 2 elements from index 2

// array_slice - Extract portion
$arr = [1, 2, 3, 4, 5];
$slice = array_slice($arr, 1, 3);
// Result: [2, 3, 4]

// array_chunk - Split into chunks
$arr = [1, 2, 3, 4, 5, 6];
$chunks = array_chunk($arr, 2);
// Result: [[1, 2], [3, 4], [5, 6]]

// array_merge vs +
$arr1 = ['a' => 1, 'b' => 2];
$arr2 = ['b' => 3, 'c' => 4];
$merged = array_merge($arr1, $arr2);
// Result: ['a' => 1, 'b' => 3, 'c' => 4] - Values overwritten
$union = $arr1 + $arr2;
// Result: ['a' => 1, 'b' => 2, 'c' => 4] - First array values preserved
```

### Q3: Explain Array Sorting: usort, uasort, uksort, and Multi-dimensional Sorting

**Answer:**

```php
// usort - Sort by value using callback
$users = [
    ['name' => 'John', 'age' => 30],
    ['name' => 'Jane', 'age' => 25],
    ['name' => 'Bob', 'age' => 35]
];

usort($users, fn($a, $b) => $a['age'] <=> $b['age']);
// Sorts by age ascending

// uasort - Sort by value, preserve keys
uasort($users, fn($a, $b) => $a['age'] <=> $b['age']);

// uksort - Sort by keys
uksort($users, fn($a, $b) => strcmp($a, $b));

// Multi-dimensional sorting
array_multisort(
    array_column($users, 'age'), SORT_ASC,
    array_column($users, 'name'), SORT_ASC,
    $users
);
```

### Q4: Explain Array Search and Key Operations

**Answer:**

```php
// array_search - Find key by value
$arr = ['a' => 1, 'b' => 2, 'c' => 3];
$key = array_search(2, $arr);  // Returns 'b'

// in_array - Check if value exists
$exists = in_array(2, $arr);  // true

// array_key_exists - Check if key exists
$exists = array_key_exists('b', $arr);  // true

// isset vs array_key_exists
$arr = ['a' => null];
isset($arr['a']);  // false (null values)
array_key_exists('a', $arr);  // true

// array_keys - Get all keys
$keys = array_keys($arr);  // ['a', 'b', 'c']

// array_values - Get all values
$values = array_values($arr);  // [1, 2, 3]
```

### Q5: Explain Array Column, Combine, Flip, and Unique Operations

**Answer:**

```php
// array_column - Extract column from multi-dimensional array
$users = [
    ['id' => 1, 'name' => 'John'],
    ['id' => 2, 'name' => 'Jane']
];
$names = array_column($users, 'name');
// Result: ['John', 'Jane']

// array_combine - Create array from keys and values
$keys = ['a', 'b', 'c'];
$values = [1, 2, 3];
$combined = array_combine($keys, $values);
// Result: ['a' => 1, 'b' => 2, 'c' => 3]

// array_flip - Exchange keys and values
$arr = ['a' => 1, 'b' => 2];
$flipped = array_flip($arr);
// Result: [1 => 'a', 2 => 'b']

// array_unique - Remove duplicates
$arr = [1, 2, 2, 3, 3, 3];
$unique = array_unique($arr);
// Result: [1, 2, 3] (keys preserved)
```

## 2. Advanced String Operations

### Q6: Explain String Functions: preg_match, preg_replace, preg_split

**Answer:**

```php
// preg_match - Pattern matching
$email = "user@example.com";
if (preg_match('/^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/', $email)) {
    echo "Valid email";
}

// preg_match_all - Find all matches
$text = "The year is 2024 and 2025 is coming";
preg_match_all('/\d{4}/', $text, $matches);
// $matches[0] = ['2024', '2025']

// preg_replace - Replace pattern
$text = "Hello World";
$result = preg_replace('/World/', 'PHP', $text);
// Result: "Hello PHP"

// preg_replace_callback - Replace with callback
$text = "Price: $100";
$result = preg_replace_callback('/\$(\d+)/', function($matches) {
    return '€' . ($matches[1] * 0.85);
}, $text);

// preg_split - Split by pattern
$text = "apple,banana;orange:grape";
$fruits = preg_split('/[,;:]/', $text);
// Result: ['apple', 'banana', 'orange', 'grape']
```

### Q7: Explain String Manipulation: substr, strpos, str_replace, explode/implode

**Answer:**

```php
// substr - Extract substring
$text = "Hello World";
$sub = substr($text, 0, 5);  // "Hello"
$sub = substr($text, -5);   // "World" (from end)

// strpos - Find position
$pos = strpos($text, "World");  // 6
$pos = strpos($text, "world");  // false (case-sensitive)
$pos = stripos($text, "world"); // 6 (case-insensitive)

// str_replace - Replace string
$text = "Hello World";
$result = str_replace("World", "PHP", $text);
// Result: "Hello PHP"

// Multiple replacements
$result = str_replace(['Hello', 'World'], ['Hi', 'PHP'], $text);

// strtr - Character/string translation
$text = "Hello World";
$result = strtr($text, 'HW', 'hw');  // "hello world"

// explode - Split string
$text = "apple,banana,orange";
$fruits = explode(',', $text);
// Result: ['apple', 'banana', 'orange']

// implode - Join array
$fruits = ['apple', 'banana', 'orange'];
$text = implode(', ', $fruits);
// Result: "apple, banana, orange"
```

### Q8: Explain String Encoding: mb_string Functions and UTF-8 Handling

**Answer:**

```php
// Always use mb_* functions for multi-byte strings
$text = "こんにちは世界";

// strlen vs mb_strlen
strlen($text);      // Wrong: counts bytes, not characters
mb_strlen($text);   // Correct: counts characters

// substr vs mb_substr
substr($text, 0, 5);     // Wrong: may break multi-byte characters
mb_substr($text, 0, 5);  // Correct: handles multi-byte

// mb_strpos - Multi-byte safe position
$pos = mb_strpos($text, "世界");

// mb_convert_encoding - Convert encoding
$utf8 = mb_convert_encoding($text, 'UTF-8', 'ISO-8859-1');

// mb_detect_encoding - Detect encoding
$encoding = mb_detect_encoding($text, ['UTF-8', 'ISO-8859-1'], true);
```

### Q9: Explain String Formatting: sprintf, printf, number_format

**Answer:**

```php
// sprintf - Format string
$name = "John";
$age = 30;
$text = sprintf("Name: %s, Age: %d", $name, $age);
// Result: "Name: John, Age: 30"

// Advanced formatting
$price = 1234.5678;
$formatted = sprintf("Price: $%.2f", $price);
// Result: "Price: $1234.57"

// printf - Print formatted (same as sprintf but outputs directly)
printf("Name: %s, Age: %d", $name, $age);

// number_format - Format numbers
$number = 1234567.89;
echo number_format($number, 2, '.', ',');  // "1,234,567.89"
echo number_format($number, 2, ',', '.');  // "1.234.567,89" (European)
```

### Q10: Explain String Comparison and Validation

**Answer:**

```php
// strcmp - Binary safe comparison
strcmp("apple", "apple");   // 0 (equal)
strcmp("apple", "banana");  // -1 (less than)
strcmp("banana", "apple");  // 1 (greater than)

// strcasecmp - Case-insensitive comparison
strcasecmp("Apple", "apple");  // 0

// strncmp - Compare first n characters
strncmp("apple", "application", 3);  // 0 (first 3 chars match)

// Similar text - Calculate similarity
similar_text("Hello", "Hallo", $percent);
// $percent = 80 (80% similar)

// levenshtein - Calculate edit distance
$distance = levenshtein("kitten", "sitting");
// Result: 3 (3 edits needed)

// Validation functions
filter_var("user@example.com", FILTER_VALIDATE_EMAIL);
filter_var("https://example.com", FILTER_VALIDATE_URL);
filter_var("192.168.1.1", FILTER_VALIDATE_IP);
```

## 3. Logical Problems

### Q11: Find the most frequent element in an array

**Answer:**

```php
function findMostFrequent(array $arr) {
    $counts = array_count_values($arr);
    arsort($counts);
    return array_key_first($counts);
}

// Or using array_reduce
function findMostFrequent(array $arr) {
    $counts = array_reduce($arr, function($carry, $item) {
        $carry[$item] = ($carry[$item] ?? 0) + 1;
        return $carry;
    }, []);
    
    return array_search(max($counts), $counts);
}
```

### Q12: Check if two strings are anagrams

**Answer:**

```php
function areAnagrams(string $str1, string $str2): bool {
    $str1 = str_replace(' ', '', strtolower($str1));
    $str2 = str_replace(' ', '', strtolower($str2));
    
    if (strlen($str1) !== strlen($str2)) {
        return false;
    }
    
    $arr1 = str_split($str1);
    $arr2 = str_split($str2);
    
    sort($arr1);
    sort($arr2);
    
    return $arr1 === $arr2;
}

// Or using array_count_values
function areAnagrams(string $str1, string $str2): bool {
    $str1 = str_replace(' ', '', strtolower($str1));
    $str2 = str_replace(' ', '', strtolower($str2));
    
    return array_count_values(str_split($str1)) === 
           array_count_values(str_split($str2));
}
```

### Q13: Find all pairs in array that sum to target

**Answer:**

```php
function findPairs(array $arr, int $target): array {
    $pairs = [];
    $seen = [];
    
    foreach ($arr as $num) {
        $complement = $target - $num;
        if (isset($seen[$complement])) {
            $pairs[] = [$complement, $num];
        }
        $seen[$num] = true;
    }
    
    return $pairs;
}

// Example
$arr = [2, 7, 11, 15, 3, 6];
$target = 9;
$pairs = findPairs($arr, $target);
// Result: [[2, 7], [3, 6]]
```

### Q14: Group anagrams together

**Answer:**

```php
function groupAnagrams(array $words): array {
    $groups = [];
    
    foreach ($words as $word) {
        $key = str_split($word);
        sort($key);
        $key = implode('', $key);
        
        if (!isset($groups[$key])) {
            $groups[$key] = [];
        }
        $groups[$key][] = $word;
    }
    
    return array_values($groups);
}

// Example
$words = ["eat", "tea", "tan", "ate", "nat", "bat"];
$result = groupAnagrams($words);
// Result: [["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]
```

### Q15: Find longest common prefix in array of strings

**Answer:**

```php
function longestCommonPrefix(array $strings): string {
    if (empty($strings)) {
        return '';
    }
    
    $prefix = $strings[0];
    
    for ($i = 1; $i < count($strings); $i++) {
        while (strpos($strings[$i], $prefix) !== 0) {
            $prefix = substr($prefix, 0, -1);
            if (empty($prefix)) {
                return '';
            }
        }
    }
    
    return $prefix;
}

// Example
$strings = ["flower", "flow", "flight"];
echo longestCommonPrefix($strings);  // "fl"
```

