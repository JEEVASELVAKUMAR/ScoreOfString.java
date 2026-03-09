# Score of String (Java)

## Problem
Given a string `s`, find the score of the string.  
The score is calculated by adding the absolute difference between the ASCII values of every pair of adjacent characters.

## Example
Input:
s = "code"

Output:
24

Explanation:
c → o → d → e

|99 - 111| = 12  
|111 - 100| = 11  
|100 - 101| = 1  

Total Score = 12 + 11 + 1 = 24

## Approach
1. Start from the first character of the string.
2. Compare it with the next character.
3. Find the difference between their ASCII values.
4. Take the absolute value of the difference.
5. Add the result to a variable `sum`.
6. Repeat this until the end of the string.

## Complexity
Time Complexity: **O(n)** – We traverse the string once.  
Space Complexity: **O(1)** – No extra space is used.

## Language Used
Java
