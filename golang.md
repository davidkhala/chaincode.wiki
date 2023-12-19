# fabric-contract-api-go
chaincode container panic due to:
- Contracts are required to have at least 1 (non-ignored) public method.
  - Method names that have been ignored: GetAfterTransaction, GetBeforeTransaction, GetInfo, GetName, GetTransactionContextHandler, GetUnknownTransaction, GetIgnoredFunctions and GetEvaluateTransactions
- contains invalid single return type. Type cid.ClientIdentity not a valid return type.
  - Expected a struct or one of the basic types error, bool, float32, float64, int, int16, int32, int64, int8, interface, string, uint, uint16, uint32, uint64 and uint8 or an array/slice of these

evaluate call to endorser returned error due to:
- Blank function name passed

multiple contracts 
- By default, the first contract in the `contractapi.NewChaincode(...)` is the default contract. Call to default contract public function doesn't need to specify namespace
- Contract namespace is the contract's struct name
- Call to public function in contract, the first parameter (aka `fcn`) should be in format of `${contract namespace}:${public function name}`
