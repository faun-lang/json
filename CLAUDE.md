# Json

Follow [Faun's style guide](https://github.com/faun-lang/faun/blob/main/docs/STYLE.md)
for the API, its documentation and its `expect` examples. Keep decoders alike
with the [toml](https://github.com/faun-lang/toml) library.

Before a commit:

```sh
faun test src/json.fn
for example in examples/*.fn; do faun test "$example"; done
faun docs src/json.fn -o site --deny-warnings
```

Tag a patch release yourself when a merge changes what users see. The minor
version and 1.0 are the owner's decision.
