```js
function biggerElement(arr) {
  return arr.reduce((prev, curr) => {
    return curr > prev ? curr : prev;
  }, 0);
}

console.log(biggerElement([8, 19, 2, 4]));
// output: 19
```