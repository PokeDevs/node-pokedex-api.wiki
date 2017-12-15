### Available Methods
* [getEggGroups](#getegggroups)

## Methods
### `.getEggGroups()`
Returns an array of Pokémon Egg Groups discovered in the Pokémon World.

**Returns:** [Promise]<[Array]>

**Example:**
```js
pokedex.getEggGroups()
  .then(eggGroups => console.log(eggGroups))
  .catch(console.error);
```

[Promise]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
[Array]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array