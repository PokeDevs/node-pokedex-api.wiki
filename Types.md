### Available Methods
* [getTypes](#gettypes)

## Methods
### `.getTypes()`
Returns an array of Pokémon Types discovered in the Pokémon World.

**Returns:** [Promise]<[Array]>

**Example:**
```js
pokedex.getTypes()
  .then(types => console.log(types))
  .catch(console.error);
```

[Promise]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
[Array]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array