# 🔐 JavaScript Password Generator

## 📌 About Project
This is a beginner-friendly JavaScript project that generates a password by combining a first name, birth year, and special character.

It uses JavaScript string methods to generate a password and check its length.

## 🚀 Live Demo
[Click Here to View Project](https://zaidy7433.github.io/java-script-password-generator-/)

## 🛠️ Technologies Used
- HTML5
- CSS3
- JavaScript

## ⚡ Features
- Generates a password using given information.
- Uses `concat()` method to combine strings.
- Checks password length using `length`.
- Converts password into uppercase.
- Converts password into lowercase.

## 💻 Example Code

```javascript
var firstName = "Rizwan";
var birthYear = "2000";
var specialCharacter = "@";

var password = firstName.concat(specialCharacter, birthYear);

console.log("Generated Password:", password);
console.log("Password Length:", password.length);
console.log("Uppercase:", password.toUpperCase());
console.log("Lowercase:", password.toLowerCase());
```

## 📤 Output

```text
Generated Password: Rizwan@2000
Password Length: 11
Uppercase: RIZWAN@2000
Lowercase: rizwan@2000
```

## 🎯 What I Learned
- JavaScript Strings
- `concat()` Method
- `length` Property
- `toUpperCase()` Method
- `toLowerCase()` Method
- String Manipulation

## 👨‍💻 Author
**Zaid Bhakhrani**

---
⭐ Thanks for visiting my project!
