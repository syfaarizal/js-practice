
# Palindrome Breakdown 🧩

This is **Exercise 1** from the JavaScript logic challenge: **Check if a word or sentence is a palindrome**.

> **Palindrome** = a word or sentence that reads the same forwards and backwards.  
> Examples: `katak`, `kasur rusak`, and `"A man, a plan, a canal: Panama"`.

## 🧠 Key Learnings

- Use `.split("")`, `.reverse()`, `.join("")` to reverse a string efficiently.
- Apply `.toLowerCase()` to make the check case-insensitive.
- Clean the input using `.replace(/[^a-z0-9]/g, '')` to remove spaces and non-alphanumeric characters.

## 🔍 Code Example

```js
function isPalindrome(word) {
  word = word.toLowerCase().replace(/[^a-z0-9]/g, '');
  return word === word.split('').reverse().join('');
}

console.log(isPalindrome("katak")); // true
console.log(isPalindrome("Kasur Rusak")); // true
console.log(isPalindrome("rusak")); // false
```

---

📌 **Explanation**
- `split('')` = converts the string into an array of characters
- `reverse()` = reverses the order of the array
- `join('')` = merges the array back into a string
- `toLowerCase()` = ensures the comparison is case-insensitive
- `replace(/[^a-z0-9]/g, '')` = removes unwanted characters such as symbols and spaces

> Developed as part of my daily coding logic challenge.  
> Written in a clean and beginner-friendly style for clarity.
