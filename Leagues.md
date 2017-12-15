### Available Methods
* [getLeagues](#getleagues)
* [getLeague](#getleagueslug)

## Methods
### `.getLeagues()`
Returns an array of Pokémon League names known to us.

**Returns:** [Promise]<[Array]>

**Example:**
```js
pokedex.getLeagues()
  .then(leagues => console.log(leagues))
  .catch(console.error);
```

### `.getLeague(slug)`
Returns a Pokémon League object containing the details about the league.

| Parameter | Type | Optional | Default | Description |
| --- | --- | --- | --- | --- |
| slug | `String` | ❌ | *none* | The string used to identify this league |

**Returns:** [Promise]<[PokemonLeague]>

**Example:**
```js
pokedex.getLeague('kalos')
  .then(league => console.log(league))
  .catch(console.error);
```

[Promise]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
[Array]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array
[PokemonLeague]: https://pokedevs.bastionbot.org/resources/leagues/#pokemon-league-object