# fabric-contract-api-go
- Contracts are required to have at least 1 (non-ignored) public method.
  - Method names that have been ignored: GetAfterTransaction, GetBeforeTransaction, GetInfo, GetName, GetTransactionContextHandler, GetUnknownTransaction, GetIgnoredFunctions and GetEvaluateTransactions
  - otherwise, the chaincode container panic