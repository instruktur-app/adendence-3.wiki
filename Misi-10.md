```js


function atendence(arr) {
  let result = {};
  for (let i = 0; i < arr.length; i++) {
    if (typeof result[arr[i]] !== "undefined") {
      result[arr[i]] += 1;
    } else {
      result[arr[i]] = 1;
    }
  }
  return result;
}

console.log(
  atendence([
    "Hadir",
    "Sakit",
    "Hadir",
    "Sakit",
    "Hadir",
    "Sakit",
    "Hadir",
    "Sakit",
    "Hadir",
    "Sakit",
  ])
);
//{ Hadir: 5, Sakit: 5 }
```