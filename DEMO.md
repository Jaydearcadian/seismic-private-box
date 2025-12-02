# Live Demo Guide

## Using the Private Box

This guide walks you through using the Seismic Private Box application to make privacy-preserving transactions.

## Prerequisites

### Required

1. **Web3 Wallet**: MetaMask or compatible wallet
2. **Browser**: Chrome, Firefox, or Brave (recommended)
3. **Network Access**: Internet connection

### Getting Test ETH

You'll need testnet ETH to use the Private Box:

**Option 1: Seismic Faucet**
- Visit faucet website (check Seismic docs)
- Enter your wallet address
- Request test tokens

**Option 2: Community Faucets**
- OmniHub: https://omnihub.xyz/faucets
- Search for "Seismic Testnet"

## Step-by-Step Guide

### Step 1: Access the Application

**Local Deployment**:
```
http://localhost:9000
```

**Public Deployment** (when available):
```
https://seismic-private-box.vercel.app
```

### Step 2: Connect Your Wallet

1. **Click "Connect Wallet" button**
   - MetaMask extension will pop up
   - Review the connection request

2. **Approve Connection**
   - Click "Next" then "Connect"
   - Your wallet address will appear in the UI

3. **Network Configuration**
   - MetaMask will prompt to add Seismic Testnet
   - Click "Approve" to add network
   - Then "Switch Network"

**Manual Network Setup**:
If auto-configuration fails, add manually:
- Network Name: `Seismic Testnet`
- RPC URL: `https://internal-testnet.seismictest.net/rpc`
- Chain ID: `5124`
- Currency Symbol: `ETH`

### Step 3: Deposit Funds (Shield)

Convert public ETH to encrypted balance:

1. **Enter Amount**
   - Type amount in "Amount in ETH" field
   - Example: `0.1`

2. **Click "Deposit (Shield)"**
   - MetaMask will prompt for confirmation
   - Review gas fees
   - Click "Confirm"

3. **Wait for Confirmation**
   - Status will show "Depositing..."
   - After ~1-2 seconds: "Deposit successful!"
   - Your encrypted balance updates

**What Happens**:
- Your public ETH is sent to the contract
- Contract converts it to encrypted `suint256`
- Only you can see your balance
- Others see ciphertext if they query storage

### Step 4: Check Balance

Your encrypted balance is displayed at the top.

**Understanding the Display**:
- "Encrypted Balance (Decrypted for You)": Only you can see the real number
- Value in ETH: Your actual balance (decrypted)
- "Refresh Balance" button: Updates if needed

**Privacy Note**:
If someone else queries your balance via RPC, they get 0 or ciphertext - they cannot see your actual balance.

### Step 5: Private Transfer

Send funds with hidden amount:

1. **Enter Recipient Address**
   - Paste address in "Recipient Address" field
   - Example: `0xa8f483f35110e89d666d47ec47a187ac0412b110`

2. **Enter Amount**
   - Type amount in "Amount in ETH" field
   - Example: `0.05`

3. **Click "Transfer (Private)"**
   - MetaMask prompts for confirmation
   - Click "Confirm"

4. **Wait for Confirmation**
   - Status shows "Transferring..."
   - After ~1-2 seconds: "Transfer successful!"
   - Your balance decreases by transfer amount

**Privacy Feature**:
- The transfer amount is NOT visible on-chain
- Only addresses are public
- Recipient sees balance  increase but amount is encrypted in transit

### Step 6: Withdraw Funds (Unshield)

Convert encrypted balance back to public ETH:

1. **Enter Amount**
   - Type amount to withdraw
   - Must be less than or equal to balance

2. **Click "Withdraw (Unshield)"**
   - MetaMask prompts for confirmation
   - Review transaction
   - Click "Confirm"

3. **Wait for Confirmation**
   - Status shows "Withdrawing..."
   - ETH is sent to your wallet
   - "Withdrawal successful!"

**Note**: Withdrawal amount is visible (ETH transfer is public).

## Common Operations

### Checking Contract Balance

To see total ETH held by contract (public data):

```bash
cast balance 0x9fE46736679d2D9a65F0992F2272dE9f3c7fa6e0 \
  --rpc-url https://internal-testnet.seismictest.net/rpc
```

This shows total, not your individual balance.

### Verifying Privacy

Try querying balance from different address:

```bash
# Query as different user - won't see real balance
cast call 0x9fE467... "getBalance()" \
  --from 0x123...different_address \
  --rpc-url https://internal-testnet.seismictest.net/rpc
```

Result: 0 or ciphertext (not the actual balance)

### Viewing Transactions

**On Seismic Explorer** (when available):
1. Copy transaction hash from MetaMask
2. Paste in explorer search
3. View transaction details
4. Notice: Addresses visible, amounts hidden (for transfers)

## Troubleshooting

### Wallet Won't Connect

**Solution**:
1. Ensure MetaMask is unlocked
2. Check you're on correct network
3. Refresh page and try again
4. Clear browser cache if issues persist

### Balance Shows 0.0 ETH

**Possible Causes**:
1. **No Deposit Yet**: Make a deposit first
2. **Decryption Issue**: Balance is encrypted, may not display correctly
3. **Network Issue**: Check connection to testnet

**Verification**:
Check if deposit succeeded by viewing contract balance

### Transaction Fails

**Common Reasons**:
1. **Insufficient Gas**: Add more ETH for gas
2. **Insufficient Balance**: Trying to transfer/withdraw more than you have
3. **Network Congestion**: Wait and try again
4. **Wrong Network**: Verify you're on Seismic Testnet

### Balance Doesn't Update

**Solutions**:
1. Click "Refresh Balance" button
2. Hard refresh browser (Ctrl+Shift+R)
3. Reconnect wallet
4. Check transaction succeeded in MetaMask

## Advanced Usage

### Multiple Transfers

You can make multiple transfers in sequence:

1. Enter first recipient and amount
2. Click "Transfer"
3. Wait for confirmation
4. Repeat for next recipient

Each transfer is private - amounts stay hidden.

### Checking Transaction History

**Via MetaMask**:
1. Click MetaMask extension
2. Go to "Activity" tab
3. See your transactions
4. Click for details

**Note**: You'll see addresses and gas, but transfer amounts are encrypted.

## Privacy Verification

### What You Can Verify

1. **Your Balance**: Only you can decrypt
2. **Contract Total**: Anyone can see (public)
3. **Transfer Events**: Addresses visible, amounts hidden
4. **Storage**: Contains ciphertext, not plaintext

### Testing Privacy

**Experiment**:
1. Make a private transfer
2. Have recipient check their balance
3. Try to find transfer amount on-chain
4. Result: Amount is not visible!

## Security Best Practices

1. **Never Share Private Keys**: Your key = your funds
2. **Verify Contract Address**: Use official address only
3. **Start Small**: Test with small amounts first
4. **Check Transactions**: Review before confirming
5. **Testnet Only**: This is for demonstration, not real funds

## Demo Scenarios

### Scenario 1: Private Payment

**Use Case**: Pay someone without revealing amount

**Steps**:
1. Deposit 1 ETH
2. Transfer 0.5 ETH to recipient (amount hidden)
3. Recipient sees balance increase
4. Observers cannot determine amount

### Scenario 2: Encrypted Savings

**Use Case**: Store funds privately

**Steps**:
1. Deposit desired amount
2. Balance is encrypted on-chain
3. Only you can decrypt and see amount
4. Withdraw when needed

### Scenario 3: Multi-User Privacy

**Use Case**: Multiple users with private balances

**Steps**:
1. Multiple users deposit
2. Each can only see their own balance
3. Contract total is sum (visible)
4. Individual balances are encrypted

## Next Steps

After using the demo:

1. **Read the Code**: Check GitHub repository
2. **Explore Documentation**: Review technical docs
3. **Build Your Own**: Use Private Box as template
4. **Contribute**: Submit improvements or new features

## Questions & Support

**Documentation**: See README.md and TECHNICAL.md

**Issues**: Report on GitHub

**Community**: Join Seismic Discord/Telegram

## Conclusion

The Private Box demonstrates that privacy-preserving applications are not just possible - they're practical and usable today.

Key takeaways:
- Privacy works transparently for users
- No complex setup required
- Familiar Web3 UX
- Strong cryptographic guarantees

Ready to build private dApps on Seismic!
