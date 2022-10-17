```js
function removeDuplicate(arr) {
    return arr.filter((element, index) => {
        return arr.indexOf(element) === index;
    });
}
  
console.log(removeDuplicate(["Abi", "Joko", "Tono", "Tono", "Joko", "Abi"]))
// output: Abi, Joko, Tono
```