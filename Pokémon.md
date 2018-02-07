### Available Methods
* [getPokemonByName](#getpokemonbynamename)
* [getPokemonByNumber](#getpokemonbynumbernumber)
* [getPokemonCounts](#getpokemoncounts)

## Methods
### `.getPokemonByName(name)`
Returns an array of Pokémon objects containing all the forms of the Pokémon specified the Pokédex number.

| Parameter | Type | Optional | Default | Description |
| --- | --- | --- | --- | --- |
| name | `String` | ❌ | *none* | The name of the Pokémon |

**Returns:** [Promise]<[Pokemon]>

**Example:**
```js
/*
 * It's best practice to use encodeURIComponent() to encode the name
 * string so the API server doesn't respond with 404.
 */
pokedex.getPokemonByName(encodeURIComponent('Pikachu'))
  .then(pokemon => console.log(pokemon))
  .catch(console.error);
```

### `.getPokemonByNumber(number)`
Returns an array of Pokémon objects containing all the forms of the Pokémon specified the Pokédex number.

| Parameter | Type | Optional | Default | Description |
| --- | --- | --- | --- | --- |
| number | `Number` | ❌ | *none* | The Pokédex number of the Pokémon |

**Returns:** [Promise]<[Pokemon]>

**Example:**
```js
pokedex.getPokemonByNumber(658)
  .then(pokemon => console.log(pokemon))
  .catch(console.error);
```

### `.getPokemonCounts()`
Returns a Pokémon Counts object containing the number of Pokémon in each generation and the total number of Pokémon in the Pokémon World.

**Returns:** [Promise]<[PokemonCounts]>

**Example:**
```js
pokedex.getPokemonCounts()
  .then(counts => console.log(counts))
  .catch(console.error);
```

[Promise]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
[Array]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array
[Pokemon]: https://pokedevs.bastionbot.org/resources/pokemon/#pokemon-object
[PokemonCounts]: https://pokedevs.bastionbot.org/resources/pokemon/#pokemon-counts-object