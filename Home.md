Welcome to the `node-pokedex-api` wiki! Getting started with this library is a piece of cake.

# Pokedex
## Constructor
```js
new Pokedex(options);
```
| Parameter | Type | Optional | Default | Description |
| --- | --- | --- | --- | --- |
| options | `Object` | ✔ | | The options for Pokedex API library |
| options.userAgent | `String` | ✔ | *none* | The User-Agent header for the HTTP request |
| options.version | `String` | ✔ | `'v1'` | The version of the Pokedex API |

#### Example
```js
const Pokedex = require('pokedex-api');
const pokedex = new Pokedex({
  userAgent: 'ExampleApp (https://example.com, v2.0.1)',
  version: 'v1'
});
```

### Available Endpoints
Click on the endpoint to see available methods and it's usage and examples.

* [Categories](Categories)
* [Egg Groups](Egg-Groups)
* [Evolution Stones](Evolution-Stones)
* [Leagues](Leagues)
* [Pokémon](Pok%C3%A9mon)
* [Types](Types)
