### BeaconChain ER Diagram 
<img width="1037" alt="Screenshot 2025-02-06 at 13 15 01" src="https://github.com/user-attachments/assets/01a8925a-5aa9-42a7-bb13-aea4e39f9039" />


### Role of `state_root` in the Beacon Chain 
The `state_root` serves as a core anchor in the Beacon Chain, functioning similarly to the 'state tree' root node in traditional blockchains. It is the root hash of a **Merkle tree**, representing the global state of the chain at a given point in time. Whenever there's a change in the chain's state -- such as validator balance updates or the addition of new blocks -- the `state_root` is updated accordingly.

#### `state_root` role in Epochs and Slots: 
- **Slot**: Each slot(approximately 12 seconds) corresponds to a snapshot of the chain's state. The `state_root` records the chain's state at the end of that slot. 
- **Epoch**: An epoch consists of 32 slots. At the end of each epoch, the system performs state summarization and consistency checks. The `state_root` helps track state changes throughout the epoch and ensures final consistency. 

#### BeaconChain's BeaconState class definition in Rust (simple version): 

```rust 
#[derive(Debug, Clone)]
struct BeaconState {
    slot: u64,                      // Current slot number
    validator_balances: Vec<u64>,   // Balances of validators
    randao_mixes: Vec<[u8; 32]>,    // Randomness mixes (RANDAO values)
    block_roots: Vec<[u8; 32]>,     // Historical block roots (state_root hashes)
}
```