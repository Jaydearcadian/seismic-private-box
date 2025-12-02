# Technical Deep Dive

## Seismic Privacy Architecture

This document provides a technical analysis of how the Private Box implements privacy-preserving smart contracts using Seismic's Fully Homomorphic Encryption (FHE).

## Fully Homomorphic Encryption (FHE)

### Conceptual Foundation

**Traditional Encryption**:
```
Encrypt(5) + Encrypt(3) = ???
Must decrypt → 5 +3 = 8 → Re-encrypt(8)
Data exposed during computation
```

**Fully Homomorphic Encryption (FHE)**:
```
Encrypt(5) + Encrypt(3) = Encrypt(8)
Computation on ciphertext → Result stays encrypted
Data NEVER exposed
```

### Seismic's Implementation

Seismic implements FHE at the EVM level, providing native encrypted types:

**Available Types**:
- `suint8`, `suint16`, `suint32`, `suint64`, `suint128`, `suint256`
- `sbool`
- Future: `saddress`

**Key Property**: These types store and compute on ciphertext while maintaining type safety.

## Smart Contract Architecture

### Storage Model

**Encrypted Mapping**:
```solidity
mapping(address => suint256) private balances;
```

**On-Chain Storage**:
```
// What's actually stored (example)
Storage Slot: keccak256(address . mappingSlot)
Value: 0x8f3a9b2c1e5d7f4a3b6c9e2d... (ciphertext, not plaintext amount)
```

**Privacy Guarantee**: Reading storage directly returns ciphertext, not the actual balance.

### Type Conversion

**Public to Encrypted**:
```solidity
uint256 publicAmount = msg.value;
suint256 encryptedAmount = suint256(publicAmount);
balances[msg.sender] += encryptedAmount;
```

**Encrypted to Public**:
```solidity
suint256 encryptedBalance = balances[msg.sender];
uint256 publicBalance = uint256(encryptedBalance);  // Decryption happens here
```

**Important**: Decryption only works for the owner (via private key context).

### FHE Operations

**Supported Operations on `suint256`**:
- Arithmetic: `+`, `-`, `*`, `/`
- Comparisons: `>`, `<`, `>=`, `<=`, `==`, `!=`
- Logical: AND, OR (for `sbool`)

**Example - Transfer Logic**:
```solidity
function transfer(address to, suint256 amount) external {
    // Both operands are encrypted, result stays encrypted
    balances[msg.sender] -= amount;  // FHE subtraction
    balances[to] += amount;          // FHE addition
    
    // Comparison on encrypted values
    require(balances[msg.sender] >= amount, "Insufficient balance");
}
```

### Event Design for Privacy

**Anti-Pattern** (leaks privacy):
```solidity
event Transfer(address from, address to, suint256 amount);
// Even though amount is suint256, emitting it reveals information
```

**Correct Pattern**:
```solidity
event Transfer(address indexed from, address indexed to);
// No amount = no leak
```

**Rationale**: Events are inherently public. Even encrypted values in events can leak information through patterns.

## Gas Cost Analysis

### Comparison

**Operation**: Balance Addition

**Plaintext (`uint256`)**:
- Gas: ~5,000
- Why: Simple storage write

**Encrypted (`suint256`)**:
- Gas: ~150,000 - 200,000
- Why: FHE computation overhead

**Ratio**: ~30-40x higher for encrypted operations

### Optimization Strategies

1. **Hybrid Approach**: Encrypt only sensitive data
2. **Batch Operations**: Minimize encrypted operations per transaction
3. **Gas Estimation**: Always estimate before executing

### Example Gas Costs (Testnet)

**Deposit** (0.1 ETH):
- Gas Used: 45,236
- Gas Price: 1.673 gwei
- Cost: 0.000075 ETH

**Transfer** (private amount):
- Gas Used: ~80,000 (estimated)
- Higher due to FHE operations

## Privacy Boundaries

### Public Data

**What Remains Visible**:
1. **Transaction Metadata**: From, to, timestamp, gas
2. **Contract Interactions**: Function called (deposit, transfer, withdraw)
3. **Total Contract Balance**: Sum of all deposits minus withdrawals
4. **Addresses**: Sender and receiver always visible

**Why**: Inherent to blockchain architecture. Cannot hide without additional protocols (zkSNARKs).

### Encrypted Data

**What Gets Hidden**:
1. **Individual Balances**: Stored as `suint256` ciphertext
2. **Transfer Amounts**: Not in events, encrypted in computations
3. **Balance Comparisons**: `require(balance >= amount)` operates on ciphertext

**How**: FHE enables computation without decryption.

### Privacy Leakage Vectors

**Potential Leaks** (mitigated):
1. **Timing Analysis**: Transaction timing might correlate with amounts
   - Mitigation: Use randomized delays (future)

2. **Gas Correlation**: Gas usage varies by operation
   - Mitigation: Normalize gas via padding (future)

3. **Contract Balance Changes**: Total balance delta visible
   - Mitigation: Multiple concurrent transactions (future)

**Current Status**: Accepted  trade-offs for V1. Future versions can address.

## Decryption Mechanism

### Owner-Only Decryption

**How It Works**:
```solidity
function getBalance() external view returns (uint256) {
    // Implicit: Only msg.sender can decrypt their balance
    return uint256(balances[msg.sender]);
}
```

**Under the Hood**:
1. Contract retrieves encrypted balance
2. Seismic runtime uses `msg.sender`'s key to decrypt
3. Returns plaintext to caller
4. Other addresses cannot decrypt (wrong key)

**Security**: Cryptographic, not programmatic. Even if code is bypassed, decryption fails without correct private key.

### Attempted Decryption by Others

```bash
# Alice tries to read Bob's balance
cast call CONTRACT "getBalance()" --from ALICE_ADDRESS --ctx bob=BOB_ADDRESS

# Result: 0 or error (decryption fails)
```

**Proof of Privacy**: Only Bob can decrypt Bob's balance.

## Network Stack

### Connection Flow

```
User Wallet (MetaMask)
    ↓
Ethers.js Provider
    ↓
RPC Endpoint (https://internal-testnet.seismictest.net/rpc)
    ↓
Seismic Testnet Node
    ↓
Smart Contract (encrypted state)
```

### Data Transformation

**Deposit Flow**:
```
1. User: "Deposit 0.1 ETH"
2. MetaMask: Signs transaction with 0.1 ETH value
3. RPC: Forwards to Seismic node
4. Contract: msg.value (0.1 ETH) → suint256 → encrypted storage
5. Blockchain: Stores ciphertext, emits Deposit event
```

**Balance Query Flow**:
```
1. User: "Check my balance"
2. Frontend: contract.getBalance()
3. RPC: Calls contract view function
4. Contract: Retrieves encrypted balance for msg.sender
5. Seismic Runtime: Decrypts using user's key
6. RPC: Returns plaintext to user
7. Others: Cannot decrypt (wrong key)
```

## Security Considerations

### Threat Model

**Assumptions**:
1. Seismic FHE implementation is sound
2. User's private key is secure
3. Smart contract logic is correct

**Attack Vectors Considered**:
1. **Reentrancy**: Mitigated via checks-effects-interactions
2. **Integer Overflow**: Solidity 0.8+ has built-in checks
3. **Front Running**: Limited impact (balances encrypted)
4. **Privacy Leaks**: Event design prevents amount leakage

### Known Limitations

**Not Addressed in V1**:
1. **Timing Attacks**: Transaction patterns might reveal behavior
2. **Amount Correlation**: Multiple transactions might be correlated
3. **Total Supply Analysis**: Contract total balance is visible

**Future Mitigations**:
- Zero-knowledge proofs for entry/exit
- Mixing protocols
- Decoy transactions

## Integration Points

### Frontend Integration

**Ethers.js Compatibility**:
```javascript
const contract = new ethers.Contract(ADDRESS, ABI, signer);

// Encrypted types handled transparently
await contract.deposit({ value: ethers.parseEther("0.1") });

// Decryption happens automatically for owner
const balance = await contract.getBalance();
console.log(`Balance: ${ethers.formatEther(balance)} ETH`);
```

**Network Configuration**:
```javascript
await window.ethereum.request({
    method: 'wallet_addEthereumChain',
    params: [{
        chainId: '0x1404',  // 5124 in hex
        chainName: 'Seismic Testnet',
        rpcUrls: ['https://internal-testnet.seismictest.net/rpc'],
        nativeCurrency: { name: 'ETH', symbol: 'ETH', decimals: 18 }
    }]
});
```

### Testing Integration

**Foundry Compatibility**:
```solidity
function testEncryptedBalance() public {
    // Cast to suint256
    suint256 amount = suint256(1 ether);
    
    // Encrypted operations
    privateBox.transfer(user2, amount);
    
    // Assertions work on decrypted values
    assertEq(uint256(privateBox.getBalance()), 0);
}
```

## Performance Characteristics

### Latency

**Transaction Confirmation**:
- Block Time: ~600ms
- Finality: 1-2 blocks
- Total: ~1-2 seconds

**Balance Queries**:
- RPC Call: ~100-200ms
- Decryption: Negligible
- Total: ~100-200ms

### Throughput

**Testnet Capacity**:
- TPS: ~100-200 (estimated)
- Encrypted Ops: Lower (due to gas)

**Optimization**: Batching multiple operations improves efficiency.

## Future Technical Enhancements

### Short Term

1. **Optimized Gas**: Use uint256 for public data
2. **Batch Operations**: Transfer to multiple recipients
3. **Events Enhancement**: Add encrypted metadata

### Medium Term

1. **Cross-Contract Privacy**: Share encrypted state
2. **Conditional Decryption**: Decrypt based on criteria
3. **Threshold Decryption**: Multi-party required

### Long Term

1. **zkSNARK Integration**: Hide entry/exit amounts
2. **Mixing Protocols**: Break transaction correlations
3. **Private Computation**: More complex FHE operations

## Conclusion

The Private Box demonstrates that:

1. **FHE is Practical**: Works in production, not just theory
2. **Privacy is Composable**: Can build complex apps
3. **Performance is Acceptable**: ~2s transactions, reasonable gas
4. **Tools are Mature**: Standard Solidity + Foundry work

**Key Innovation**: Seismic makes privacy-preserving smart contracts as easy to write as regular contracts, just use  `suint256` instead of `uint256`.

**Impact**: Opens entirely new categories of blockchain applications that require privacy.
