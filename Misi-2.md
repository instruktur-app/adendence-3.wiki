```js
function fullName({ firstName, lastName }){
    return `${firstName} ${lastName}`;
}

function sayHalo(
    user, 
    callBack
) {
    let namaLengkap = callBack(user)
    return `Halo, ${namaLengkap}!`;
}

console.log(sayHalo(
    {
      firstName: "Asrul",
      lastName: "Harahap",
    },
    fullName
))

// Halo, Asrul Harahap!
```