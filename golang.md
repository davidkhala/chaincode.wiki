# fabric-contract-api-go
chaincode container panic due to:
- Contracts are required to have at least 1 (non-ignored) public method.
  - Method names that have been ignored: GetAfterTransaction, GetBeforeTransaction, GetInfo, GetName, GetTransactionContextHandler, GetUnknownTransaction, GetIgnoredFunctions and GetEvaluateTransactions
- contains invalid single return type. Type cid.ClientIdentity not a valid return type.
  - Expected a struct or one of the basic types error, bool, float32, float64, int, int16, int32, int64, int8, interface, string, uint, uint16, uint32, uint64 and uint8 or an array/slice of these

evaluate call to endorser returned error due to:
- Blank function name passed

Multiple Contracts 
- By default, the first contract in the `contractapi.NewChaincode(...)` is the default contract. Call to default contract public function doesn't need to specify namespace
- Contract namespace is the contract's struct name
- Call to public function in contract, the first parameter (aka `fcn`) should be in format of `${contract namespace}:${public function name}`


# History
- best practice for errors in golang chaincode: https://hyperledger-fabric.readthedocs.io/en/release-1.4/error-handling.html
  - [2.0] align `shim.NewLogger` removal [FAB-15366](https://jira.hyperledger.org/browse/FAB-15366)
- [2.0] dependency on fabric-core is now split to 
    ```
      "github.com/hyperledger/fabric-chaincode-go"
      "github.com/hyperledger/fabric-protos-go"
    ```
- `github.com/hyperledger/fabric/core/chaincode/shim/ext/entities` is removed in [FAB-16213](https://jira.hyperledger.org/browse/FAB-16213)
- `lscc.go` depends on fabric core, but it is deprecated and giving way to `_lifecycle`
    ```
    github.com/hyperledger/fabric/core/common/ccprovider
    ```