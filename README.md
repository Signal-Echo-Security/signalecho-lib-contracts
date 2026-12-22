# Signal Echo shared contracts

This package owns locale metadata and the neutral CustomException used by Signal Echo applications. Build it before running the web client or API in the assembled hub workspace.

```sh
yarn install --immutable
yarn build
yarn test
yarn test:coverage
```

Coverage uses the native Node test suite against a source-mapped build. All four metrics must reach 100% across the complete source tree. CI compares the LCOV inventory with tracked TypeScript files and publishes only `coverage/lcov.info` as `sonarqube-lcov` on protected pushes to `develop`. Pull requests run the same checks without publishing evidence.

Public release packaging is covered by the [delivery specification](https://github.com/Signal-Echo-Security/hub-signalecho).

## License

Signal Echo source code is licensed under [Apache-2.0](./LICENSE). Third-party components and assets retain their applicable terms.
