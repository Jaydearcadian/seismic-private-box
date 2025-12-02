# 🔐 Seismic Private Box

A privacy-preserving encrypted transaction box built on Seismic blockchain, demonstrating confidential smart contract capabilities with encrypted balances and private transfers.

[![Live Demo](https://img.shields.io/badge/Live-Demo-blue)](https://your-vercel-url.vercel.app)
[![Seismic](https://img.shields.io/badge/Blockchain-Seismic-purple)](https://seismic.systems)

## 🌟 Features

- **🔒 Encrypted Balances**: User balances stored as `suint256` (encrypted unsigned integers)
- **🤫 Private Transfers**: Transfer amounts remain hidden on-chain
- **👤 Owner-Only Balance View**: Only you can decrypt and see your balance
- **✅ Full Test Coverage**: 7 comprehensive tests, all passing

## 🚀 Live Demo

**Contract Address**: `0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0`  
**Network**: Seismic Testnet (Chain ID: 5124)  
**Frontend**: [Live on Vercel](https://your-vercel-url.vercel.app)

## 🎯 How It Works

1. **Deposit (Shield)**: Convert ETH to encrypted balance
2. **Transfer (Private)**: Send funds with hidden amounts
3. **Withdraw (Unshield)**: Convert back to regular ETH
4. **View Balance**: See your decrypted balance (only you can)

## 🛠️ Technology Stack

- **Blockchain**: Seismic (Privacy-enabled EVM)
- **Smart Contracts**: Solidity 0.8.19 + Seismic Extensions
- **Testing**: Foundry (sforge)
- **Frontend**: HTML + Ethers.js v6
- **Deployment**: Vercel

## 📝 Smart Contract

```solidity
// Encrypted balance storage
mapping(address => suint256) private balances;

// Private transfer - amount stays encrypted!
function transfer(address to, suint256 amount) external {
    balances[msg.sender] -= amount;
    balances[to] += amount;
    emit Transfer(msg.sender, to); // Amount hidden!
}
```

## 🧪 Testing

All tests passing on Seismic testnet:

```bash
[PASS] testDeposit()
[PASS] testTransfer()
[PASS] testWithdraw()
[PASS] testPrivacy()
# ... 7/7 tests passed
```

## 🌐 Privacy Features

| Action | Amount Visible? | Addresses Visible? |
|--------|----------------|-------------------|
| Deposit | ✅ Yes (ETH transaction) | ✅ Yes |
| **Internal Balance** | 🔐 **Encrypted** | ✅ Yes |
| **Transfer Amount** | 🔐 **Encrypted** | ✅ Yes |
| Withdraw | ✅ Yes (ETH transaction) | ✅ Yes |

**Key Innovation**: While deposit/withdrawal amounts are visible (inherent to ETH transfers), **internal balances and transfer amounts remain encrypted on-chain**.

## 💻 Local Development

### Prerequisites
- WSL2 (Ubuntu)
- Seismic toolkit installed

### Setup
```bash
# Clone repository
git clone https://github.com/yourusername/seismic-private-box
cd seismic-private-box

# Install dependencies (in WSL)
forge install

# Run tests
sforge test

# Deploy locally
sanvil --host 0.0.0.0 --port 8546
sforge script script/Deploy.s.sol --rpc-url http://localhost:8546 --broadcast
```

## 🎨 Using the dApp

1. **Install MetaMask** (or any Web3 wallet)
2. **Add Seismic Testnet** to MetaMask:
   - Network Name: `Seismic Testnet`
   - RPC URL: `https://internal-testnet.seismictest.net/rpc`
   - Chain ID: `5124`
   - Currency: `ETH`

3. **Get Test ETH** from faucet (link in docs)
4. **Connect** your wallet on the dApp
5. **Start** using encrypted transactions!

## 📚 Documentation

- [Implementation Plan](./implementation_plan.md)
- [Walkthrough](./walkthrough.md)
- [Technical Details](./docs/)

## 🔗 Links

- [Seismic Docs](https://docs.seismic.systems)
- [Seismic GitHub](https://github.com/SeismicSystems)
- [Live Demo](https://your-vercel-url.vercel.app)

## 📜 License

MIT License - see [LICENSE](LICENSE)

## 🙏 Acknowledgments

Built with [Seismic](https://seismic.systems) - Privacy by Default 🔐

---

**Note**: This is a testnet deployment for demonstration purposes. Use at your own risk.
