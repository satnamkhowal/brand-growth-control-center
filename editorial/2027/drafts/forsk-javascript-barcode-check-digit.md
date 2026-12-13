# JavaScript Project for Jaipur Students in 2027: Build a Barcode Check Digit Calculator

Meta description: Calculate the final digit of an EAN-13 barcode in JavaScript. Preserve leading zeroes, trace a worked example and test which typing errors a checksum can miss.

A student building a stock-entry screen for a Jaipur stationery shop has two different questions to answer. Did the cashier type a plausible barcode? Does that barcode belong to an item the shop sells? A check digit helps answer the first question. The second needs a catalogue lookup. Build the two checks separately so the user knows whether to retype the number or look up a missing product.

## Work backwards from a multiple of ten

Take the first twelve digits of the example 4006381333931. Counting from the left, the digits in positions 1, 3, 5, 7, 9 and 11 sum to 20. The other six sum to 23. Multiply that second sum by three and add 20 to obtain 89. The final digit must bring 89 up to a multiple of ten, so the answer is 1. If the sum already ends in zero, the check digit is zero.

## Keep the input as text

Use a text field with a numeric keyboard hint. Converting the whole identifier into a number would strip leading zeroes. Accept exactly twelve ASCII digits when calculating a new check digit. In verification mode require thirteen digits, calculate from the first twelve and compare the result with the thirteenth.

```js
function checkDigit(body) {
  if (!/^[0-9]{12}$/.test(body)) throw new Error("Enter twelve digits");
  const sum = [...body].reduce((total, digit, i) =>
    total + Number(digit) * (i % 2 === 0 ? 1 : 3), 0);
  return (10 - sum % 10) % 10;
}
```

## Test what a passing result means

Use 400638133393 as the standard worked example, twelve zeroes to exercise the final modulo operation, and 000000000001 to check that the rightmost body digit receives weight three. The expected answers are 1, 0 and 7. Treat an empty field as incomplete input and give it a separate message from an incorrect final digit.

Try swapping an adjacent 1 and 6. With alternating weights of one and three, this changes the weighted sum by ten in magnitude, so its remainder stays the same. That example explains why a passing checksum cannot establish that a product is genuine or even exists. In a portfolio demo, show a correctly formed barcode for an unknown product alongside a mistyped barcode for a known one. Each should lead the cashier to a different action.

Explore the [Forsk Coding School JavaScript course in Jaipur](https://forskcodingschool.com/javascript-course-jaipur) for the string handling and array operations behind the exercise.

## Featured image brief

Target `blog/images/javascript-barcode-check-digit-jaipur-2027.webp`. Landscape coding workspace with a barcode sample, original horizontal Forsk logo and the headline “Check Digit Calculator 2027”. Alt text: Check Digit Calculator 2027 beside a coding workspace.
