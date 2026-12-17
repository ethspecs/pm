# Execution Layer Glamsterdam Hoodi Testing

## Summary

- Test transactions will be sent to Hoodi for each EIP using [EELS's `execute remote` command](https://steel.ethereum.foundation/docs/execution-specs/running_tests/execute/remote/), with the exception of the EIPs in the next bullet point.
- Approximately ~1.48 ETH required for these tests, ~1 ETH of which is the builder deposit made by the EIP-8282 test.
- The ETH used by each EIP is listed in its section: the seed account balance spent during that EIP's run, including gas, values sent and funds left in test accounts.
- Tests were run against `https://ethereum-hoodi-rpc.publicnode.com` with `EEST_POLL_INTERVAL=4`, because the public ethPandaOps RPC rate-limited the runs. EIP-7928 was run against `https://hoodi.rpc.ethnodeops.xyz`, because its test needs `eth_getBlockAccessList`, which PublicNode does not serve. EIP-7976 and EIP-7981 were re-run against it after their test fixes.

## EIPs

### Included

- [EIP-2780: Resource-Based Intrinsic Transaction Gas](https://eips.ethereum.org/EIPS/eip-2780)
- [EIP-7708: ETH Transfers Emit a Log](https://eips.ethereum.org/EIPS/eip-7708)
- [EIP-7778: Block Gas Accounting without Refunds](https://eips.ethereum.org/EIPS/eip-7778)
- [EIP-7843: SLOTNUM Opcode](https://eips.ethereum.org/EIPS/eip-7843)
- [EIP-7928: Block-Level Access Lists](https://eips.ethereum.org/EIPS/eip-7928)
- [EIP-7954: Increase Maximum Contract Size](https://eips.ethereum.org/EIPS/eip-7954)
- [EIP-7976: Increase Calldata Floor Cost](https://eips.ethereum.org/EIPS/eip-7976)
- [EIP-7981: Increase Access List Cost](https://eips.ethereum.org/EIPS/eip-7981)
- [EIP-7997: Deterministic Factory Contract](https://eips.ethereum.org/EIPS/eip-7997)
- [EIP-8024: Backward Compatible SWAPN, DUPN, EXCHANGE](https://eips.ethereum.org/EIPS/eip-8024)
- [EIP-8037: State Creation Gas Cost Increase](https://eips.ethereum.org/EIPS/eip-8037)
- [EIP-8038: State-Access Gas Cost Update](https://eips.ethereum.org/EIPS/eip-8038)
- [EIP-8246: Remove SELFDESTRUCT Burn](https://eips.ethereum.org/EIPS/eip-8246)
- [EIP-8282: Builder Execution Requests](https://eips.ethereum.org/EIPS/eip-8282)

### Excluded

- [EIP-7495: SSZ ProgressiveContainer](https://eips.ethereum.org/EIPS/eip-7495) (CL only change).
- [EIP-7688: Forward Compatible Consensus Data Structures](https://eips.ethereum.org/EIPS/eip-7688) (CL only change).
- [EIP-7732: Enshrined Proposer-Builder Separation](https://eips.ethereum.org/EIPS/eip-7732) (CL only change).
- [EIP-7916: SSZ ProgressiveList](https://eips.ethereum.org/EIPS/eip-7916) (CL only change).
- [EIP-8045: Exclude Slashed Validators from Proposing](https://eips.ethereum.org/EIPS/eip-8045) (CL only change).
- [EIP-8061: Increase Exit and Consolidation Churn](https://eips.ethereum.org/EIPS/eip-8061) (CL only change).
- [EIP-7975: eth/70 - Partial Block Receipt Lists](https://eips.ethereum.org/EIPS/eip-7975) (Networking related, not testable via EL transactions).
- [EIP-8070: eth/72 - Sparse Blobpool](https://eips.ethereum.org/EIPS/eip-8070) (Networking related, not testable via EL transactions).
- [EIP-8136: Cell-Level Deltas for Data Column Broadcast](https://eips.ethereum.org/EIPS/eip-8136) (Networking related, not testable via EL transactions).
- [EIP-8159: eth/71 - Block Access List Exchange](https://eips.ethereum.org/EIPS/eip-8159) (Networking related, not testable via EL transactions).
- [EIP-8189: snap/2 - BAL-Based State Healing](https://eips.ethereum.org/EIPS/eip-8189) (Networking related, not testable via EL transactions).

## Schedule

- Fork Epoch: 143616 (Dec-15-2026 07:12:24 PM UTC).
- Fork Expected Finalization Epoch: 143618 (Dec-15-2026 07:25:12 PM UTC).
- Testing will commence at the fork finalization epoch when the chain finalizes successfully without intervention.

## Test Spec

#### EELS Commit

https://github.com/ethereum/execution-specs/commit/0e5e8db25af8371453444d6c8778966a47d219b0

### - [EIP-2780: Resource-Based Intrinsic Transaction Gas](https://eips.ethereum.org/EIPS/eip-2780)

#### Description

Send one transaction per row of the EIP's transaction reference table (non-create, contract creation, EIP-7702 authorization) and check the gas used.

#### Command

```
uv run execute remote --fork=Amsterdam -m mainnet tests/amsterdam/eip2780_reduce_intrinsic_tx_gas/test_eip_mainnet.py --rpc-seed-key $HOODI_RPC_SEED_KEY --rpc-endpoint $HOODI_RPC_ENDPOINT --chain-id $HOODI_CHAIN_ID
```

#### Transaction Hashes

- `test_transaction_gas[fork_Amsterdam-state_test-zero_value-recipient_type_RecipientType.EOA]`: [0xf59f010f4eb8a6c3f26d1581d51c97ee4674a3f58a777a7a6946424147b1209d](https://hoodi.etherscan.io/tx/0xf59f010f4eb8a6c3f26d1581d51c97ee4674a3f58a777a7a6946424147b1209d)
- `test_transaction_gas[fork_Amsterdam-state_test-zero_value-recipient_type_RecipientType.CONTRACT]`: [0x82ae05615fe830812d66ce8507ba4306537a3edba90b70b4fa7b429ccf76707c](https://hoodi.etherscan.io/tx/0x82ae05615fe830812d66ce8507ba4306537a3edba90b70b4fa7b429ccf76707c)
- `test_transaction_gas[fork_Amsterdam-state_test-zero_value-recipient_type_RecipientType.EMPTY_ACCOUNT]`: [0xd1ee5e3a124d1b7c954941b3bd5e05661e8ebbb9b4e5fe773683b22996c2c35d](https://hoodi.etherscan.io/tx/0xd1ee5e3a124d1b7c954941b3bd5e05661e8ebbb9b4e5fe773683b22996c2c35d)
- `test_transaction_gas[fork_Amsterdam-state_test-zero_value-recipient_type_RecipientType.SELF]`: [0x4b12a1bffdaebfa28f8da1ce051e9f39d1d39f5956a655dfdd5a410643098769](https://hoodi.etherscan.io/tx/0x4b12a1bffdaebfa28f8da1ce051e9f39d1d39f5956a655dfdd5a410643098769)
- `test_transaction_gas[fork_Amsterdam-state_test-zero_value-recipient_type_RecipientType.DELEGATION_7702]`: [0xc68475654f59843fca349c54a319771821d8354f269d0be7bbde5808e2cb3ba8](https://hoodi.etherscan.io/tx/0xc68475654f59843fca349c54a319771821d8354f269d0be7bbde5808e2cb3ba8)
- `test_transaction_gas[fork_Amsterdam-state_test-non-zero_value-recipient_type_RecipientType.EOA]`: [0x2c9632dd836813e4e7bb90e12cbea8a3e2ed0609904d78a887132b2ac5d73c46](https://hoodi.etherscan.io/tx/0x2c9632dd836813e4e7bb90e12cbea8a3e2ed0609904d78a887132b2ac5d73c46)
- `test_transaction_gas[fork_Amsterdam-state_test-non-zero_value-recipient_type_RecipientType.CONTRACT]`: [0x6afe019e01568059975beba0d526940845e099fdb86ad0940ef59b306dc2c5e6](https://hoodi.etherscan.io/tx/0x6afe019e01568059975beba0d526940845e099fdb86ad0940ef59b306dc2c5e6)
- `test_transaction_gas[fork_Amsterdam-state_test-non-zero_value-recipient_type_RecipientType.EMPTY_ACCOUNT]`: [0x3eb3be334983cbcb30816299da3e6c1c42a8fb5dd32f7328be3884d4255125e1](https://hoodi.etherscan.io/tx/0x3eb3be334983cbcb30816299da3e6c1c42a8fb5dd32f7328be3884d4255125e1)
- `test_transaction_gas[fork_Amsterdam-state_test-non-zero_value-recipient_type_RecipientType.SELF]`: [0xeba6f0464f6969d2c09f98371de931ae56d10c59b82f62c74b4be1aa87033e2e](https://hoodi.etherscan.io/tx/0xeba6f0464f6969d2c09f98371de931ae56d10c59b82f62c74b4be1aa87033e2e)
- `test_transaction_gas[fork_Amsterdam-state_test-non-zero_value-recipient_type_RecipientType.DELEGATION_7702]`: [0x8dc568b6a16d27600448fdcd84c2cb4a8638e0d867836844add02ab49e00bff8](https://hoodi.etherscan.io/tx/0x8dc568b6a16d27600448fdcd84c2cb4a8638e0d867836844add02ab49e00bff8)
- `test_contract_creation_gas[fork_Amsterdam-state_test-zero_value]`: [0x973fbb0ebcec3bdc1dde2394116398cac4d37b458c02f893f44c4df1f721cae4](https://hoodi.etherscan.io/tx/0x973fbb0ebcec3bdc1dde2394116398cac4d37b458c02f893f44c4df1f721cae4)
- `test_contract_creation_gas[fork_Amsterdam-state_test-non-zero_value]`: [0xd9ca01a43112e7915a195c385e25387d1471ca859e71272e52461c91598f8181](https://hoodi.etherscan.io/tx/0xd9ca01a43112e7915a195c385e25387d1471ca859e71272e52461c91598f8181)
- `test_authorization_gas[fork_Amsterdam-state_test-new_authority]`: [0xbec9c96cad0f8e15210dd1f8951620d13459e2883c609779177ea8a274af041f](https://hoodi.etherscan.io/tx/0xbec9c96cad0f8e15210dd1f8951620d13459e2883c609779177ea8a274af041f)
- `test_authorization_gas[fork_Amsterdam-state_test-existing_authority]`: [0x550c1cc670508389336ba4edbf942e60ed1002434384bf222e768ad1280948a7](https://hoodi.etherscan.io/tx/0x550c1cc670508389336ba4edbf942e60ed1002434384bf222e768ad1280948a7)

#### ETH Used

0.011630 ETH

#### Outcome

✅ PASS

```
============================= test session starts ==============================
platform darwin -- Python 3.11.13, pytest-8.4.2, pluggy-1.6.0
Start seed for EOA: *
Generating fixtures for: Amsterdam
execute ref: 0e5e8db25af8371453444d6c8778966a47d219b0
Log file: logs/execute-remote-20261216-135041-main.log
rootdir: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs
configfile: packages/testing/src/execution_testing/cli/pytest_commands/pytest_ini_files/pytest-execute.ini
plugins: regex-0.2.0, html-4.1.1, xdist-3.8.0, json-report-1.5.0, metadata-3.1.1, cov-4.1.0, custom-report-1.0.1
 pytest-regex selected 14 tests to run for regex: .*
collected 14 items

tests/amsterdam/eip2780_reduce_intrinsic_tx_gas/test_eip_mainnet.py ... [ 3/14]
...........                                                             [14/14]

=============================== warnings summary ===============================
.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812
  /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; execution_testing.cli.pytest_commands.plugins.execute.pre_alloc
    self.import_plugin(arg, consider_entry_points=True)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
- Log file: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/logs/execute-remote-20261216-135041-main.log -
================== 14 passed, 1 warning in 487.17s (0:08:07) ===================
```

### - [EIP-7708: ETH Transfers Emit a Log](https://eips.ethereum.org/EIPS/eip-7708)

#### Description

Transfer ETH via a simple transfer, a CALL with value, a CREATE endowment and a SELFDESTRUCT, and check each emits a transfer log.

#### Command

```
uv run execute remote --fork=Amsterdam -m mainnet tests/amsterdam/eip7708_eth_transfer_logs/test_eip_mainnet.py --rpc-seed-key $HOODI_RPC_SEED_KEY --rpc-endpoint $HOODI_RPC_ENDPOINT --chain-id $HOODI_CHAIN_ID
```

#### Transaction Hashes

- `test_simple_transfer_mainnet[fork_Amsterdam-state_test]`: [0x33396dccb350b6ac5422f438ddf61e5f571dbd8ebf660a5e829e93d2d3163b6a](https://hoodi.etherscan.io/tx/0x33396dccb350b6ac5422f438ddf61e5f571dbd8ebf660a5e829e93d2d3163b6a)
- `test_call_with_value_mainnet[fork_Amsterdam-state_test]`: [0xfbfa16b4344da1eb0fd2b2964535456e70d45bc899bb44dde7a2e71a9a44822a](https://hoodi.etherscan.io/tx/0xfbfa16b4344da1eb0fd2b2964535456e70d45bc899bb44dde7a2e71a9a44822a)
- `test_create_endowment_mainnet[fork_Amsterdam-state_test]`: [0x3dee00709b880fd7b3a748b45f33990ecf185e7621356cf490119ddd7ce7c61d](https://hoodi.etherscan.io/tx/0x3dee00709b880fd7b3a748b45f33990ecf185e7621356cf490119ddd7ce7c61d)
- `test_selfdestruct_mainnet[fork_Amsterdam-state_test]`: [0xe7617d8a5555d32413f4f1a21e5c3e245b7fe67af39fdf2ee7d1d50ee73bbd4c](https://hoodi.etherscan.io/tx/0xe7617d8a5555d32413f4f1a21e5c3e245b7fe67af39fdf2ee7d1d50ee73bbd4c)

#### ETH Used

0.004289 ETH

#### Outcome

✅ PASS

```
============================= test session starts ==============================
platform darwin -- Python 3.11.13, pytest-8.4.2, pluggy-1.6.0
Start seed for EOA: *
Generating fixtures for: Amsterdam
execute ref: 0e5e8db25af8371453444d6c8778966a47d219b0
Log file: logs/execute-remote-20261216-135901-main.log
rootdir: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs
configfile: packages/testing/src/execution_testing/cli/pytest_commands/pytest_ini_files/pytest-execute.ini
plugins: regex-0.2.0, html-4.1.1, xdist-3.8.0, json-report-1.5.0, metadata-3.1.1, cov-4.1.0, custom-report-1.0.1
 pytest-regex selected 4 tests to run for regex: .*
collected 4 items

tests/amsterdam/eip7708_eth_transfer_logs/test_eip_mainnet.py ....        [4/4]

=============================== warnings summary ===============================
.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812
  /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; execution_testing.cli.pytest_commands.plugins.execute.pre_alloc
    self.import_plugin(arg, consider_entry_points=True)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
- Log file: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/logs/execute-remote-20261216-135901-main.log -
=================== 4 passed, 1 warning in 114.61s (0:01:54) ===================
```

### - [EIP-7778: Block Gas Accounting without Refunds](https://eips.ethereum.org/EIPS/eip-7778)

#### Description

Send a storage-clearing transaction and check the sender is refunded while the block is charged the gas used before the refund.

#### Command

```
uv run execute remote --fork=Amsterdam -m mainnet tests/amsterdam/eip7778_block_gas_accounting_without_refunds/test_eip_mainnet.py --rpc-seed-key $HOODI_RPC_SEED_KEY --rpc-endpoint $HOODI_RPC_ENDPOINT --chain-id $HOODI_CHAIN_ID
```

#### Transaction Hashes

- `test_storage_clear_refund_mainnet[fork_Amsterdam-state_test]`: [0xb50b682ccbd41b1492cfce5b704674fc9ca238b1bfcd23dcba182b3941173814](https://hoodi.etherscan.io/tx/0xb50b682ccbd41b1492cfce5b704674fc9ca238b1bfcd23dcba182b3941173814)

#### ETH Used

0.000909 ETH

#### Outcome

✅ PASS

```
============================= test session starts ==============================
platform darwin -- Python 3.11.13, pytest-8.4.2, pluggy-1.6.0
Start seed for EOA: *
Generating fixtures for: Amsterdam
execute ref: 0e5e8db25af8371453444d6c8778966a47d219b0
Log file: logs/execute-remote-20261216-140100-main.log
rootdir: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs
configfile: packages/testing/src/execution_testing/cli/pytest_commands/pytest_ini_files/pytest-execute.ini
plugins: regex-0.2.0, html-4.1.1, xdist-3.8.0, json-report-1.5.0, metadata-3.1.1, cov-4.1.0, custom-report-1.0.1
 pytest-regex selected 1 tests to run for regex: .*
collected 1 item

tests/amsterdam/eip7778_block_gas_accounting_without_refunds/test_eip_mainnet.py . [1/1]

=============================== warnings summary ===============================
.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812
  /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; execution_testing.cli.pytest_commands.plugins.execute.pre_alloc
    self.import_plugin(arg, consider_entry_points=True)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
- Log file: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/logs/execute-remote-20261216-140100-main.log -
======================== 1 passed, 1 warning in 44.75s =========================
```

### - [EIP-7843: SLOTNUM Opcode](https://eips.ethereum.org/EIPS/eip-7843)

#### Description

Execute SLOTNUM and check it pushes a nonzero slot number.

#### Command

```
uv run execute remote --fork=Amsterdam -m mainnet tests/amsterdam/eip7843_slotnum/test_eip_mainnet.py --rpc-seed-key $HOODI_RPC_SEED_KEY --rpc-endpoint $HOODI_RPC_ENDPOINT --chain-id $HOODI_CHAIN_ID
```

#### Transaction Hashes

- `test_slotnum_mainnet[fork_Amsterdam-state_test]`: [0x1c1334aeb5964f93c36b516f6882aa2614ffca1df1b0b9f021c1b7e009a96e29](https://hoodi.etherscan.io/tx/0x1c1334aeb5964f93c36b516f6882aa2614ffca1df1b0b9f021c1b7e009a96e29)

#### ETH Used

0.000898 ETH

#### Outcome

✅ PASS

```
============================= test session starts ==============================
platform darwin -- Python 3.11.13, pytest-8.4.2, pluggy-1.6.0
Start seed for EOA: *
Generating fixtures for: Amsterdam
execute ref: 0e5e8db25af8371453444d6c8778966a47d219b0
Log file: logs/execute-remote-20261216-140158-main.log
rootdir: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs
configfile: packages/testing/src/execution_testing/cli/pytest_commands/pytest_ini_files/pytest-execute.ini
plugins: regex-0.2.0, html-4.1.1, xdist-3.8.0, json-report-1.5.0, metadata-3.1.1, cov-4.1.0, custom-report-1.0.1
 pytest-regex selected 1 tests to run for regex: .*
collected 1 item

tests/amsterdam/eip7843_slotnum/test_eip_mainnet.py .                     [1/1]

=============================== warnings summary ===============================
.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812
  /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; execution_testing.cli.pytest_commands.plugins.execute.pre_alloc
    self.import_plugin(arg, consider_entry_points=True)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
- Log file: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/logs/execute-remote-20261216-140158-main.log -
======================== 1 passed, 1 warning in 41.39s =========================
```

### - [EIP-7928: Block-Level Access Lists](https://eips.ethereum.org/EIPS/eip-7928)

#### Description

Record a storage write, a storage read, a value transfer and a contract creation in the block-level access list.

#### Command

```
uv run execute remote --fork=Amsterdam -m mainnet tests/amsterdam/eip7928_block_level_access_lists/test_eip_mainnet.py --rpc-seed-key $HOODI_RPC_SEED_KEY --rpc-endpoint $HOODI_RPC_ENDPOINT --chain-id $HOODI_CHAIN_ID
```

#### Transaction Hashes

- `test_bal_storage_and_value_mainnet[fork_Amsterdam-state_test]`: [0x632fdf02ff6dc7f88445b184a512e40eba0bcd03603b8d85ab42b9fe9ca1dd30](https://hoodi.etherscan.io/tx/0x632fdf02ff6dc7f88445b184a512e40eba0bcd03603b8d85ab42b9fe9ca1dd30)
- `test_bal_contract_creation_mainnet[fork_Amsterdam-state_test]`: [0x9d79aeb0e7b3baca8971990aeda107626924a4d64d019833b3af402c0c7f4f91](https://hoodi.etherscan.io/tx/0x9d79aeb0e7b3baca8971990aeda107626924a4d64d019833b3af402c0c7f4f91)

#### ETH Used

0.002006 ETH

#### Outcome

✅ PASS

- Run separately against `https://hoodi.rpc.ethnodeops.xyz`, which serves `eth_getBlockAccessList`; both tests fetched the block's access list and verified it.
- Run at commit `3efc24fc8e93fc5cbda33b637af0d7c5babd7895`, which only changes the EIP-7976 and EIP-7981 tests on top of the EELS commit above.

```
============================= test session starts ==============================
platform darwin -- Python 3.11.13, pytest-8.4.2, pluggy-1.6.0
Start seed for EOA: *
Generating fixtures for: Amsterdam
execute ref: 3efc24fc8e93fc5cbda33b637af0d7c5babd7895
Log file: logs/execute-remote-20261216-160958-main.log
rootdir: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs
configfile: packages/testing/src/execution_testing/cli/pytest_commands/pytest_ini_files/pytest-execute.ini
plugins: regex-0.2.0, html-4.1.1, xdist-3.8.0, json-report-1.5.0, metadata-3.1.1, cov-4.1.0, custom-report-1.0.1
 pytest-regex selected 2 tests to run for regex: .*
collected 2 items

tests/amsterdam/eip7928_block_level_access_lists/test_eip_mainnet.py ..   [2/2]

=============================== warnings summary ===============================
.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812
  /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; execution_testing.cli.pytest_commands.plugins.execute.pre_alloc
    self.import_plugin(arg, consider_entry_points=True)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
- Log file: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/logs/execute-remote-20261216-160958-main.log -
=================== 2 passed, 1 warning in 79.66s (0:01:19) ====================
```

### - [EIP-7954: Increase Maximum Contract Size](https://eips.ethereum.org/EIPS/eip-7954)

#### Description

Deploy contracts at and above the new code size limit, send a CREATE over the new initcode limit, and call a max-size contract.

#### Command

```
uv run execute remote --fork=Amsterdam -m mainnet tests/amsterdam/eip7954_increase_max_contract_size/test_eip_mainnet.py --rpc-seed-key $HOODI_RPC_SEED_KEY --rpc-endpoint $HOODI_RPC_ENDPOINT --chain-id $HOODI_CHAIN_ID
```

#### Transaction Hashes

- `test_code_size_limit_mainnet[fork_Amsterdam-state_test-at_limit]`: [0x7bab515bf43c0d37d22c0b5ea8cd236bd3301bef069c7b58c7fdb7d2a4aadfd9](https://hoodi.etherscan.io/tx/0x7bab515bf43c0d37d22c0b5ea8cd236bd3301bef069c7b58c7fdb7d2a4aadfd9)
- `test_code_size_limit_mainnet[fork_Amsterdam-state_test-above_limit]`: [0x33f76fd1fe7aa6beeb4b0d29f8097d5af597ea138fab26c01af20bf6793c69bc](https://hoodi.etherscan.io/tx/0x33f76fd1fe7aa6beeb4b0d29f8097d5af597ea138fab26c01af20bf6793c69bc) (reverted as expected)
- `test_over_max_initcode_size_mainnet[fork_Amsterdam-state_test]`: rejected by the RPC as expected (`JSONRPCError(code=-32000, message=oversized data: transaction size 131163, limit 131072)`)
- `test_max_code_size_with_max_initcode_mainnet[fork_Amsterdam-state_test]`: [0xc6c0925f3c8c070273d8d60c0827afe1ff3680ac8054ce87d2224cc0b45958ef](https://hoodi.etherscan.io/tx/0xc6c0925f3c8c070273d8d60c0827afe1ff3680ac8054ce87d2224cc0b45958ef)

#### ETH Used

0.413643 ETH

#### Outcome

✅ PASS

- `test_code_size_limit_mainnet[...above_limit]` reverts by design: the deployed code exceeds the limit.
- `test_over_max_initcode_size_mainnet` passed because the RPC rejected the transaction, but the rejection came from the node's txpool size limit (`oversized data`), not from an initcode-size check.

```
============================= test session starts ==============================
platform darwin -- Python 3.11.13, pytest-8.4.2, pluggy-1.6.0
Start seed for EOA: *
Generating fixtures for: Amsterdam
execute ref: 0e5e8db25af8371453444d6c8778966a47d219b0
Log file: logs/execute-remote-20261216-142445-main.log
rootdir: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs
configfile: packages/testing/src/execution_testing/cli/pytest_commands/pytest_ini_files/pytest-execute.ini
plugins: regex-0.2.0, html-4.1.1, xdist-3.8.0, json-report-1.5.0, metadata-3.1.1, cov-4.1.0, custom-report-1.0.1
 pytest-regex selected 4 tests to run for regex: .*
collected 4 items

tests/amsterdam/eip7954_increase_max_contract_size/test_eip_mainnet.py .. [2/4]
..                                                                        [4/4]

=============================== warnings summary ===============================
.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812
  /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; execution_testing.cli.pytest_commands.plugins.execute.pre_alloc
    self.import_plugin(arg, consider_entry_points=True)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
- Log file: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/logs/execute-remote-20261216-142445-main.log -
=================== 4 passed, 1 warning in 175.30s (0:02:55) ===================
```

### - [EIP-7976: Increase Calldata Floor Cost](https://eips.ethereum.org/EIPS/eip-7976)

#### Description

Send transactions without access lists and contract creations around the new calldata floor cost.

#### Command

```
uv run execute remote --fork=Amsterdam -m mainnet tests/amsterdam/eip7976_increase_calldata_floor_cost/test_eip_mainnet.py --rpc-seed-key $HOODI_RPC_SEED_KEY --rpc-endpoint $HOODI_RPC_ENDPOINT --chain-id $HOODI_CHAIN_ID
```

#### Transaction Hashes

- `test_eip_7976[fork_Amsterdam-state_test----type_0_protected]`: [0xd7fe06f1f8e26a6e4ade92da03c1eb00a78fbf784b5aaf65fd6aebb3de69f595](https://hoodi.etherscan.io/tx/0xd7fe06f1f8e26a6e4ade92da03c1eb00a78fbf784b5aaf65fd6aebb3de69f595)
- `test_eip_7976[fork_Amsterdam-state_test----type_1]`: [0xbc514702ebcc4f77d87e90cf8f04fcb8b29a1cd70eb8c97c2afbacbb1b69be5d](https://hoodi.etherscan.io/tx/0xbc514702ebcc4f77d87e90cf8f04fcb8b29a1cd70eb8c97c2afbacbb1b69be5d)
- `test_eip_7976[fork_Amsterdam-state_test----type_2]`: [0x36c3f4827e12b9c9dea6629e865299c3ce3d3b80082a06da054369723ce5206d](https://hoodi.etherscan.io/tx/0x36c3f4827e12b9c9dea6629e865299c3ce3d3b80082a06da054369723ce5206d)
- `test_eip_7976[fork_Amsterdam-state_test----type_3]`: skipped: unwrapped blob transactions are not supported by `execute`
- `test_eip_7976[fork_Amsterdam-state_test----type_4]`: [0x8e9b9b423ed33610dd19ff1e14ac4b545a5ff9446aff349efd8935c577f42450](https://hoodi.etherscan.io/tx/0x8e9b9b423ed33610dd19ff1e14ac4b545a5ff9446aff349efd8935c577f42450)

#### ETH Used

0.006463 ETH

#### Outcome

✅ PASS

- Re-run with the test fixes from [ethereum/execution-specs#4197](https://github.com/ethereum/execution-specs/pull/4197), with `--tx-wait-timeout 180`.
- `type_0_unprotected` was removed from the test: public RPC nodes reject transactions without EIP-155 replay protection.
- `type_3` is skipped under `execute`, which cannot send unwrapped blob transactions.
- `type_4` now sizes the calldata so the floor also covers the authorization's top-frame charges. The transaction succeeds, and the test checks that the authority was delegated.
- First run (EELS commit above): 3/6 passed. None of the failures was a client issue; they are fixed by the changes above.

```
============================= test session starts ==============================
platform darwin -- Python 3.11.13, pytest-8.4.2, pluggy-1.6.0
Start seed for EOA: *
Generating fixtures for: Amsterdam
execute ref: 3efc24fc8e93fc5cbda33b637af0d7c5babd7895
Log file: logs/execute-remote-20261217-070516-main.log
rootdir: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs
configfile: packages/testing/src/execution_testing/cli/pytest_commands/pytest_ini_files/pytest-execute.ini
plugins: regex-0.2.0, html-4.1.1, xdist-3.8.0, json-report-1.5.0, metadata-3.1.1, cov-4.1.0, custom-report-1.0.1
 pytest-regex selected 5 tests to run for regex: .*
collected 5 items

tests/amsterdam/eip7976_increase_calldata_floor_cost/test_eip_mainnet.py . [1/5]
..s.                                                                      [5/5]

=============================== warnings summary ===============================
.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812
  /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; execution_testing.cli.pytest_commands.plugins.execute.pre_alloc
    self.import_plugin(arg, consider_entry_points=True)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
- Log file: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/logs/execute-remote-20261217-070516-main.log -
============= 4 passed, 1 skipped, 1 warning in 147.86s (0:02:27) ==============
```

### - [EIP-7981: Increase Access List Cost](https://eips.ethereum.org/EIPS/eip-7981)

#### Description

Send transactions with access lists and check they are charged the new access list cost, including all-zero and all-nonzero byte edge cases.

#### Command

```
uv run execute remote --fork=Amsterdam -m mainnet tests/amsterdam/eip7981_increase_access_list_cost/test_eip_mainnet.py --rpc-seed-key $HOODI_RPC_SEED_KEY --rpc-endpoint $HOODI_RPC_ENDPOINT --chain-id $HOODI_CHAIN_ID
```

#### Transaction Hashes

- `test_access_list_gas_cost[fork_Amsterdam-tx_type_4-state_test-to_eoa-single_address_single_key]`: [0x87d16d7f58c2706baa4d795f72513b5d22a4655d65f5baaf1b080b4bec34f03f](https://hoodi.etherscan.io/tx/0x87d16d7f58c2706baa4d795f72513b5d22a4655d65f5baaf1b080b4bec34f03f)
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_4-state_test-to_eoa-single_address_multiple_keys]`: [0x856f457123ade3ec8a5f3c914f8e85cede240432d3583e990f9ec7117ed82429](https://hoodi.etherscan.io/tx/0x856f457123ade3ec8a5f3c914f8e85cede240432d3583e990f9ec7117ed82429)
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_4-state_test-to_eoa-multiple_addresses]`: [0x4b57e843092c7e5ec008da965eb22c5fc17757f81f5ed9d1b31593b868d43a4f](https://hoodi.etherscan.io/tx/0x4b57e843092c7e5ec008da965eb22c5fc17757f81f5ed9d1b31593b868d43a4f)
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_4-state_test-to_eoa-realistic_address_and_keys]`: [0xa902f363015ad234e714be95602ceec9466fd7ced58482971854fb85f2513bfc](https://hoodi.etherscan.io/tx/0xa902f363015ad234e714be95602ceec9466fd7ced58482971854fb85f2513bfc)
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_3-state_test-to_eoa-single_address_single_key]`: skipped: unwrapped blob transactions are not supported by `execute`
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_3-state_test-to_eoa-single_address_multiple_keys]`: skipped: unwrapped blob transactions are not supported by `execute`
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_3-state_test-to_eoa-multiple_addresses]`: skipped: unwrapped blob transactions are not supported by `execute`
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_3-state_test-to_eoa-realistic_address_and_keys]`: skipped: unwrapped blob transactions are not supported by `execute`
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_2-state_test-to_eoa-single_address_single_key]`: [0x5a7e14e3e2510db4782eea978fab8b641f7f7f2966f0f1fb991301ce40ad0b8e](https://hoodi.etherscan.io/tx/0x5a7e14e3e2510db4782eea978fab8b641f7f7f2966f0f1fb991301ce40ad0b8e)
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_2-state_test-to_eoa-single_address_multiple_keys]`: [0xf33714b5198c1aa7a56ed3a6b487d944b31950092bdc936320c8e4d2195e154b](https://hoodi.etherscan.io/tx/0xf33714b5198c1aa7a56ed3a6b487d944b31950092bdc936320c8e4d2195e154b)
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_2-state_test-to_eoa-multiple_addresses]`: [0xdbb7667284fa6c2b8f24ab579cb1ff4091f2f94d68222e172dae780ae966ddc1](https://hoodi.etherscan.io/tx/0xdbb7667284fa6c2b8f24ab579cb1ff4091f2f94d68222e172dae780ae966ddc1)
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_2-state_test-to_eoa-realistic_address_and_keys]`: [0xb92a1f8f4c3e4c4b5623aead3fce6a164ae50c445bdf0d19b975780b5076b760](https://hoodi.etherscan.io/tx/0xb92a1f8f4c3e4c4b5623aead3fce6a164ae50c445bdf0d19b975780b5076b760)
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_1-state_test-to_eoa-single_address_single_key]`: [0x66522567b64b623b1a58af1018c41f4f20ab3410467e1c798173e98a3d2762ea](https://hoodi.etherscan.io/tx/0x66522567b64b623b1a58af1018c41f4f20ab3410467e1c798173e98a3d2762ea)
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_1-state_test-to_eoa-single_address_multiple_keys]`: [0xb08cf37c0efa87aa4597bfb7528874e5e5aea60df20ddf09756d9d916acd884a](https://hoodi.etherscan.io/tx/0xb08cf37c0efa87aa4597bfb7528874e5e5aea60df20ddf09756d9d916acd884a)
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_1-state_test-to_eoa-multiple_addresses]`: [0x7469b2718b7a4b0773b8b816e8b1dcd46f1c8dfcc81fb26f53f68b272f9979b9](https://hoodi.etherscan.io/tx/0x7469b2718b7a4b0773b8b816e8b1dcd46f1c8dfcc81fb26f53f68b272f9979b9)
- `test_access_list_gas_cost[fork_Amsterdam-tx_type_1-state_test-to_eoa-realistic_address_and_keys]`: [0xc0312d4d8e5fa02ad36835c1a2f95354384320f45224724cc357109382d22cb2](https://hoodi.etherscan.io/tx/0xc0312d4d8e5fa02ad36835c1a2f95354384320f45224724cc357109382d22cb2)
- `test_access_list_data_cost_edge_cases[fork_Amsterdam-tx_type_4-state_test--all_zero_bytes]`: [0x9840e7535acda9abfd5d09d1c13af49a311f739c74a9744dfdc3a7ed638a81a2](https://hoodi.etherscan.io/tx/0x9840e7535acda9abfd5d09d1c13af49a311f739c74a9744dfdc3a7ed638a81a2)
- `test_access_list_data_cost_edge_cases[fork_Amsterdam-tx_type_4-state_test--all_nonzero_bytes]`: [0x7e219d477620d802bdd77e8be9b893612ad6e6ef5a2e9d905590d08dae48b60b](https://hoodi.etherscan.io/tx/0x7e219d477620d802bdd77e8be9b893612ad6e6ef5a2e9d905590d08dae48b60b)
- `test_access_list_data_cost_edge_cases[fork_Amsterdam-tx_type_3-state_test--all_zero_bytes]`: skipped: unwrapped blob transactions are not supported by `execute`
- `test_access_list_data_cost_edge_cases[fork_Amsterdam-tx_type_3-state_test--all_nonzero_bytes]`: skipped: unwrapped blob transactions are not supported by `execute`
- `test_access_list_data_cost_edge_cases[fork_Amsterdam-tx_type_2-state_test--all_zero_bytes]`: [0xb15e5ab0e19668d1dc89150a36a99e7692952a7634f418f2d57d5813bb96ae89](https://hoodi.etherscan.io/tx/0xb15e5ab0e19668d1dc89150a36a99e7692952a7634f418f2d57d5813bb96ae89)
- `test_access_list_data_cost_edge_cases[fork_Amsterdam-tx_type_2-state_test--all_nonzero_bytes]`: [0xeeb0a7033dbe76f26f8cc130b4c0d74c1e6f1dcdf4f5c403a63cde643b0980a9](https://hoodi.etherscan.io/tx/0xeeb0a7033dbe76f26f8cc130b4c0d74c1e6f1dcdf4f5c403a63cde643b0980a9)
- `test_access_list_data_cost_edge_cases[fork_Amsterdam-tx_type_1-state_test--all_zero_bytes]`: [0x9dc778a3737edc47a07fe88e16460c9353213a092fa6d7afeb7a257a201f6075](https://hoodi.etherscan.io/tx/0x9dc778a3737edc47a07fe88e16460c9353213a092fa6d7afeb7a257a201f6075)
- `test_access_list_data_cost_edge_cases[fork_Amsterdam-tx_type_1-state_test--all_nonzero_bytes]`: [0xf0738be8e69e8dec2c8fc6ac5f753930c620d86aa73fb1d136b7b0c8728e11e7](https://hoodi.etherscan.io/tx/0xf0738be8e69e8dec2c8fc6ac5f753930c620d86aa73fb1d136b7b0c8728e11e7)

#### ETH Used

0.019671 ETH

#### Outcome

✅ PASS

- Re-run with the test fixes from [ethereum/execution-specs#4197](https://github.com/ethereum/execution-specs/pull/4197), including its review change that skips type 3 only under `execute`.
- First run (EELS commit above): 18/24 passed. All six failures were type 3 transactions, which `execute` cannot send.

```
============================= test session starts ==============================
platform darwin -- Python 3.11.13, pytest-8.4.2, pluggy-1.6.0
Start seed for EOA: *
Generating fixtures for: Amsterdam
execute ref: 3efc24fc8e93fc5cbda33b637af0d7c5babd7895
Log file: logs/execute-remote-20261217-070750-main.log
rootdir: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs
configfile: packages/testing/src/execution_testing/cli/pytest_commands/pytest_ini_files/pytest-execute.ini
plugins: regex-0.2.0, html-4.1.1, xdist-3.8.0, json-report-1.5.0, metadata-3.1.1, cov-4.1.0, custom-report-1.0.1
 pytest-regex selected 24 tests to run for regex: .*
collected 24 items

tests/amsterdam/eip7981_increase_access_list_cost/test_eip_mainnet.py . [ 1/24]
...ssss..........ss....                                                 [24/24]

=============================== warnings summary ===============================
.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812
  /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; execution_testing.cli.pytest_commands.plugins.execute.pre_alloc
    self.import_plugin(arg, consider_entry_points=True)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
- Log file: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/logs/execute-remote-20261217-070750-main.log -
============= 18 passed, 6 skipped, 1 warning in 686.58s (0:11:26) =============
```

### - [EIP-7997: Deterministic Factory Contract](https://eips.ethereum.org/EIPS/eip-7997)

#### Description

Verify the canonical factory code is present without assuming a nonce or balance.

#### Command

```
uv run execute remote --fork=Amsterdam -m mainnet tests/amsterdam/eip7997_deterministic_factory_contract/test_eip_mainnet.py --rpc-seed-key $HOODI_RPC_SEED_KEY --rpc-endpoint $HOODI_RPC_ENDPOINT --chain-id $HOODI_CHAIN_ID
```

#### Transaction Hashes

- `test_eip_7997[fork_Amsterdam-state_test]`: [0xb08498087f7084cbf4361b9b61ff0b35ef584a202c474af6c930a54036ae2639](https://hoodi.etherscan.io/tx/0xb08498087f7084cbf4361b9b61ff0b35ef584a202c474af6c930a54036ae2639)

#### ETH Used

0.001634 ETH

#### Outcome

✅ PASS

```
============================= test session starts ==============================
platform darwin -- Python 3.11.13, pytest-8.4.2, pluggy-1.6.0
Start seed for EOA: *
Generating fixtures for: Amsterdam
execute ref: 0e5e8db25af8371453444d6c8778966a47d219b0
Log file: logs/execute-remote-20261216-141555-main.log
rootdir: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs
configfile: packages/testing/src/execution_testing/cli/pytest_commands/pytest_ini_files/pytest-execute.ini
plugins: regex-0.2.0, html-4.1.1, xdist-3.8.0, json-report-1.5.0, metadata-3.1.1, cov-4.1.0, custom-report-1.0.1
 pytest-regex selected 1 tests to run for regex: .*
collected 1 item

tests/amsterdam/eip7997_deterministic_factory_contract/test_eip_mainnet.py . [1/1]

=============================== warnings summary ===============================
.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812
  /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; execution_testing.cli.pytest_commands.plugins.execute.pre_alloc
    self.import_plugin(arg, consider_entry_points=True)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
- Log file: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/logs/execute-remote-20261216-141555-main.log -
======================== 1 passed, 1 warning in 33.11s =========================
```

### - [EIP-8024: Backward Compatible SWAPN, DUPN, EXCHANGE](https://eips.ethereum.org/EIPS/eip-8024)

#### Description

Execute DUPN, SWAPN and EXCHANGE and check each moves the expected value to the top of the stack.

#### Command

```
uv run execute remote --fork=Amsterdam -m mainnet tests/amsterdam/eip8024_dupn_swapn_exchange/test_eip_mainnet.py --rpc-seed-key $HOODI_RPC_SEED_KEY --rpc-endpoint $HOODI_RPC_ENDPOINT --chain-id $HOODI_CHAIN_ID
```

#### Transaction Hashes

- `test_stack_access_opcodes_mainnet[fork_Amsterdam-state_test]`: [0x3721916dd275762d2881a224dbc0b34a8c5dc9157e3b4c11c65fb717cb372685](https://hoodi.etherscan.io/tx/0x3721916dd275762d2881a224dbc0b34a8c5dc9157e3b4c11c65fb717cb372685)

#### ETH Used

0.001619 ETH

#### Outcome

✅ PASS

```
============================= test session starts ==============================
platform darwin -- Python 3.11.13, pytest-8.4.2, pluggy-1.6.0
Start seed for EOA: *
Generating fixtures for: Amsterdam
execute ref: 0e5e8db25af8371453444d6c8778966a47d219b0
Log file: logs/execute-remote-20261216-141633-main.log
rootdir: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs
configfile: packages/testing/src/execution_testing/cli/pytest_commands/pytest_ini_files/pytest-execute.ini
plugins: regex-0.2.0, html-4.1.1, xdist-3.8.0, json-report-1.5.0, metadata-3.1.1, cov-4.1.0, custom-report-1.0.1
 pytest-regex selected 1 tests to run for regex: .*
collected 1 item

tests/amsterdam/eip8024_dupn_swapn_exchange/test_eip_mainnet.py .         [1/1]

=============================== warnings summary ===============================
.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812
  /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; execution_testing.cli.pytest_commands.plugins.execute.pre_alloc
    self.import_plugin(arg, consider_entry_points=True)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
- Log file: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/logs/execute-remote-20261216-141633-main.log -
======================== 1 passed, 1 warning in 33.89s =========================
```

### - [EIP-8037: State Creation Gas Cost Increase](https://eips.ethereum.org/EIPS/eip-8037)

#### Description

Execute a zero-to-nonzero SSTORE, a CREATE and a contract creation transaction under the new state gas costs.

#### Command

```
uv run execute remote --fork=Amsterdam -m mainnet tests/amsterdam/eip8037_state_creation_gas_cost_increase/test_eip_mainnet.py --rpc-seed-key $HOODI_RPC_SEED_KEY --rpc-endpoint $HOODI_RPC_ENDPOINT --chain-id $HOODI_CHAIN_ID
```

#### Transaction Hashes

- `test_sstore_zero_to_nonzero[fork_Amsterdam-state_test]`: [0x3160721910400836ca533c18ec5dca1f376807faf838096daef7b94a86ffe75b](https://hoodi.etherscan.io/tx/0x3160721910400836ca533c18ec5dca1f376807faf838096daef7b94a86ffe75b)
- `test_create_charges_state_gas[fork_Amsterdam-state_test]`: [0x3ee5995424e137ae10f49f45d0155279ecd91d11336e772b49ede58e813651ab](https://hoodi.etherscan.io/tx/0x3ee5995424e137ae10f49f45d0155279ecd91d11336e772b49ede58e813651ab)
- `test_create_tx_deploys_contract[fork_Amsterdam-state_test]`: [0x6c7cc9cb7b2a01d9c22e5a1b6d519982bcda300aa197103fab38a23064effbac](https://hoodi.etherscan.io/tx/0x6c7cc9cb7b2a01d9c22e5a1b6d519982bcda300aa197103fab38a23064effbac)

#### ETH Used

0.003072 ETH

#### Outcome

✅ PASS

```
============================= test session starts ==============================
platform darwin -- Python 3.11.13, pytest-8.4.2, pluggy-1.6.0
Start seed for EOA: *
Generating fixtures for: Amsterdam
execute ref: 0e5e8db25af8371453444d6c8778966a47d219b0
Log file: logs/execute-remote-20261216-141711-main.log
rootdir: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs
configfile: packages/testing/src/execution_testing/cli/pytest_commands/pytest_ini_files/pytest-execute.ini
plugins: regex-0.2.0, html-4.1.1, xdist-3.8.0, json-report-1.5.0, metadata-3.1.1, cov-4.1.0, custom-report-1.0.1
 pytest-regex selected 3 tests to run for regex: .*
collected 3 items

tests/amsterdam/eip8037_state_creation_gas_cost_increase/test_eip_mainnet.py . [1/3]
..                                                                        [3/3]

=============================== warnings summary ===============================
.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812
  /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; execution_testing.cli.pytest_commands.plugins.execute.pre_alloc
    self.import_plugin(arg, consider_entry_points=True)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
- Log file: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/logs/execute-remote-20261216-141711-main.log -
=================== 3 passed, 1 warning in 91.75s (0:01:31) ====================
```

### - [EIP-8038: State-Access Gas Cost Update](https://eips.ethereum.org/EIPS/eip-8038)

#### Description

Run one minimal success case per repriced operation: SSTORE, cold CALL with value, EXTCODESIZE, CREATE, SELFDESTRUCT and EIP-7702 authorizations.

#### Command

```
uv run execute remote --fork=Amsterdam -m mainnet tests/amsterdam/eip8038_state_access_gas_cost_increase/test_eip_mainnet.py --rpc-seed-key $HOODI_RPC_SEED_KEY --rpc-endpoint $HOODI_RPC_ENDPOINT --chain-id $HOODI_CHAIN_ID
```

#### Transaction Hashes

- `test_sstore_zero_to_nonzero[fork_Amsterdam-state_test]`: [0xa6a6a3de12598a037f59ad138cbf1ec44f62917477e6758de6548e571967b9e2](https://hoodi.etherscan.io/tx/0xa6a6a3de12598a037f59ad138cbf1ec44f62917477e6758de6548e571967b9e2)
- `test_cold_call_with_value[fork_Amsterdam-state_test]`: [0xb9d07aa100e0ed1d2fc86b15047febfec02e18ae67eb333cc37fffedf7853978](https://hoodi.etherscan.io/tx/0xb9d07aa100e0ed1d2fc86b15047febfec02e18ae67eb333cc37fffedf7853978)
- `test_extcodesize[fork_Amsterdam-state_test]`: [0xb8977d974c71850a67a8078c49d04f170ccd271c8bbc1b622ff4b535c0127076](https://hoodi.etherscan.io/tx/0xb8977d974c71850a67a8078c49d04f170ccd271c8bbc1b622ff4b535c0127076)
- `test_create_deploys_contract[fork_Amsterdam-state_test]`: [0xf098047852b0a5407cf9c6dae5b81d0899313bb996e77e701f3f1f75ba2cef93](https://hoodi.etherscan.io/tx/0xf098047852b0a5407cf9c6dae5b81d0899313bb996e77e701f3f1f75ba2cef93)
- `test_selfdestruct_funds_new_account[fork_Amsterdam-state_test]`: [0xe854352ce38f32d728f33772de920a037ef4d5788ce9b73975d87a4600a60560](https://hoodi.etherscan.io/tx/0xe854352ce38f32d728f33772de920a037ef4d5788ce9b73975d87a4600a60560)
- `test_auth_installs_delegation[fork_Amsterdam-state_test]`: [0xd9cbed82712fd8c29534304f20e9124da575803f865104b7b46b47f56ce3e7c0](https://hoodi.etherscan.io/tx/0xd9cbed82712fd8c29534304f20e9124da575803f865104b7b46b47f56ce3e7c0)
- `test_existing_authority_refund[fork_Amsterdam-state_test]`: [0xfff3a84a55b66fcf5f7408cb18c75fd2956aa3d670a727a0ce98f0a2fa7399c5](https://hoodi.etherscan.io/tx/0xfff3a84a55b66fcf5f7408cb18c75fd2956aa3d670a727a0ce98f0a2fa7399c5)

#### ETH Used

0.009175 ETH

#### Outcome

✅ PASS

```
============================= test session starts ==============================
platform darwin -- Python 3.11.13, pytest-8.4.2, pluggy-1.6.0
Start seed for EOA: *
Generating fixtures for: Amsterdam
execute ref: 0e5e8db25af8371453444d6c8778966a47d219b0
Log file: logs/execute-remote-20261216-141906-main.log
rootdir: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs
configfile: packages/testing/src/execution_testing/cli/pytest_commands/pytest_ini_files/pytest-execute.ini
plugins: regex-0.2.0, html-4.1.1, xdist-3.8.0, json-report-1.5.0, metadata-3.1.1, cov-4.1.0, custom-report-1.0.1
 pytest-regex selected 7 tests to run for regex: .*
collected 7 items

tests/amsterdam/eip8038_state_access_gas_cost_increase/test_eip_mainnet.py . [1/7]
......                                                                    [7/7]

=============================== warnings summary ===============================
.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812
  /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; execution_testing.cli.pytest_commands.plugins.execute.pre_alloc
    self.import_plugin(arg, consider_entry_points=True)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
- Log file: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/logs/execute-remote-20261216-141906-main.log -
=================== 7 passed, 1 warning in 250.75s (0:04:10) ===================
```

### - [EIP-8246: Remove SELFDESTRUCT Burn](https://eips.ethereum.org/EIPS/eip-8246)

#### Description

Self-destruct a contract to itself during creation, both from a creation transaction and from a factory CREATE, and check the balance is kept.

#### Command

```
uv run execute remote --fork=Amsterdam -m mainnet tests/amsterdam/eip8246_selfdestruct_no_burn/test_eip_mainnet.py --rpc-seed-key $HOODI_RPC_SEED_KEY --rpc-endpoint $HOODI_RPC_ENDPOINT --chain-id $HOODI_CHAIN_ID
```

#### Transaction Hashes

- `test_create_tx_selfdestruct_to_self_keeps_balance[fork_Amsterdam-state_test]`: [0xf5376204e9ed19b831887d5c85ce86192e327cba61631cc47a62fe8bff1d8b13](https://hoodi.etherscan.io/tx/0xf5376204e9ed19b831887d5c85ce86192e327cba61631cc47a62fe8bff1d8b13)
- `test_factory_create_selfdestruct_to_self_keeps_balance[fork_Amsterdam-state_test]`: [0xd98185343f054bf0b0997ac75c7798aff72669862952c201a81e71b1c6911dad](https://hoodi.etherscan.io/tx/0xd98185343f054bf0b0997ac75c7798aff72669862952c201a81e71b1c6911dad)

#### ETH Used

0.002422 ETH

#### Outcome

✅ PASS

```
============================= test session starts ==============================
platform darwin -- Python 3.11.13, pytest-8.4.2, pluggy-1.6.0
Start seed for EOA: *
Generating fixtures for: Amsterdam
execute ref: 0e5e8db25af8371453444d6c8778966a47d219b0
Log file: logs/execute-remote-20261216-142335-main.log
rootdir: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs
configfile: packages/testing/src/execution_testing/cli/pytest_commands/pytest_ini_files/pytest-execute.ini
plugins: regex-0.2.0, html-4.1.1, xdist-3.8.0, json-report-1.5.0, metadata-3.1.1, cov-4.1.0, custom-report-1.0.1
 pytest-regex selected 2 tests to run for regex: .*
collected 2 items

tests/amsterdam/eip8246_selfdestruct_no_burn/test_eip_mainnet.py ..       [2/2]

=============================== warnings summary ===============================
.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812
  /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; execution_testing.cli.pytest_commands.plugins.execute.pre_alloc
    self.import_plugin(arg, consider_entry_points=True)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
- Log file: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/logs/execute-remote-20261216-142335-main.log -
=================== 2 passed, 1 warning in 65.99s (0:01:05) ====================
```

### - [EIP-8282: Builder Execution Requests](https://eips.ethereum.org/EIPS/eip-8282)

#### Description

Make builder deposit and exit requests.

#### Command

```
uv run execute remote --fork=Amsterdam -m mainnet tests/amsterdam/eip8282_builder_execution_requests/test_eip_mainnet.py --rpc-seed-key $HOODI_RPC_SEED_KEY --rpc-endpoint $HOODI_RPC_ENDPOINT --chain-id $HOODI_CHAIN_ID
```

#### Transaction Hashes

- `test_eip_8282[fork_Amsterdam-blockchain_test-single_builder_exit_request]`: [0xa012cd4670989e4dc6192c66e71ffc56f2d6a895fa947bb1a7fb936ab2cbfb5a](https://hoodi.etherscan.io/tx/0xa012cd4670989e4dc6192c66e71ffc56f2d6a895fa947bb1a7fb936ab2cbfb5a)
- `test_eip_8282[fork_Amsterdam-blockchain_test-single_builder_deposit_and_exit_request]`: [0x17664bf35faaf6de5865273f9dbc47feddf4c2b774c34c1b2f7232b531722126](https://hoodi.etherscan.io/tx/0x17664bf35faaf6de5865273f9dbc47feddf4c2b774c34c1b2f7232b531722126), [0xb87c1202c5aafd190eb7796c77473d3d09fd12b0988ba61c378bf3ca19b3cbd1](https://hoodi.etherscan.io/tx/0xb87c1202c5aafd190eb7796c77473d3d09fd12b0988ba61c378bf3ca19b3cbd1)

#### ETH Used

1.003262 ETH

#### Outcome

✅ PASS

```
============================= test session starts ==============================
platform darwin -- Python 3.11.13, pytest-8.4.2, pluggy-1.6.0
Start seed for EOA: *
Generating fixtures for: Amsterdam
execute ref: 0e5e8db25af8371453444d6c8778966a47d219b0
Log file: logs/execute-remote-20261216-142800-main.log
rootdir: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs
configfile: packages/testing/src/execution_testing/cli/pytest_commands/pytest_ini_files/pytest-execute.ini
plugins: regex-0.2.0, html-4.1.1, xdist-3.8.0, json-report-1.5.0, metadata-3.1.1, cov-4.1.0, custom-report-1.0.1
 pytest-regex selected 2 tests to run for regex: .*
collected 2 items

tests/amsterdam/eip8282_builder_execution_requests/test_eip_mainnet.py .. [2/2]

=============================== warnings summary ===============================
.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812
  /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/.venv/lib/python3.11/site-packages/_pytest/config/__init__.py:812: PytestAssertRewriteWarning: Module already imported so cannot be rewritten; execution_testing.cli.pytest_commands.plugins.execute.pre_alloc
    self.import_plugin(arg, consider_entry_points=True)

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
- Log file: /Users/caijiacheng/Documents/Ethereum/eels-worktree/execution-specs/logs/execute-remote-20261216-142800-main.log -
=================== 2 passed, 1 warning in 75.11s (0:01:15) ====================
```
