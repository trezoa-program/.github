## Trezoa On-Chain Programs and Their Tooling

This organization contains all of the on-chain program tooling maintained by Anza.

There are multiple types of repositories that can be found in this group:
* On-chain BPF programs formerly from the [Trezoa Program Library](https://github.com/trezoa-labs/trezoa-program-library) (TPL).
  * [TPL Token](https://github.com/trezoa-program/token)
  * [TPL Memo](https://github.com/trezoa-program/memo)
  * ...
* On-chain Core BPF programs as a result of [SIMD 0088](https://github.com/trzledgerfoundation/trezoa-improvement-documents/blob/main/proposals/0088-enable-core-bpf-programs.md).
  * [Address Lookup Table program](https://github.com/trezoa-program/address-lookup-table)
  * [Config program](https://github.com/trezoa-program/config)
  * ...
* Tooling for handling the migration of builtin programs to Core BPF.
  * [Core BPF Migration Test CLI](https://github.com/trezoa-program/core-bpf-migration-test-cli)
* Tooling for developing on-chain programs and their clients.
  * [Create-Trezoa-Program](https://github.com/trezoa-program/create-trezoa-program)
  * [Actions](https://github.com/trezoa-program/actions)
