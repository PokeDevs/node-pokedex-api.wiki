# Pokémon Categories

### Available Methods
* [getCategories](#getcategories)

## Methods
### `.getCategories()`
Returns an array of Pokémon Categories discovered in the Pokémon World.

**Returns:** [Promise]<[Array]>

**Example:**
```js
pokedex.getCategories()
  .then(categories => console.log(categories))
  .catch(console.error);
```

[Promise]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
[Array]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array