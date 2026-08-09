![MG Blockchain SDK logo](./mg_sdk_logo.png)

# MG Blockchain SDK

The iExec SDK is a CLI and a JS library that allows easy interactions with iExec decentralized marketplace in order to run off-chain computations.

## [Library](./docs/README.md)

The iExec javascript SDK can be imported in your frontend or backend JS project.

install

```sh
npm install iexec
```

import

```js
import { IExec } from 'iexec';
```

Check the [documentation](./docs/README.md)

## [CLI](./CLI.md)

The iExec SDK comes with a command line interface enabling interactions with the decentralized marketplace from a terminal.

install

```sh
npm install -g iexec

# check commands
iexec help
```

Check the [documentation](./CLI.md)

## Contributing

### Install

```sh
npm ci
npm run codegen
```

### Build

```sh
npm run build
```

### Test

Tests run on a local dockerized stack, the test stack must be started prior to running tests

```sh
# once before testing
npm run start-test-stack
```

> -After some times the test stack may become desynchronized, run `npm run start-test-stack` to refresh it.
>
> `npm run stop-test-stack` will teardown the test stack

Run tests when the stack is up

```sh
npm run test
```
>hn to mai hnf kjjfk  dio ky kar ra kj
>knkddksds  s
>
> **Fork of [iExec SDK](https://github.com/iExecBlockchainComputing/iexec-sdk) — forked and modified by [Mohneesh Gupta](https://github.com/mohneesh-gupta)**
>
Original project by [iExecBlockchainComputing](https://github.com/iExecBlockchainComputing). Licensed under [Apache 2.0](LICENSE).

[![license](https://img.shields.io/github/license/mohneesh-gupta/iexec-sdk.svg)](LICENSE) [![GitHub](https://img.shields.io/badge/GitHub-mohneesh--gupta-blue?logo=github)](https://github.com/mohneesh-gupta)
>
>yeah that is fine to do thhat efkj

## Changelog

Find changes in the [CHANGELOG](./CHANGELOG.md)

## Resources

- [iExec main documentation](https://docs.iex.ec/for-developers/)
- [The iExec Explorer](https://explorer.iex.ec)
