# Valid Parentheses

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

Given a string `s` containing just the characters `'('`, `')'`, `'{'`, `'}'`, `'['` and `']'`, determine if the input string is valid.

An input string is valid if:

- Open brackets must be closed by the same type of brackets.
- Open brackets must be closed in the correct order.
- Every close bracket has a corresponding open bracket of the same type.

 

Original
C++
 **Example 1:** 

 **Input:** 
string s = "()";

 **Output:** true

 **Example 2:** 

 **Input:** 
string s = "()[]{}";

 **Output:** true

 **Example 3:** 

 **Input:** 
string s = "(]";

 **Output:** false

 **Example 4:** 

 **Input:** 
string s = "([])";

 **Output:** true

 **Example 5:** 

 **Input:** 
string s = "([)]";

 **Output:** false

 

 **Constraints:** 

- `1 <= s.length <= 104`
- `s` consists of parentheses only `'()[]{}'`.

## Solution

**Language:** C++  
**Runtime:** 1 ms (beats 35.39%)  
**Memory:** 9.9 MB (beats 8.49%)  
**Submitted:** 2026-12-24T10:23:35.376Z  

```cpp
class Solution {
public:
    bool isValid(string s) {
        stack<int>st;
        for (int i=0;i<s.size();i++){
            if(s[i]=='('||s[i]=='{'||s[i]=='['){
                st.push(s[i]);
            }
            else{
                if (st.empty()){
                    return false;
                }
                char ch=st.top();
                st.pop();
                if(s[i]==')'&&ch=='('||s[i]=='}'&& ch=='{'||s[i]==']'&&ch=='['){
                    continue;
                }
                else{
                    return false;
                }
            }
        }
        return st.empty();
    }
};
```

---

[View on LeetCode](https://leetcode.com/problems/valid-parentheses/)