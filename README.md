# json-qs-converter

[![npm version](https://img.shields.io/npm/v/json-qs-converter.svg)](https://www.npmjs.com/package/json-qs-converter)
[![license](https://img.shields.io/npm/l/json-qs-converter.svg)](https://www.npmjs.com/package/json-qs-converter)

Convert a JSON object into a valid query string for use in a `GET` request. Zero dependencies.

It walks the object recursively and serializes nested objects and arrays using bracket notation
(`parent[child]=value`), so you can turn structured filters into a URL-ready query string.

## Install

```bash
npm install json-qs-converter
```

## Usage

Import the method and pass a plain object; it returns the query string (prefixed with `?`).

```javascript
const qs = require('json-qs-converter')

qs({ group: 'category' })
// => ?group=category

qs({ projects: { new_total: 1 } })
// => ?projects[new_total]=1
```

### Nested objects and arrays

```javascript
qs({ projects: { new_total: ['qty', { multiply: [2, 2] }] } })
// => ?projects[new_total]=qty&projects[new_total][1][multiply]=2&projects[new_total][1][multiply]=2

qs({
  projects: { new_total: 1 },
  sum: { projects: { new_total: ['qty', { multiply: [2, 2] }] } }
})
// => ?projects[new_total]=1&sum[projects][new_total]=qty&sum[projects][new_total][1][multiply]=2&sum[projects][new_total][1][multiply]=2
```

## API

### `qs(object) → string`

- **`object`** — a plain object. Values can be primitives, nested objects, or arrays of
  primitives/objects.
- **Returns** — a query string starting with `?`.

## Limitations

- Multidimensional arrays (an array directly inside another array) are not supported and throw an
  error.

## License

ISC © Leonardo Mira P.
