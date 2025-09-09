# Is Prime

This is a JavaScript function that checks if a given number is a prime number.

## Project Overview

The `isPrime` function is a simple and efficient implementation of a primality test. It takes a number as input and returns `true` if the number is prime, and `false` otherwise.

This project is a great example of a common algorithm problem and can be a useful utility in various mathematical applications.

## Features

*   **Efficient primality test:** Uses an optimized algorithm that checks for divisibility up to the square root of the number.
*   **Handles edge cases:** Correctly identifies that numbers less than 2 are not prime.
*   **Unit tests:** Comes with a testing setup using Jest.

## Technologies Used

*   **Language:** JavaScript
*   **Testing:** [Jest](https://jestjs.io/)

## Installation and Setup

To use this function and run the tests, you'll need to have Node.js and npm installed.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/init050/isprime.git
    cd JS/isprime
    ```

2.  **Install the dependencies:**
    ```bash
    npm install
    ```

## How to Use

You can use the `isPrime` function by importing it into your own JavaScript files.

```javascript
const isPrime = require('./src/index');

console.log(isPrime(7));   // Output: true
console.log(isPrime(10));  // Output: false
console.log(isPrime(23));  // Output: true
```

### Running the Tests

To run the included tests, use the following command:

```bash
npm test
```

## Future Improvements

*   **BigInt support:** The current function only works with standard JavaScript numbers. It could be extended to support `BigInt` for checking the primality of very large numbers.
*   **More advanced algorithms:** For very large numbers, more advanced primality tests like the Miller-Rabin test could be implemented for better performance.
*   **TypeScript conversion:** The `package.json` includes TypeScript dependencies, so the project could be converted to TypeScript for better type safety.
