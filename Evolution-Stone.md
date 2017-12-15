### Available Methods
* [getEvolutionStones](#getevolutionstones)
* [getEvolutionStone](#getevolutionstoneslug)

## Methods
### `.getEvolutionStones()`
Returns an array of Pokémon Evolution Stone names discovered in the Pokémon world.

**Returns:** [Promise]<[Array]>

**Example:**
```js
pokedex.getEvolutionStones()
  .then(evolutionStones => console.log(evolutionStones))
  .catch(console.error);
```

### `.getEvolutionStone(slug)`
Returns a Evolution Stone object containing the details about the evolution stone.

| Parameter | Type | Optional | Default | Description |
| --- | --- | --- | --- | --- |
| slug | `String` | ❌ | *none* | The string used to identify this evolution stone |

**Returns:** [Promise]<[EvolutionStone]>

**Example:**
```js
pokedex.getEvolutionStone('dusk')
  .then(evolutionStone => console.log(evolutionStone))
  .catch(console.error);
```

[Promise]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
[Array]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array
[EvolutionStone]: https://pokedevs.bastionbot.org/resources/evolution-stones/#evolution-stone-object