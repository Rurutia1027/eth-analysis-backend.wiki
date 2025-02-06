### BeaconChain ER Diagram 
<img width="1037" alt="Screenshot 2025-02-06 at 13 15 01" src="https://github.com/user-attachments/assets/01a8925a-5aa9-42a7-bb13-aea4e39f9039" />

- `beacon_issuance` represents the new token issuance data in the Ethereum 2.0 network. It records the amount of **gwei** issued corresponding to each state root. 
- This is **not** the total transaction amount within a specific slot but rather the new token issuance related to network inflation. 
- Whenever a validator proposes a new block, they receive a certain amount of rewards according to the network protocol. These rewards are reflected in `beacon_issuance`.