## Motivation

We've decided on using JavaScript config files. But this presents the problem whether to support both CommonJS and ES Modules, and how that can be implemented and tested.

## Comparison

| | CommonJS | ES Modules |
| --- | --- | --- |
| ecosystem trends | older and more widely supported | Node 13+ and some newer packages |
| import/export syntax | `require()` and `module.exports = ` | `import` and `export`, also dynamic `import()` |
| explicit file extensions | `.cjs`/`.cts` | `.mjs`/`.mts` |
| implicit file extensions (`.js`) | if `"type"` not specified or set to `"commonjs"` in `package.json` | if `"type": "module"` in `package.json` |
| `package.json`'s `"exports"` (separate entry points) | `"require": "<path/to/cjs/script>"` | `"import": "<path/to/esm/script>"`
| interoperability | ESM->CJS: must use async `import()` | CJS->ESM: `import ... from './foo.cjs'` |

## References

- [CommonJS (cjs) and Modules (esm): Import compatibility](https://adamcoster.com/blog/commonjs-and-esm-importexport-compatibility-examples)
- TypeScript: [ECMAScript Modules in Node.js](https://www.typescriptlang.org/docs/handbook/esm-node.html)
- Jest: [ECMAScript Modules](https://jestjs.io/docs/ecmascript-modules)

## Build tools

- some bundlers support multiple formats ([tsup](https://tsup.egoist.dev/), [Rollup](https://rollupjs.org/))
  - Nx has a Rollup plugin ([@nx/rollup](https://nx.dev/packages/rollup)) :heart_eyes: 

## Testing

- Jest runs as CommonJS, support for ESM experimental :grimacing: 
- Vitest runs as ESM (also an Nx plugin :heart_eyes:)
