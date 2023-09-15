# Class: Pokedex

## Table of contents

### Constructors

- [constructor](../wiki/Pokedex#constructor)

### Properties

- [authorization](../wiki/Pokedex#authorization)
- [url](../wiki/Pokedex#url)
- [useragent](../wiki/Pokedex#useragent)

### Methods

- [getEvolutionStone](../wiki/Pokedex#getevolutionstone)
- [getPokemon](../wiki/Pokedex#getpokemon)
- [listEvolutionStones](../wiki/Pokedex#listevolutionstones)
- [listPokemon](../wiki/Pokedex#listpokemon)
- [request](../wiki/Pokedex#request)

## Constructors

### constructor

• **new Pokedex**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`PokedexOptions`](../wiki/PokedexOptions) |

#### Defined in

[pokedex.ts:73](https://github.com/PokeDevs/node-pokedex-api/blob/9538d66/src/pokedex.ts#L73)

## Properties

### authorization

• `Private` **authorization**: `string`

#### Defined in

[pokedex.ts:70](https://github.com/PokeDevs/node-pokedex-api/blob/9538d66/src/pokedex.ts#L70)

___

### url

• `Private` **url**: `string`

#### Defined in

[pokedex.ts:69](https://github.com/PokeDevs/node-pokedex-api/blob/9538d66/src/pokedex.ts#L69)

___

### useragent

• `Private` **useragent**: `string`

#### Defined in

[pokedex.ts:71](https://github.com/PokeDevs/node-pokedex-api/blob/9538d66/src/pokedex.ts#L71)

## Methods

### getEvolutionStone

▸ **getEvolutionStone**(`name`): `Promise`<[`EvolutionStone`](../wiki/EvolutionStone)\>

Get the details of the specified evolution stone.

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`Promise`<[`EvolutionStone`](../wiki/EvolutionStone)\>

#### Defined in

[pokedex.ts:96](https://github.com/PokeDevs/node-pokedex-api/blob/9538d66/src/pokedex.ts#L96)

___

### getPokemon

▸ **getPokemon**(`slug`): `Promise`<[`Pokemon`](../wiki/Pokemon)[]\>

Get the details of the specified Pokémon and its forms.

#### Parameters

| Name | Type |
| :------ | :------ |
| `slug` | `string` \| `number` |

#### Returns

`Promise`<[`Pokemon`](../wiki/Pokemon)[]\>

#### Defined in

[pokedex.ts:101](https://github.com/PokeDevs/node-pokedex-api/blob/9538d66/src/pokedex.ts#L101)

___

### listEvolutionStones

▸ **listEvolutionStones**(): `Promise`<[`EvolutionStoneList`](../wiki/EvolutionStoneList)\>

Get a list of all the evolution stones.

#### Returns

`Promise`<[`EvolutionStoneList`](../wiki/EvolutionStoneList)\>

#### Defined in

[pokedex.ts:106](https://github.com/PokeDevs/node-pokedex-api/blob/9538d66/src/pokedex.ts#L106)

___

### listPokemon

▸ **listPokemon**(): `Promise`<[`PokemonList`](../wiki/PokemonList)\>

Get a list of all the discovered Pokémon.

#### Returns

`Promise`<[`PokemonList`](../wiki/PokemonList)\>

#### Defined in

[pokedex.ts:111](https://github.com/PokeDevs/node-pokedex-api/blob/9538d66/src/pokedex.ts#L111)

___

### request

▸ `Private` **request**<`R`\>(`path?`): `Promise`<`R`\>

#### Type parameters

| Name |
| :------ |
| `R` |

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `path` | `string` | `"/"` |

#### Returns

`Promise`<`R`\>

#### Defined in

[pokedex.ts:79](https://github.com/PokeDevs/node-pokedex-api/blob/9538d66/src/pokedex.ts#L79)
