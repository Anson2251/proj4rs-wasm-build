# proj4rs-wasm

This repository contains the precompiled WebAssembly (WASM) package for the [`proj4rs`](https://github.com/3liz/proj4rs) library, a pure Rust implementation of coordinate transformation functionality. 

For the documents and resources, please visit the original repo.

## Building from Source

This WASM package can be built from the source project:

```bash
git clone https://github.com/3liz/proj4rs
cd proj4rs/proj4rs
wasm-pack build --target web --no-default-features
```

The built WASM files will be in the `pkg/` directory.

## License

This project is licensed under the same license as the original proj4rs library (MIT/Apache-2.0).

## Contributing

Contributions to the original proj4rs project should be made at the [main repo](https://github.com/3liz/proj4rs).