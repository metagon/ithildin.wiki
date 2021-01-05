# Welcome to the Ithildin wiki!

## Currently implemented and planned strategies for detecting patterns

| Pattern        | Description | Status  |
| :------------- | :---------  | :------ |
| Ownership      | This pattern aims at restricting functions to specific addresses. For example the owner of the contract is specified in the constructor and only that account is allowed to access a function and change the contract\'s state. | :straight_ruler: Evaluation Needed |
| X-Confirmation | This pattern protects functions from being executed unless a condition related to the current block number is met. For example one might want to wait for a certain number of blocks to have passed before a transaction is marked as valid or confirmed. | :straight_ruler: Evaluation Needed |
| Hash Lock      | This pattern aims at providing authentication when the account is not known in advance. A secret is fixed off-chain and hashed, and the hash gets submitted to the contract. Later, the holder of the secret can submit it to the contract, the contract checks the secret\'s hash against the stored one, and if they match the protected logic gets executed. | :x: Temporarily Disabled (see [issue 5](https://github.com/metagon/ithildin/issues/5)) |
| Role Based Access Control | TODO | :date: Planned |
| Multiple Authorization | TODO | :date: Planned |
