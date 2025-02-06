### BeaconChain ER Diagram 
<img width="1037" alt="Screenshot 2025-02-06 at 13 15 01" src="https://github.com/user-attachments/assets/01a8925a-5aa9-42a7-bb13-aea4e39f9039" />


### Role of `beacon_validators_balance` in the Beacon Chain 
The `beacon_validators_balance` records the balance status of validators across different slots. It can be used to track a validator's income(measured in gwei) within various slots, with these earnings coming from rewards for validating(BeaconChain is focused on PoS instead of PoW) and proposing blocks. 

### `beacon_validators_balanace` Interaction with `beacon_states#slot`: 

- Through a foreign key relationship with `state_root`, the system can determine changes in validator balances within a specific slot.
- The timestamp can be mapped to a specific slot by calculating the corresponding slot number based on the **GENESIS_TIMESTAMP**.
- The validation rewards for each slot are reflected in the gwei field, representing the earning within that slot. 