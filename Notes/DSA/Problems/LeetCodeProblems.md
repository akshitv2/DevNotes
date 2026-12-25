---
icon: code
---

# LeetCode Cheatsheet

| Level | #  | Problem                                                      | Concept             | Solution                                                                                                                                                         |
|--------|----|--------------------------------------------------------------|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 🟠 | 3  | Longest Substring Without Repeating Characters               | Array Manip         | use start and end pointers where start = max(start, lastSeenIndex of ch),calculate end-start, update lastseen                                                    |
|    |    |                                                              |                     | Take care that last seen index of first element should be 1 not 0 (else end - 0 = end)                                                                           |
| 🟢 | 5  | Longest Palindromic Substring                                | Array Manip         | Expand both ways from each index for a complexity of N^2                                                                                                         |
| 🟠 | 5  | Longest Palindromic Substring                                | Dynamic Programming | Each seq i to j needs i+1 && j-1 is also palindrome except for length <=2; loop expanding sequence length at each index 0,1 then 1,2                          |
| 🟠 | 11 | Container with Most water given height of walls              | Array Manip         | lo =0, hi = n-1, calc maxheight at each step, if val lo>hi hi-- else lo++ else both; works because max water height will always be dependant on smaller wall |
|    |    | [2, 1, 8, 6, 4, 6, 5, 5] calc by common height*length btween |                     |                                                                                                                                                                  |
| 🟢 | 12 | Integer to Roman 3749 -> "MMMDCCXLIX"                        | Array Manip         | Store each symbol against it's value (even 4x and 9x) and keep dividing by value and removing from number                                                        |
| 🟠 | 15 | 3Sum, find all uniq sum to 0 [-1, 0, 1, 2, -1, -4]           |                     | Sort array, Keep first number fixed at i, then lo at i+1 to hi at n-1                                                                                            |
|    |    | -> [[-1, -1, 2], [-1, 0, 1]]                                 |                     | Move hi or lo depending on sum >=< 0 and skip duplicates                                                                                                         |
| 🟠 | 16 | 3Sum Closest, Find closest sum to t [-1, 2, 1, -4], 1 -> 2   |                     | Similar to 3Sum, except we move on t - sum instead of sum (no duplicate skip needed)                                                                             |
| 🟠 | 17 | Letter combinations of phone number                          |                     | Create a map of all combinations, loop 3 times adding all combinations at each step                                                                              |
| 🟠 | 18 | 4Sum                                                         |                     | Like 3 sum except add another loop on the outside for 4rth number                                                                                                |
| 🟢 | 20 | Valid Parentheses, ()[]{} valid, (] Invalid                  |                     | Push to stack on open, pop and check if matching on close, check if stack empty in end                                                                           |
| 🟠 | 22 | Generate Parentheses                                         | Recursion           | Generate a recursive function which tracks ( and ). Since ) need to be after (. Recursively add one or the other (wherever possible)                             |
|    |    |                                                              |                     |                                                                                                                                                                  |
