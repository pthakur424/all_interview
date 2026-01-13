# Logical Reasoning & Problem-Solving Questions

## 1. Algorithm Problems

### Q1: Implement Binary Search

**Answer:**

```php
function binarySearch(array $arr, int $target): int {
    $left = 0;
    $right = count($arr) - 1;
    
    while ($left <= $right) {
        $mid = $left + intval(($right - $left) / 2);
        
        if ($arr[$mid] === $target) {
            return $mid;
        }
        
        if ($arr[$mid] < $target) {
            $left = $mid + 1;
        } else {
            $right = $mid - 1;
        }
    }
    
    return -1;  // Not found
}
```

### Q2: Implement Quick Sort

**Answer:**

```php
function quickSort(array &$arr, int $low = 0, ?int $high = null): void {
    if ($high === null) {
        $high = count($arr) - 1;
    }
    
    if ($low < $high) {
        $pivot = partition($arr, $low, $high);
        quickSort($arr, $low, $pivot - 1);
        quickSort($arr, $pivot + 1, $high);
    }
}

function partition(array &$arr, int $low, int $high): int {
    $pivot = $arr[$high];
    $i = $low - 1;
    
    for ($j = $low; $j < $high; $j++) {
        if ($arr[$j] <= $pivot) {
            $i++;
            [$arr[$i], $arr[$j]] = [$arr[$j], $arr[$i]];
        }
    }
    
    [$arr[$i + 1], $arr[$high]] = [$arr[$high], $arr[$i + 1]];
    return $i + 1;
}
```

### Q3: Find Missing Number in Array

**Answer:**

```php
// Array contains numbers from 1 to n, one is missing
function findMissingNumber(array $arr, int $n): int {
    $expectedSum = $n * ($n + 1) / 2;
    $actualSum = array_sum($arr);
    return $expectedSum - $actualSum;
}

// Using XOR (more efficient for large numbers)
function findMissingNumberXOR(array $arr, int $n): int {
    $xor1 = 0;
    $xor2 = 0;
    
    for ($i = 1; $i <= $n; $i++) {
        $xor1 ^= $i;
    }
    
    foreach ($arr as $num) {
        $xor2 ^= $num;
    }
    
    return $xor1 ^ $xor2;
}
```

### Q4: Reverse Linked List (PHP Array Implementation)

**Answer:**

```php
class ListNode {
    public $val;
    public $next;
    
    public function __construct($val = 0, $next = null) {
        $this->val = $val;
        $this->next = $next;
    }
}

function reverseList(?ListNode $head): ?ListNode {
    $prev = null;
    $current = $head;
    
    while ($current !== null) {
        $next = $current->next;
        $current->next = $prev;
        $prev = $current;
        $current = $next;
    }
    
    return $prev;
}

// Recursive approach
function reverseListRecursive(?ListNode $head, ?ListNode $prev = null): ?ListNode {
    if ($head === null) {
        return $prev;
    }
    
    $next = $head->next;
    $head->next = $prev;
    
    return reverseListRecursive($next, $head);
}
```

### Q5: Check if String is Palindrome

**Answer:**

```php
function isPalindrome(string $str): bool {
    $str = strtolower(preg_replace('/[^a-z0-9]/', '', $str));
    $left = 0;
    $right = strlen($str) - 1;
    
    while ($left < $right) {
        if ($str[$left] !== $str[$right]) {
            return false;
        }
        $left++;
        $right--;
    }
    
    return true;
}

// Recursive approach
function isPalindromeRecursive(string $str, int $left = 0, ?int $right = null): bool {
    $str = strtolower(preg_replace('/[^a-z0-9]/', '', $str));
    if ($right === null) {
        $right = strlen($str) - 1;
    }
    
    if ($left >= $right) {
        return true;
    }
    
    if ($str[$left] !== $str[$right]) {
        return false;
    }
    
    return isPalindromeRecursive($str, $left + 1, $right - 1);
}
```

### Q6: Find Longest Substring Without Repeating Characters

**Answer:**

```php
function lengthOfLongestSubstring(string $s): int {
    $charMap = [];
    $maxLength = 0;
    $start = 0;
    
    for ($end = 0; $end < strlen($s); $end++) {
        $char = $s[$end];
        
        if (isset($charMap[$char]) && $charMap[$char] >= $start) {
            $start = $charMap[$char] + 1;
        }
        
        $charMap[$char] = $end;
        $maxLength = max($maxLength, $end - $start + 1);
    }
    
    return $maxLength;
}
```

### Q7: Two Sum Problem (Multiple Solutions)

**Answer:**

```php
// Brute Force - O(n²)
function twoSumBrute(array $nums, int $target): array {
    for ($i = 0; $i < count($nums); $i++) {
        for ($j = $i + 1; $j < count($nums); $j++) {
            if ($nums[$i] + $nums[$j] === $target) {
                return [$i, $j];
            }
        }
    }
    return [];
}

// Hash Map - O(n)
function twoSum(array $nums, int $target): array {
    $map = [];
    
    for ($i = 0; $i < count($nums); $i++) {
        $complement = $target - $nums[$i];
        
        if (isset($map[$complement])) {
            return [$map[$complement], $i];
        }
        
        $map[$nums[$i]] = $i;
    }
    
    return [];
}
```

### Q8: Merge Two Sorted Arrays

**Answer:**

```php
function mergeSortedArrays(array $arr1, array $arr2): array {
    $result = [];
    $i = 0;
    $j = 0;
    
    while ($i < count($arr1) && $j < count($arr2)) {
        if ($arr1[$i] <= $arr2[$j]) {
            $result[] = $arr1[$i];
            $i++;
        } else {
            $result[] = $arr2[$j];
            $j++;
        }
    }
    
    // Add remaining elements
    while ($i < count($arr1)) {
        $result[] = $arr1[$i];
        $i++;
    }
    
    while ($j < count($arr2)) {
        $result[] = $arr2[$j];
        $j++;
    }
    
    return $result;
}
```

### Q9: Find Maximum Subarray Sum (Kadane's Algorithm)

**Answer:**

```php
function maxSubArray(array $nums): int {
    $maxSum = $nums[0];
    $currentSum = $nums[0];
    
    for ($i = 1; $i < count($nums); $i++) {
        $currentSum = max($nums[$i], $currentSum + $nums[$i]);
        $maxSum = max($maxSum, $currentSum);
    }
    
    return $maxSum;
}

// With indices
function maxSubArrayWithIndices(array $nums): array {
    $maxSum = $nums[0];
    $currentSum = $nums[0];
    $start = 0;
    $end = 0;
    $tempStart = 0;
    
    for ($i = 1; $i < count($nums); $i++) {
        if ($currentSum < 0) {
            $currentSum = $nums[$i];
            $tempStart = $i;
        } else {
            $currentSum += $nums[$i];
        }
        
        if ($currentSum > $maxSum) {
            $maxSum = $currentSum;
            $start = $tempStart;
            $end = $i;
        }
    }
    
    return ['sum' => $maxSum, 'start' => $start, 'end' => $end];
}
```

### Q10: Implement LRU Cache

**Answer:**

```php
class LRUCache {
    private $capacity;
    private $cache = [];
    private $order = [];
    
    public function __construct(int $capacity) {
        $this->capacity = $capacity;
    }
    
    public function get(int $key): int {
        if (!isset($this->cache[$key])) {
            return -1;
        }
        
        // Move to end (most recently used)
        $this->moveToEnd($key);
        
        return $this->cache[$key];
    }
    
    public function put(int $key, int $value): void {
        if (isset($this->cache[$key])) {
            $this->cache[$key] = $value;
            $this->moveToEnd($key);
            return;
        }
        
        if (count($this->cache) >= $this->capacity) {
            $lru = array_shift($this->order);
            unset($this->cache[$lru]);
        }
        
        $this->cache[$key] = $value;
        $this->order[] = $key;
    }
    
    private function moveToEnd(int $key): void {
        $index = array_search($key, $this->order);
        if ($index !== false) {
            unset($this->order[$index]);
            $this->order = array_values($this->order);
        }
        $this->order[] = $key;
    }
}
```

## 2. Database Logic Problems

### Q11: Find Second Highest Salary

**Answer:**

```sql
-- Method 1: Using LIMIT
SELECT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;

-- Method 2: Using Subquery
SELECT MAX(salary) as second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Method 3: Using DENSE_RANK (MySQL 8.0+)
SELECT salary
FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) as rnk
    FROM employees
) ranked
WHERE rnk = 2;
```

### Q12: Find Employees Earning More Than Their Managers

**Answer:**

```sql
SELECT e.name as employee_name, e.salary, m.name as manager_name, m.salary as manager_salary
FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

### Q13: Find Duplicate Emails

**Answer:**

```sql
-- Method 1: GROUP BY with HAVING
SELECT email, COUNT(*) as count
FROM users
GROUP BY email
HAVING COUNT(*) > 1;

-- Method 2: Self JOIN
SELECT DISTINCT u1.email
FROM users u1
JOIN users u2 ON u1.email = u2.email AND u1.id != u2.id;
```

### Q14: Delete Duplicate Rows (Keep One)

**Answer:**

```sql
-- MySQL 8.0+ with ROW_NUMBER
DELETE FROM users
WHERE id IN (
    SELECT id FROM (
        SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) as rn
        FROM users
    ) ranked
    WHERE rn > 1
);

-- Alternative method
DELETE u1 FROM users u1
INNER JOIN users u2
WHERE u1.id > u2.id AND u1.email = u2.email;
```

### Q15: Find Consecutive Numbers

**Answer:**

```sql
-- Find numbers that appear at least 3 times consecutively
SELECT DISTINCT num as ConsecutiveNums
FROM (
    SELECT 
        num,
        LAG(num, 1) OVER (ORDER BY id) as prev_num,
        LEAD(num, 1) OVER (ORDER BY id) as next_num
    FROM logs
) ranked
WHERE num = prev_num AND num = next_num;
```

