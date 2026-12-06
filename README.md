# DSA in C++

My Data Structures and Algorithms practice in C++. Each file is a complete, self contained solution that I wrote while learning, and I add new problems regularly.

📊 **Problems solved:** 36  
💻 **Language:** C++

## 📁 Structure

Solutions are grouped into folders, one `.cpp` file per problem. File names match the problem name, so any solution is easy to find.

## ✅ Problems

Space is the extra memory used, not counting the input or the returned output. In the tables, n and m are the input sizes and k is the rotation count.

### Arrays
| # | Problem | Solution | Time | Space |
|---|---------|----------|------|-------|
| 1 | Largest Element | [largest_element.cpp](Arrays/largest_element.cpp) | O(n) | O(1) |
| 2 | Second Largest Element | [second_largest_element.cpp](Arrays/second_largest_element.cpp) | O(n) | O(1) |
| 3 | Check if Sorted and Rotated | [check_sorted_and_rotated.cpp](Arrays/check_sorted_and_rotated.cpp) | O(n) | O(1) |
| 4 | Remove Duplicates | [remove_duplicates.cpp](Arrays/remove_duplicates.cpp) | O(n) | O(1) |
| 5 | Left Rotate by One | [left_rotate_by_one.cpp](Arrays/left_rotate_by_one.cpp) | O(n) | O(1) |
| 6 | Left Rotate by K | [left_rotate_by_k.cpp](Arrays/left_rotate_by_k.cpp) | O(n) | O(k) |
| 7 | Right Rotate | [right_rotate.cpp](Arrays/right_rotate.cpp) | O(n) | O(1) |
| 8 | Move Zeros | [MoveZeros.cpp](Arrays/MoveZeros.cpp) | O(n) | O(1) |
| 9 | Union of Sorted Arrays | [union_sorted_arrays.cpp](Arrays/union_sorted_arrays.cpp) | O(n + m) | O(1) |
| 10 | Find Missing Number | [find_missing_number.cpp](Arrays/find_missing_number.cpp) | O(n) | O(1) |
| 11 | Maximum Consecutive Ones | [maximum_consecutive_ones.cpp](Arrays/maximum_consecutive_ones.cpp) | O(n) | O(1) |
| 12 | Longest Subarray with Sum K (Positives) | [longest_subarray_sum_k_positive.cpp](Arrays/longest_subarray_sum_k_positive.cpp) | O(n) | O(1) |
| 13 | Longest Subarray with Sum K | [longest_subarray_with_sum_k.cpp](Arrays/longest_subarray_with_sum_k.cpp) | O(n) | O(n) |
| 14 | Two Sum (Brute Force) | [two_sum_brute_force.cpp](Arrays/two_sum_brute_force.cpp) | O(n²) | O(1) |
| 15 | Kadane's Algorithm | [kadanes_algorithm.cpp](Arrays/kadanes_algorithm.cpp) | O(n) | O(1) |
| 16 | Best Time to Buy and Sell Stock | [best_time_to_buy_and_sell_stock.cpp](Arrays/best_time_to_buy_and_sell_stock.cpp) | O(n) | O(1) |
| 17 | Container With Most Water | [container_with_most_water.cpp](Arrays/container_with_most_water.cpp) | O(n) | O(1) |
| 18 | Product of Array Except Self | [product_except_self.cpp](Arrays/product_except_self.cpp) | O(n) | O(1) |
| 19 | Rotate Image | [rotate_image.cpp](Arrays/rotate_image.cpp) | O(n²) | O(1) |

### Strings
| # | Problem | Solution | Time | Space |
|---|---------|----------|------|-------|
| 1 | Reverse String | [reverse_string.cpp](Strings/reverse_string.cpp) | O(n) | O(1) |
| 2 | Valid Palindrome | [valid_palindrome.cpp](Strings/valid_palindrome.cpp) | O(n) | O(1) |
| 3 | Valid Anagram | [valid_anagram.cpp](Strings/valid_anagram.cpp) | O(n) | O(1) |
| 4 | Longest Common Prefix | [longest_common_prefix.cpp](Strings/longest_common_prefix.cpp) | O(n × m) | O(1) |

### Linked List
| # | Problem | Solution | Time | Space |
|---|---------|----------|------|-------|
| 1 | Reverse Linked List (Iterative) | [reverse_linked_list_iterative.cpp](Linked%20List/reverse_linked_list_iterative.cpp) | O(n) | O(1) |
| 2 | Reverse Linked List (Recursive) | [reverse_linked_list_recursive.cpp](Linked%20List/reverse_linked_list_recursive.cpp) | O(n) | O(n) |
| 3 | Remove Duplicates from Sorted List | [remove_duplicates_from_list.cpp](Linked%20List/remove_duplicates_from_list.cpp) | O(n) | O(1) |
| 4 | Odd Even Linked List | [odd_even_linkedList.cpp](Linked%20List/odd_even_linkedList.cpp) | O(n) | O(1) |
| 5 | Remove Nth Node from End | [remove_nth_from_end.cpp](Linked%20List/remove_nth_from_end.cpp) | O(n) | O(1) |
| 6 | Rotate List | [rotate_list.cpp](Linked%20List/rotate_list.cpp) | O(n) | O(1) |
| 7 | Add Two Numbers | [Add_two_numbers.cpp](Linked%20List/Add_two_numbers.cpp) | O(max(n, m)) | O(1) |

### Stack
| # | Problem | Solution | Time | Space |
|---|---------|----------|------|-------|
| 1 | Valid Parentheses | [valid_parentheses.cpp](Stack/valid_parentheses.cpp) | O(n) | O(n) |
| 2 | Min Stack | [min_stack.cpp](Stack/min_stack.cpp) | O(1) per operation | O(n) |
| 3 | Next Greater Element | [next_greater_element.cpp](Stack/next_greater_element.cpp) | O(n) | O(n) |
| 4 | Next Greater Element I | [next_greater_element_I.cpp](Stack/next_greater_element_I.cpp) | O(n + m) | O(n) |
| 5 | Next Greater Element II | [next_greater_element_II.cpp](Stack/next_greater_element_II.cpp) | O(n) | O(n) |
| 6 | Previous Smaller Element | [previous_smaller_element.cpp](Stack/previous_smaller_element.cpp) | O(n) | O(n) |

## ▶️ How to Run

```bash
g++ Arrays/two_sum_brute_force.cpp -o two_sum
./two_sum
```

## 🎯 Goal

To build strong problem solving skills by practising consistently and writing clean, readable solutions.

⭐ If you find this useful, consider starring the repo!
