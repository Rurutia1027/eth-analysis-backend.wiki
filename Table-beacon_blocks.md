### BeaconChain ER Diagram 
<img width="1037" alt="Screenshot 2025-02-06 at 13 15 01" src="https://github.com/user-attachments/assets/01a8925a-5aa9-42a7-bb13-aea4e39f9039" />

`beacon_block` represents block information on the Beacon Chain, primarily identified by the `block_root` which uniquely identifies each block. 

### `beacon_block` Field Explanations
- **state_root**: A foreign key pointing to the `beacon_states` table, representing the chain state after the block is submitted.
- **parent_root**: The hash of the parent block. The Genesis Block's `parent_root` is typically set to zero or a fixed initial value. 
- **deposit_sum**: The total amount of all deposit transactions within the block. 
- **deposit_sum_aggregated**: The aggregated total of deposits, possibly representing the cumulative value after multiple validator deposits. 
- **withdrawal_sum**: The total amount of withdrawals in the block. 
- **withdrawal_sum_aggregated**: The aggregated total of withdrawals. 

### Analogy with the Execution Layer: 
- **Deposit**: is analogous to the execution layer's input, where each deposit represents the flow of funds into a validator's deposit pool.
- **Withdrawal**: is similar to output, representing funds withdrawn by a validator or user from the chain. 


### `deposit_sum_aggregated` and `withdrawal_sum_aggregated` in `beacon_blocks`

In the `beacon_blocks` table, `deposit_sum_aggrgated` and `withdrawal_sum_aggregated` represent the **aggregated values** of all deposits and withdrawals in a specific block, calculated by iterating over all related transaction items (such as deposit transitions, withdrawal transactions) within the same **slot**. 

### Input and Output Analogy to the Execution Layer 

In the Ethereum execution layer, there are typically the concepts of input and output, especially during the execution of transactions. In the Beacon Chain, **deposits** and **withdrawals** play similar roles to **inputs** and **outputs**.

- **Deposit** -> **Input**: 

A deposit transaction is the flow of funds into the validator pool. Each deposit represents an input, meaning the funds are placed into the Ethereum 2.0 validator pool. 


- **Withdrawal** -> **Output**:  

A withdrawal transaction is the outflow of the funds. Validator or users withdraw funds from the chain, which is similar to execution layer transaction outputs, representing the withdrawal of funds from the chain to an external account or user wallet. 