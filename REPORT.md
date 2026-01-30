+++
start-date = "2026-01-29"
end-date = "2026-01-30"
total-time = "5h"
author = "Noah Figueras (0xSolus)"
+++

# Security Assesment Summary
This is a security review as a hiring process for my Application to the role of 
Security Researcher in Cyberscope.

# Tools Used

### Analysis Tools
- **Manual Analysis** - Line-by-line code review and logic verification
- **Slither** - Static analysis for common vulnerabilities and code patterns
- **Aderyn** - Additional static analysis coverage

### Report Generation
- **Pandoc** - Markdown to PDF conversion
- **LLM (AI Assistant)** - Report formatting and documentation assistance

## Scope 
- test.sol

# Findings Summary

| ID     | Title                                                  | Severity 
| ------ | ------------------------------------------------------ | -------- 
| [H-01] | `renounceOwnership()` doesn't rennounce it | High     
| [H-02] | Division truncation causes `rewardRate` to be 0, breaking reward system | High     
| [H-03] | Zero address `feeReceiver` causes permanent loss of swap fees | High     
| [H-04] | `transferFrom()` fails to reduce allowance, enabling unlimited spending | High     
| [H-05] | Fee deduction logic creates token inflation and prevents full balance transfers | High     
| [H-06] | Unvalidated `stakingToken` parameter allows draining reward pool | High     
| [H-07] | Reentrancy in `stake()` allows multiple reward claims for same stake period | High     
| [H-08] | `withdraw()` transfers wrong token (protocol token instead of staked token) | High     
| [H-09] | Memory vs Storage bug in `withdraw()` allows infinite withdrawals | High     
| [H-10] | Staked tokens are permanently locked in contract (no withdrawal mechanism) | High
| [H-11] | Protocol loss when staking fee-on-transfer tokens | High
| [M-01] | DOS during transfers when `feeReceiver` is a contract without receive or fallback | Medium
| [M-02] | Owner should not be allowed to burn all of token Supply | Medium     
| [M-03] | Missing slippage parameter in uniswap `swapExactTokensForETHSupportingFeeOnTransferTokens()` | Medium     
| [M-04] | Last user will unfairly get less reward in `claimReward()` | Medium     
| [M-05] | Subsequent stakes overwrite previous stake amounts | Medium     
| [L-01] | Version constraint 0.8.16 contains known severe issues | Low     
| [L-02] | Some standard libraries should be inherited from official repo  | Low     
| [L-03] | Ownable doesn't check for zero address during constructor  | Low     
| [L-04] | Decimals should have an acceptable range check 6-18  | Low     
| [L-05] | Percentages should use standard `10_000` BPS  | Low     
| [L-06] | Unsafe ERC20 Operation  | Low     
| [L-07] | Address State Variable Set Without Checks  | Low     
| [L-08] | Unchecked returns  | Low     
| [I-01] | Some state variables could be declared immutable       | Informational     
| [I-02] | Use ordered declaration of variables for 32 bytes pack | Informational     
| [I-03] | Magic values should be constant. | Informational     

# Detailed Findings

## [H-01] `renounceOwnership()` doesn't renounce ownership  

### Description
The `renounceOwnership()` method is expected to remove the owner's administrative rights by setting the `owner` to a null address (`address(0)`). However, the current implementation calls `_setOwner(_msgSender())`, effectively keeping ownership with the caller. This behavior directly contradicts standard functionality, such as OpenZeppelin’s `Ownable.sol`.

### Impact 
Mismanaged or undetectable privilege revocation may lead to incorrect protocol integration or systemic mismanagement by external users.  

### Mitigation
Replace the current implementation with that of OpenZeppelin’s `Ownable.sol`, which has the expected and tested behavior for renouncing ownership. Example:  
```solidity
function renounceOwnership() public virtual onlyOwner {
        emit OwnershipTransferred(_owner, address(0));
            _owner = address(0);
}
```
- Take a look at OpenZeppelin `Ownable.sol` Implementation (https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/access/Ownable.sol)

## [H-02] Division truncation causes `rewardRate` to be 0, breaking reward system

### Description
The `rewardRate` calculation in the constructor uses sequential integer division that truncates to 0, rendering the entire reward distribution system non-functional.

### Vulnerable Code
**Location:** `test.sol:184`
```solidity
rewardRate = ((rewardAmount) / ownerAmount) / stakingPeriod;
```

### Technical Details
With the default token distribution:
- `ownerAmount = totalSupply * 70 / 100` (70% of supply)
- `rewardAmount = totalSupply - ownerAmount` (30% of supply)
- `stakingPeriod = 30 days`

The calculation becomes:
1. `rewardAmount / ownerAmount` = 30/70 = **0** (integer truncation)
2. `0 / stakingPeriod` = **0**

**Result:** `rewardRate` is permanently 0, causing `calculateReward()` to always return 0 regardless of stake amount or duration.

### Impact
- **High**: Complete failure of the staking reward mechanism. Users who stake tokens will never receive rewards, breaking the core value proposition of the protocol.

### Proof of Concept
Any call to `calculateReward()` will return 0:
```solidity
uint256 reward = userStake.amount * stakingDuration * rewardRate;
// reward = X * Y * 0 = 0 (always)
```

### Mitigation
Use precision scaling to prevent truncation:
```solidity
// Option 1: Scale numerator (recommended)
rewardRate = (rewardAmount * 1e18) / (ownerAmount * stakingPeriod);

// Option 2: Reorder operations
rewardRate = rewardAmount / (ownerAmount * stakingPeriod);
```

**Note:** If using Option 1, update `calculateReward()` to divide by the scale factor:
```solidity
uint256 reward = (userStake.amount * stakingDuration * rewardRate) / 1e18;
```

## [H-03] Zero address `feeReceiver` causes permanent loss of swap fees

### Description
If the contract is deployed with `feeReceiver_ = address(0)`, the constructor returns early without setting the `feeReceiver` state variable. This leaves `feeReceiver` as `address(0)`, causing all ETH generated from swap fees to be permanently burned. Since there's no function to update `feeReceiver` post-deployment, this results in irreversible loss of protocol revenue.

### Vulnerable Code
**Location:** `test.sol:186-189` and `test.sol:333`

Constructor:
```solidity
if (feeReceiver_ == address(0x0)) return;  // Early return, feeReceiver stays 0
feeReceiver = feeReceiver_;
```

swapTokensForEth():
```solidity
uniswapV2Router.swapExactTokensForETHSupportingFeeOnTransferTokens(
    tokenAmount,
    0,
    path,
    feeReceiver,  // If address(0), ETH is burned
    block.timestamp
);
```

### Technical Details
When `feeReceiver_` is `address(0)`:
1. Constructor returns at line 188 without setting `feeReceiver`
2. `feeReceiver` remains `address(0)` (Solidity default)
3. Every swap operation sends ETH to `address(0)` instead of a valid receiver
4. **Irreversible:** No setter function exists to correct this post-deployment

### Impact
- **High**: Permanent loss of all protocol fees. Every swap generates ETH that is immediately burned, resulting in 100% loss of fee revenue for the protocol.

### Proof of Concept
1. Deploy contract with `feeReceiver_ = address(0)`
2. Users perform transfers, triggering fee collection
3. When `swapTokensForEth()` is called, ETH is sent to `address(0)`
4. ETH is permanently lost (burned)

### Mitigation
Add validation in the constructor to prevent deployment with zero address:

```solidity
constructor(
    // ... other params
    address feeReceiver_,
    address router
) {
    // ... other initializations
    
    require(feeReceiver_ != address(0), "Invalid feeReceiver");
    feeReceiver = feeReceiver_;
    
    // ... rest of constructor
}
```

Alternatively, implement a function to update `feeReceiver` (with appropriate access control):

```solidity
function setFeeReceiver(address newFeeReceiver) external onlyOwner {
    require(newFeeReceiver != address(0), "Invalid address");
    feeReceiver = newFeeReceiver;
}
```

## [H-04] `transferFrom()` fails to reduce allowance, enabling unlimited spending

### Description
The `transferFrom()` function violates the ERC20 standard by not reducing the spender's allowance after transferring tokens. This allows any approved address to drain the token holder's entire balance repeatedly, as the approval never gets consumed.

### Vulnerable Code
**Location:** `test.sol:234-243`
```solidity
function transferFrom(
    address sender,
    address recipient,
    uint256 amount
) public virtual override returns (bool) {
    _transfer(sender, recipient, amount);
    return true;
}
```

### Technical Details
According to ERC20 specification, `transferFrom()` must:
1. ✅ Transfer `amount` tokens from `sender` to `recipient`
2. ❌ **Reduce `spender`'s allowance by `amount`**

The current implementation performs step 1 but omits step 2 entirely. The `_allowances` mapping is never updated.

### Impact
- **High**: Any approved spender can drain the token holder's entire balance multiple times. The approval acts as a permanent authorization rather than a one-time or limited-time permission.

### Proof of Concept
1. Alice approves Bob to spend 100 tokens: `approve(Bob, 100)`
2. Bob calls `transferFrom(Alice, Bob, 100)` - receives 100 tokens
3. **Bug:** Bob's allowance remains 100 (should be 0)
4. Bob can call `transferFrom(Alice, Bob, 100)` again and again until Alice's balance is depleted

### Mitigation
Add allowance reduction before calling `_transfer()`:

```solidity
function transferFrom(
    address sender,
    address recipient,
    uint256 amount
) public virtual override returns (bool) {
    // Check and reduce allowance
    uint256 currentAllowance = _allowances[sender][msg.sender];
    require(currentAllowance >= amount, "ERC20: transfer amount exceeds allowance");
    _allowances[sender][msg.sender] = currentAllowance - amount;
    
    _transfer(sender, recipient, amount);
    return true;
}
```

Or use OpenZeppelin's SafeMath pattern:
```solidity
function transferFrom(
    address sender,
    address recipient,
    uint256 amount
) public virtual override returns (bool) {
    _allowances[sender][msg.sender] = _allowances[sender][msg.sender].sub(
        amount, 
        "ERC20: transfer amount exceeds allowance"
    );
    _transfer(sender, recipient, amount);
    return true;
}
```

### References
- [OpenZeppelin ERC20.transferFrom() Implementation](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC20/ERC20.sol#L144-L161)
- [EIP-20: ERC-20 Token Standard](https://eips.ethereum.org/EIPS/eip-20)

## [H-05] Fee deduction logic creates token inflation and prevents full balance transfers

### Description
The `_transfer()` function deducts fees from the sender but fails to subtract the fee from the amount transferred to the recipient. This causes:
1. **Token inflation:** New tokens are minted on every fee-bearing transfer
2. **DOS:** Users cannot transfer their full balance
3. **Double fee payment:** Senders effectively pay fees twice

### Vulnerable Code
**Location:** `test.sol:306-322`
```solidity
if(takeFee){
    fees = amount * fee / 100;
    
    if(fees > 0){
        _balances[sender] = _balances[sender].sub(fees, "ERC20: transfer amount exceeds balance");
        _balances[address(this)] = _balances[address(this)] + fees;   
        emit Transfer(sender, address(this), fees); 
    }
}

// BUG: Should be (amount - fees)
_balances[sender] = _balances[sender].sub(amount, "ERC20: transfer amount exceeds balance");
_balances[recipient] = _balances[recipient] + amount;   
```

### Technical Details
**Example with 100 token transfer and 3% fee:**
1. Sender balance: 100 tokens
2. Fee calculated: 3 tokens
3. Sender pays fee: 100 - 3 = 97 tokens
4. **BUG:** Sender also pays full amount: 97 - 100 = **-3 (reverts with underflow)**
5. If sender had 103 tokens: 103 - 3 - 100 = 0 remaining
6. Recipient receives: **100 tokens** (should be 97)
7. Contract receives: 3 tokens
8. **Total in circulation:** 103 tokens (inflated by 3!)

### Impact
- **High**: 
  - **DOS:** Users cannot transfer their entire balance (always need extra tokens for fees)
  - **Inflation:** Every transfer creates new tokens, breaking the fixed supply guarantee
  - **Economic exploit:** Protocol becomes insolvent as total supply grows without minting

### Proof of Concept
```solidity
// Assume: Alice has 100 tokens, fee = 3%
// Expected: Alice sends 100, Bob gets 97, contract gets 3

// Actual behavior:
transfer(Bob, 100);  // Reverts! Alice needs 103 tokens to send 100

// With 103 tokens:
transfer(Bob, 100);  
// Alice: 0, Bob: 100, Contract: 3
// Total: 103 tokens (inflated from 100!)
```

### Mitigation
Subtract fees from the transfer amount:

```solidity
if(takeFee){
    fees = amount * fee / 100;
    
    if(fees > 0){
        _balances[sender] = _balances[sender].sub(fees, "ERC20: transfer amount exceeds balance");
        _balances[address(this)] = _balances[address(this)] + fees;   
        emit Transfer(sender, address(this), fees); 
    }
}

// FIX: Transfer amount minus fees
uint256 amountAfterFees = amount - fees;
_balances[sender] = _balances[sender].sub(amountAfterFees, "ERC20: transfer amount exceeds balance");
_balances[recipient] = _balances[recipient] + amountAfterFees;   
emit Transfer(sender, recipient, amountAfterFees);
```

## [H-06] Unvalidated `stakingToken` parameter allows draining reward pool

### Description
The `stake()` function accepts any arbitrary ERC20 token address without validation. Users can stake worthless or low-value tokens and earn rewards denominated in the protocol's valuable native token. This allows attackers to drain the entire reward pool by staking tokens with no economic value.

### Vulnerable Code
**Location:** `test.sol:337-352`
```solidity
function stake(address stakingToken, uint256 _amount) external {
    require(_amount > 0, "Amount must be greater than 0");
    Stake storage userStake = stakes[msg.sender];
    if (userStake.amount > 0) {
        userStake.rewardDebt += calculateReward(msg.sender);
    }
    // CRITICAL: No validation that stakingToken is the protocol token
    IERC20(stakingToken).transferFrom(msg.sender, address(this), _amount);
    userStake.amount = _amount;  // Raw amount stored, no value conversion
    userStake.lastUpdate = block.timestamp;
    emit Staked(msg.sender, _amount);
}
```

### Technical Details
The function has two critical flaws:
1. **No token whitelist:** Any ERC20 token can be passed as `stakingToken`
2. **No value normalization:** Rewards are calculated based on raw token amounts, not economic value

**Attack vectors:**
- **Worthless token attack:** Stake 1,000,000 tokens worth $0.000001 each, earn rewards as if staking $1M
- **Decimal manipulation:** Stake tokens with 0 decimals (vs protocol's 18) for 10^18x reward multiplier
- **Flash token attack:** Create token, stake, claim rewards, abandon token

### Impact
- **High**: Complete drainage of reward pool. Attackers can extract all protocol rewards using tokens with minimal or no value, rendering the staking mechanism economically broken.

### Proof of Concept
```solidity
// 1. Attacker deploys WorthlessToken with 0 decimals
// 2. Attacker mints 1,000,000 WorthlessToken (cost: ~$0)
// 3. Attacker calls stake(WorthlessToken, 1000000)
// 4. Attacker waits for staking period
// 5. Attacker calls claimReward() - receives valuable protocol tokens
// 6. Protocol reward pool is drained by worthless stakes
```

### Note on Design Intent
The current implementation is ambiguous regarding supported staking tokens:
- **If only native token staking is intended:** Remove `stakingToken` parameter and use immutable address
- **If multi-token staking is intended:** Integrate a price oracle (Chainlink, etc.) to normalize stake values

Without clarification and appropriate safeguards, the reward pool can be drained regardless of the intended design.

### Mitigation
If single token staking is intended, validate that only the protocol's native token can be staked:

```solidity
address public immutable stakingToken; // Set in constructor

function stake(uint256 _amount) external {
    require(_amount > 0, "Amount must be greater than 0");
    Stake storage userStake = stakes[msg.sender];
    if (userStake.amount > 0) {
        userStake.rewardDebt += calculateReward(msg.sender);
    }
    
    // Only accept the protocol's designated staking token
    IERC20(stakingToken).transferFrom(msg.sender, address(this), _amount);
    
    userStake.amount += _amount;  // Use += to support multiple stakes
    userStake.lastUpdate = block.timestamp;
    emit Staked(msg.sender, _amount);
}
```

If multi-token staking is intended, integrate a price oracle:

## [H-07] Reentrancy in `stake()` allows multiple reward claims for same stake period

### Description
The `stake()` function is vulnerable to reentrancy attacks when staking a malicious ERC20 token. The external `transferFrom` call occurs before critical state updates (`lastUpdate`), allowing an attacker to reenter the function and accumulate multiple `rewardDebt` entries for the same staking period.

### Vulnerable Code
**Location:** `test.sol:337-352`
```solidity
function stake(address stakingToken, uint256 _amount) external {
    require(_amount > 0, "Amount must be greater than 0");
    Stake storage userStake = stakes[msg.sender];
    if (userStake.amount > 0) {
        // REENTRANCY: This can be triggered multiple times
        userStake.rewardDebt += calculateReward(msg.sender);
    }
    // External call BEFORE state updates!
    IERC20(stakingToken).transferFrom(msg.sender, address(this), _amount);
    // State updates happen AFTER external call
    userStake.amount = _amount;
    userStake.lastUpdate = block.timestamp;  // Not updated during reentrancy
    emit Staked(msg.sender, _amount);
}
```

### Technical Details
The vulnerability follows this pattern:
1. **Check:** `userStake.amount > 0` (true after first reentrant call)
2. **Effect:** `rewardDebt += calculateReward()` (adds reward for same period)
3. **Interaction:** `transferFrom()` (external call to attacker-controlled token)
4. **Missing:** `lastUpdate` not yet updated, so `calculateReward()` returns same value

**Attack Flow:**
1. Attacker deploys malicious token with reentrant `transferFrom`
2. First `stake()` call: `amount=0`, so no reward calculation
3. `transferFrom` executes and calls back into `stake()`
4. Second `stake()` call: `amount>0` (set in step 2), `calculateReward()` called
5. `rewardDebt` increases, but `lastUpdate` still 0 (not updated yet)
6. Steps 3-5 repeat N times, accumulating N× rewards for same period
7. Finally, `lastUpdate` is set to `block.timestamp`

### Impact
- **High**: Attackers can multiply their rewards by reentering multiple times. With 10 reentrant calls, they claim 10× the rewards they should receive for a single staking period, draining the reward pool faster than intended.

### Proof of Concept
```solidity
// Malicious token with reentrant transferFrom
contract MaliciousToken is IERC20 {
    Token victim;
    uint256 reentrancyCount;
    
    function transferFrom(address from, address to, uint256 amount) external returns (bool) {
        if (reentrancyCount < 10) {
            reentrancyCount++;
            // Reenter stake() before state is fully updated
            victim.stake(address(this), amount);
        }
        return true;
    }
}

// Attack:
// 1. Deploy MaliciousToken
// 2. Call victim.stake(maliciousToken, 1000)
// 3. Reentrancy triggers 10 times
// 4. rewardDebt = 10 * calculateReward() instead of 1x
// 5. Claim 10x rewards
```

### Mitigation
Apply the checks-effects-interactions pattern and use reentrancy guard:

```solidity
// Add ReentrancyGuard
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";

function stake(address stakingToken, uint256 _amount) external nonReentrant {
    require(_amount > 0, "Amount must be greater than 0");
    require(isWhitelisted[stakingToken], "Token not whitelisted"); // See H-06
    
    Stake storage userStake = stakes[msg.sender];
    
    // EFFECTS: Update all state BEFORE external calls
    if (userStake.amount > 0) {
        userStake.rewardDebt += calculateReward(msg.sender);
    }
    userStake.amount += _amount;  // Use += for multiple stakes
    userStake.lastUpdate = block.timestamp;
    
    // INTERACTIONS: External call LAST
    emit Staked(msg.sender, _amount);
    
    // Transfer after all state updates
    IERC20(stakingToken).transferFrom(msg.sender, address(this), _amount);
}
```

**Additional recommendations:**
- Add `nonReentrant` modifier from OpenZeppelin
- Whitelist allowed staking tokens (see H-06)
- Consider using `+=` instead of `=` for `userStake.amount` to support multiple stakes (see M-05)

## [H-08] `withdraw()` transfers wrong token (protocol token instead of staked token)

### Description
The `withdraw()` function incorrectly transfers the protocol's native token to users instead of returning their staked tokens. Since `stake()` accepts any ERC20 token (see H-06), users should receive back the same token they staked, but instead they receive the protocol's token.

### Vulnerable Code
**Location:** `test.sol:363`
```solidity
function withdraw() external {
    Stake memory userStake = stakes[msg.sender];
    require(userStake.amount > 0, "No stake to withdraw");
    uint256 reward = claimReward(msg.sender);
    uint256 stakedAmount = userStake.amount;
    userStake.amount = 0;
    userStake.lastUpdate = 0;
    transfer(msg.sender, stakedAmount);  // BUG: Transfers protocol token!
    emit Withdrawn(msg.sender, stakedAmount, reward);
}
```

### Technical Details
The function calls `transfer(msg.sender, stakedAmount)` which is the protocol's own ERC20 transfer function. However:
- User staked TokenA (e.g., USDC)
- User should receive back TokenA
- Instead user receives the protocol's native token
- The staked TokenA remains locked in the contract forever

**Combined with H-06 (any token can be staked):**
- Attacker stakes worthless token
- Calls `withdraw()` → receives valuable protocol tokens
- Protocol token supply is drained
- Worthless token remains in contract

### Impact
- **High**: Protocol token supply is drained when users withdraw. Users receive wrong tokens, and the protocol loses its native tokens while foreign tokens accumulate in the contract with no way to remove them.

### Proof of Concept
```solidity
// 1. Attacker stakes 1,000,000 worthless tokens
stake(worthlessToken, 1000000);

// 2. Attacker calls withdraw()
withdraw();
// - Attacker receives 1,000,000 protocol tokens (valuable)
// - Worthless tokens remain in contract
// - Protocol loses 1,000,000 tokens from circulation
```

### Mitigation
Track the staked token address and return the correct token:

```solidity
struct Stake {
    uint256 amount;
    uint256 lastUpdate;
    uint256 rewardDebt;
    address tokenAddress;  // ADD: Track which token was staked
}

function withdraw() external {
    Stake storage userStake = stakes[msg.sender];
    require(userStake.amount > 0, "No stake to withdraw");
    uint256 reward = claimReward(msg.sender);
    uint256 stakedAmount = userStake.amount;
    address stakedToken = userStake.tokenAddress;
    
    // Clear state
    userStake.amount = 0;
    userStake.lastUpdate = 0;
    userStake.tokenAddress = address(0);
    
    // Return the actual staked token
    IERC20(stakedToken).transfer(msg.sender, stakedAmount);
    
    emit Withdrawn(msg.sender, stakedAmount, reward);
}
```

## [H-09] Memory vs Storage bug in `withdraw()` allows infinite withdrawals

### Description
The `withdraw()` function uses `memory` instead of `storage` when accessing the stake struct. This means state updates (`amount = 0`, `lastUpdate = 0`) never persist to storage, allowing users to call `withdraw()` multiple times and receive their stake amount repeatedly.

### Vulnerable Code
**Location:** `test.sol:354-365`
```solidity
function withdraw() external {
    Stake memory userStake = stakes[msg.sender];  // BUG: memory instead of storage!
    require(userStake.amount > 0, "No stake to withdraw");
    uint256 reward = claimReward(msg.sender);
    uint256 stakedAmount = userStake.amount;
    userStake.amount = 0;  // Only modifies local copy, not storage!
    userStake.lastUpdate = 0;  // Only modifies local copy, not storage!
    transfer(msg.sender, stakedAmount);
    emit Withdrawn(msg.sender, stakedAmount, reward);
    // stakes[msg.sender].amount is NEVER set to 0!
}
```

### Technical Details
**Solidity memory vs storage:**
- `memory`: Creates a temporary copy of the data (cheaper gas)
- `storage`: References the actual state in storage

**The bug:**
1. `Stake memory userStake` copies data from storage to memory
2. `userStake.amount = 0` modifies only the memory copy
3. When function ends, memory is discarded
4. `stakes[msg.sender].amount` remains unchanged in storage
5. User can call `withdraw()` again and again

**Attack scenario:**
1. User stakes 100 tokens
2. User calls `withdraw()` → receives 100 tokens
3. `stakes[msg.sender].amount` still equals 100 (not cleared!)
4. User calls `withdraw()` again → receives another 100 tokens
5. Can repeat until contract balance is drained

### Impact
- **High**: Infinite withdrawal exploit. Users can drain the contract by repeatedly calling `withdraw()` since their stake is never marked as withdrawn in storage.

### Proof of Concept
```solidity
// 1. User stakes 100 tokens
stake(token, 100);

// 2. User calls withdraw() 10 times
for (uint i = 0; i < 10; i++) {
    withdraw();  // Receives 100 tokens each time!
}
// Total received: 1000 tokens (10x the stake!)
// stakes[user].amount still equals 100
```

### Mitigation
Use `storage` instead of `memory`:

```solidity
function withdraw() external {
    Stake storage userStake = stakes[msg.sender];  // FIX: Use storage
    require(userStake.amount > 0, "No stake to withdraw");
    uint256 reward = claimReward(msg.sender);
    uint256 stakedAmount = userStake.amount;
    
    // CRITICAL: Clear state BEFORE external calls (CEI pattern)
    userStake.amount = 0;  // Now updates storage!
    userStake.lastUpdate = 0;  // Now updates storage!
    
    transfer(msg.sender, stakedAmount);
    emit Withdrawn(msg.sender, stakedAmount, reward);
}
```

**Note:** Combined with H-08 (wrong token), this allows infinite draining of protocol tokens. Combined with H-06 (any token staking), attackers can drain the entire protocol with worthless stakes.

## [H-10] Staked tokens are permanently locked in contract (no withdrawal mechanism)

### Description
There is no mechanism to withdraw staked tokens from the contract. The `withdraw()` function only transfers the protocol's native token (incorrectly, see H-08), but the actual staked ERC20 tokens transferred via `stake()` are permanently locked in the contract with no way to retrieve them.

### Vulnerable Code
**Location:** `test.sol:337-352` and `test.sol:354-365`

`stake()` receives tokens:
```solidity
function stake(address stakingToken, uint256 _amount) external {
    // ... validation ...
    IERC20(stakingToken).transferFrom(msg.sender, address(this), _amount);
    // Tokens are now locked in contract
    userStake.amount = _amount;
    // ... 
}
```

`withdraw()` does NOT return staked tokens:
```solidity
function withdraw() external {
    // ... 
    transfer(msg.sender, stakedAmount);  // Transfers protocol token, NOT staked token!
    // Staked tokens remain in contract forever
}
```

### Technical Details
**Token Flow:**
1. `stake()`: User's TokenA → Contract (locked)
2. `withdraw()`: Contract's ProtocolToken → User
3. **Result:** TokenA is permanently stuck in contract

**Accumulation Problem:**
- Every stake adds tokens to the contract
- No function exists to remove staked tokens
- Contract becomes a "black hole" for ERC20 tokens
- Even the owner cannot rescue stuck tokens

**Combined Issues:**
- H-06: Any token can be staked (including garbage tokens)
- H-08: Wrong token is returned
- H-10: Staked tokens are permanently stuck
- Result: Contract accumulates worthless tokens, loses valuable tokens

### Impact
- **High**: All staked tokens are permanently lost. Users cannot retrieve their principal, and the contract accumulates a growing balance of irrecoverable ERC20 tokens.

### Proof of Concept
```solidity
// 1. User stakes 100 USDC
stake(USDC, 100);
// USDC is transferred to contract

// 2. User calls withdraw()
withdraw();
// User receives protocol tokens (not USDC!)
// 100 USDC remains locked in contract forever

// 3. No function exists to retrieve the USDC
// Even protocol owner cannot rescue it
```

### Mitigation
Fix `withdraw()` to return the actual staked token (see H-08 mitigation). Additionally, consider adding an emergency rescue function for tokens accidentally sent to the contract:

```solidity
// Emergency function to rescue tokens (use with caution)
function rescueTokens(address token, uint256 amount) external onlyOwner {
    require(token != address(this), "Cannot rescue protocol token");
    // Optional: Check that token is not a staked token with active stakes
    IERC20(token).transfer(owner(), amount);
}
```

**Complete fixed `withdraw()`:**
```solidity
function withdraw() external {
    Stake storage userStake = stakes[msg.sender];
    require(userStake.amount > 0, "No stake to withdraw");
    
    uint256 reward = claimReward(msg.sender);
    uint256 stakedAmount = userStake.amount;
    address stakedToken = userStake.tokenAddress;
    
    // Clear state first
    userStake.amount = 0;
    userStake.lastUpdate = 0;
    userStake.tokenAddress = address(0);
    
    // Return staked tokens (fixes H-10)
    IERC20(stakedToken).transfer(msg.sender, stakedAmount);
    
    emit Withdrawn(msg.sender, stakedAmount, reward);
}
```

## [H-11] Protocol loss when staking fee-on-transfer tokens

### Description
The `stake()` function does not account for fee-on-transfer (FOT) tokens. When a user stakes such tokens, the contract receives fewer tokens than specified in `_amount` due to the transfer fee, but `userStake.amount` is set to the full `_amount`. This creates a discrepancy where the contract owes more tokens than it actually holds, leading to protocol insolvency when users withdraw.

### Vulnerable Code
**Location:** `test.sol:349-350`
```solidity
function stake(address stakingToken, uint256 _amount) external {
    require(_amount > 0, "Amount must be greater than 0");
    Stake storage userStake = stakes[msg.sender];
    if (userStake.amount > 0) {
        userStake.rewardDebt += calculateReward(msg.sender);
    }
    // BUG: Doesn't check actual received amount for FOT tokens
    IERC20(stakingToken).transferFrom(msg.sender, address(this), _amount);
    userStake.amount = _amount;  // Records full amount, not actual received
    userStake.lastUpdate = block.timestamp;
    emit Staked(msg.sender, _amount);
}
```

### Technical Details
**Fee-on-Transfer (FOT) Token Mechanics:**
- When transferring FOT tokens, a percentage is deducted as fee
- Example: 100 tokens transferred, 97 arrive (3% fee)
- The recipient receives less than the sender sent

**The Bug:**
1. User calls `stake(fotToken, 100)` intending to stake 100 tokens
2. `transferFrom` transfers 100 tokens from user
3. Due to 3% fee, contract receives only 97 tokens
4. `userStake.amount` is set to 100 (not 97!)
5. Contract balance: 97 tokens
6. Contract liability: 100 tokens (to user)
7. Protocol is now insolvent by 3 tokens

**Compounding Problem:**
- Every FOT stake creates a deficit
- When user withdraws, they expect 100 tokens
- Contract only has 97, must take from other users' stakes or rewards
- Eventually contract cannot fulfill all withdrawal requests

### Impact
- **High**: Protocol becomes insolvent. The contract records higher liabilities than actual token holdings, creating a deficit that grows with each FOT token stake. When users withdraw, the protocol may not have sufficient tokens to fulfill all obligations.

### Proof of Concept
```solidity
// FOT Token with 3% transfer fee
// User has 100 FOT tokens

// 1. User stakes 100 tokens
stake(fotToken, 100);
// User sends: 100 tokens
// Contract receives: 97 tokens (3% fee deducted)
// userStake.amount = 100 (BUG: should be 97)

// 2. User withdraws
withdraw();
// User expects: 100 tokens
// Contract has: 97 tokens
// Contract must find 3 tokens from somewhere else!
```

### Mitigation
Check balance before and after transfer to record actual received amount:

```solidity
function stake(address stakingToken, uint256 _amount) external {
    require(_amount > 0, "Amount must be greater than 0");
    Stake storage userStake = stakes[msg.sender];
    if (userStake.amount > 0) {
        userStake.rewardDebt += calculateReward(msg.sender);
    }
    
    // FIX: Record balance before transfer
    uint256 balanceBefore = IERC20(stakingToken).balanceOf(address(this));
    
    IERC20(stakingToken).transferFrom(msg.sender, address(this), _amount);
    
    // FIX: Calculate actual received amount
    uint256 balanceAfter = IERC20(stakingToken).balanceOf(address(this));
    uint256 actualReceived = balanceAfter - balanceBefore;
    
    require(actualReceived > 0, "No tokens received");
    
    // FIX: Record actual received amount, not requested amount
    userStake.amount += actualReceived;
    userStake.lastUpdate = block.timestamp;
    emit Staked(msg.sender, actualReceived);
}
```

**Alternative:** Whitelist only non-FOT tokens, though this is less flexible.

**Note:** Combined with H-06 (any token can be staked), this allows attackers to deliberately use FOT tokens to drain the protocol. Combined with H-10 (no withdrawal of staked tokens), the deficit accumulates in the contract forever.

## [M-01] Transfers DOS when `feeReceiver` is a non-receiving contract

### Description
The `swapTokensForEth()` function sends ETH to `feeReceiver` through Uniswap's swap function. If `feeReceiver` is a contract without a `receive()` or `fallback()` function, the ETH transfer will revert, causing the entire swap operation to fail. This results in a denial of service for all token transfers that trigger fee swaps.

### Vulnerable Code
**Location:** `test.sol:333`
```solidity
uniswapV2Router.swapExactTokensForETHSupportingFeeOnTransferTokens(
    tokenAmount,
    0,
    path,
    feeReceiver,  // ETH sent here - reverts if contract can't receive ETH
    block.timestamp
);
```

### Technical Details
Uniswap's `swapExactTokensForETHSupportingFeeOnTransferTokens` sends ETH to the `to` address using a low-level call. If the recipient is a contract:
- Contract MUST have `receive() external payable` or `fallback() external payable`
- Without these, the ETH transfer reverts
- The revert bubbles up and causes the entire transaction to fail

**Trigger conditions:**
- `feeReceiver` is set to a contract address without receive/fallback
- Token transfer triggers a swap (contract balance >= swapTokensAtAmount)
- Transfer is not excluded from fees

### Impact
- **Medium**: All transfers that would trigger fee swaps will revert, effectively freezing the token's transfer functionality for fee-eligible transactions.

### Mitigation
Validate feeReceiver can receive ETH during deployment:
```solidity
constructor(
    // ... params
    address feeReceiver_,
    address router
) {
    // ... other setup
    
    require(feeReceiver_ != address(0), "Invalid feeReceiver");
    
    // Check if address can receive ETH
    (bool success, ) = feeReceiver_.call{value: 0}("");
    require(success, "feeReceiver cannot receive ETH");
    
    feeReceiver = feeReceiver_;
}
```

## [M-02] Owner can burn entire token supply without restrictions

### Description
The `burn()` function allows the owner to burn any amount of tokens from any account without restrictions. There is no maximum burn limit, allowing the owner to potentially destroy the entire token supply, which would render the token worthless and harm all holders.

### Vulnerable Code
**Location:** `test.sol:229-233`
```solidity
function burn(address account, uint256 amount) public virtual onlyOwner returns(bool) {
    // No limit on amount that can be burned
    _burn(account, amount);
    return true;
}
```

### Technical Details
The function:
- Can target any address (including users, liquidity pools, or the contract itself)
- Has no maximum burn limit
- Can burn 100% of total supply in a single transaction
- Only protected by `onlyOwner` modifier

**Attack Scenarios:**
1. **Malicious owner:** Burns all tokens to destroy the project
2. **Compromised owner key:** Attacker burns all tokens
3. **Accidental:** Owner mistakenly burns too many tokens

### Impact
- **Medium**: While owner is typically trusted, unlimited burn capability represents excessive centralization risk. If the owner key is compromised or owner acts maliciously, the entire token supply can be destroyed, causing total loss for all holders.

### Proof of Concept
```solidity
// Owner can burn entire supply in one transaction
burn(address(this), balanceOf(address(this)));  // Burn all contract tokens
burn(uniswapPair, balanceOf(uniswapPair));      // Burn all LP tokens
// ... repeat for all holders
// Total supply can be reduced to 0
```

### Mitigation
Add a maximum burn limit (e.g., 50% of remaining supply):

```solidity
uint256 public constant MAX_BURN_PERCENTAGE = 50; // 50%

function burn(address account, uint256 amount) public virtual onlyOwner returns(bool) {
    uint256 accountBalance = balanceOf(account);
    require(amount <= accountBalance, "Burn amount exceeds balance");
    
    // Optional: Limit burns to percentage of total supply
    uint256 maxBurn = (totalSupply() * MAX_BURN_PERCENTAGE) / 100;
    require(amount <= maxBurn, "Burn exceeds maximum allowed");
    
    _burn(account, amount);
    return true;
}
```

**Alternative:** Remove `burn()` entirely if not essential, or require multi-sig/timelock for burns above a threshold.

## [M-03] Zero slippage protection enables MEV sandwich attacks on swaps

### Description
The `swapTokensForEth()` function sets `amountOutMin` to 0 when calling Uniswap's `swapExactTokensForETHSupportingFeeOnTransferTokens()`. This provides no protection against slippage, allowing MEV bots to execute sandwich attacks that extract value from every swap operation by manipulating the price before and after the swap.

### Vulnerable Code
**Location:** `test.sol:329-335`
```solidity
uniswapV2Router.swapExactTokensForETHSupportingFeeOnTransferTokens(
    tokenAmount,
    0,  // CRITICAL: No minimum output specified!
    path,
    feeReceiver,
    block.timestamp
);
```

### Technical Details
**Sandwich Attack Mechanics:**
1. **Victim's swap:** Contract swaps tokens for ETH with `amountOutMin = 0`
2. **Attacker sees pending tx:** MEV bot detects the swap in mempool
3. **Front-run:** Attacker buys ETH, driving up price
4. **Victim's swap executes:** Gets much less ETH due to price movement
5. **Back-run:** Attacker sells ETH at higher price, profiting from the difference

**Impact per swap:**
- Normal slippage: 0.5-2%
- Sandwich attack: 5-20% or more
- With `amountOutMin = 0`: Attack can extract almost entire output

### Impact
- **Medium**: Every fee swap is vulnerable to MEV extraction. Over time, significant protocol fees can be lost to sandwich attacks, reducing revenue for the protocol.

### Proof of Concept
```
Normal swap (1000 tokens → 1 ETH):
- Expected: 1.0 ETH
- With 0 slippage protection: Accepts 0.0 ETH minimum
- After sandwich attack: Receives 0.8 ETH
- Loss: 0.2 ETH (20%) to MEV bot
```

### Mitigation
Calculate and set a reasonable `amountOutMin` based on current price:

```solidity
// Option 1: Use an oracle for price reference
function swapTokensForEth(uint256 tokenAmount) private {
    // Get expected ETH amount from oracle or price feed
    uint256 expectedEth = getExpectedOutput(tokenAmount);
    
    // Allow 2% slippage
    uint256 minOutput = (expectedEth * 98) / 100;
    
    uniswapV2Router.swapExactTokensForETHSupportingFeeOnTransferTokens(
        tokenAmount,
        minOutput,  // Now protected against large slippage
        path,
        feeReceiver,
        block.timestamp
    );
}

// Option 2: Use TWAP (Time-Weighted Average Price)
uint256 public twapPrice; // Updated periodically

function swapTokensForEth(uint256 tokenAmount) private {
    uint256 expectedEth = (tokenAmount * twapPrice) / 1e18;
    uint256 minOutput = (expectedEth * 95) / 100; // 5% slippage tolerance
    
    // ... swap with minOutput
}
```

**Note:** Complete protection requires:
1. Reasonable `amountOutMin` calculation
2. Consider using private mempool (Flashbots) for large swaps
3. Implement slippage tolerance as a parameter that can be adjusted

## [M-04] Last users receive reduced rewards due to first-come-first-served distribution

### Description
The `claimReward()` function distributes rewards on a first-come-first-served basis without reserving funds for all eligible stakers. When the contract's reward balance is insufficient to pay all calculated rewards, the last users to claim receive reduced or zero rewards, creating an unfair race condition where early claimers benefit at the expense of late claimers.

### Vulnerable Code
**Location:** `test.sol:381-385`
```solidity
function claimReward(address _user) public returns (uint256) {
    // ...
    uint256 reward = calculateReward(_user) + userStake.rewardDebt;
    if (reward + totalRewardsDistributed > balanceOf(address(this))) {
        // Last user unfairly gets less rewards
        reward = balanceOf(address(this)) - totalRewardsDistributed;
    }
    // ...
}
```

### Technical Details
**The Race Condition:**
1. Contract has 1000 tokens for rewards
2. User A calculates to 600 tokens reward
3. User B calculates to 600 tokens reward
4. Total needed: 1200 tokens
5. User A claims first → gets full 600 tokens
6. User B claims second → gets only 400 tokens (1000 - 600)
7. User B is shorted 200 tokens through no fault of their own

**Why this happens:**
- No reward reservation mechanism
- `totalRewardsDistributed` tracks what was paid, not what's owed
- Late claimers bear the deficit when funds are insufficient

### Impact
- **Medium**: Late claimers receive less than their calculated rewards. This creates a "claim rush" where users must compete to claim first, and some users are guaranteed to receive less than they earned based solely on timing.

### Proof of Concept
```
Scenario: 1000 reward tokens, 3 users each owed 400 tokens

User A claims: Gets 400 (totalDistributed = 400, remaining = 600)
User B claims: Gets 400 (totalDistributed = 800, remaining = 200)
User C claims: Gets 200 (short 200 tokens!)

User C staked same amount, same duration, but gets 50% less due to timing.
```

### Mitigation
Option 1: Implement reward reservation (pro-rata distribution):
```solidity
function claimReward(address _user) public returns (uint256) {
    Stake storage userStake = stakes[_user];
    if (userStake.amount == 0) return 0;
    
    uint256 calculatedReward = calculateReward(_user) + userStake.rewardDebt;
    uint256 availableRewards = balanceOf(address(this)) - totalRewardsDistributed;
    
    // If insufficient, distribute proportionally
    uint256 reward = calculatedReward > availableRewards 
        ? availableRewards 
        : calculatedReward;
    
    if (reward > 0) {
        totalRewardsDistributed += reward;
        userStake.rewardDebt = 0;
        userStake.lastUpdate = block.timestamp;
        transfer(_user, reward);
        emit RewardClaimed(_user, reward);
    }
    return reward;
}
```

Option 2: Ensure sufficient rewards before allowing stakes:
```solidity
function stake(address stakingToken, uint256 _amount) external {
    // ... existing checks ...
    
    // Ensure contract has enough rewards for this stake
    uint256 potentialReward = calculatePotentialReward(_amount);
    require(
        balanceOf(address(this)) - totalRewardsDistributed >= potentialReward,
        "Insufficient rewards for this stake"
    );
    
    // ... rest of stake function
}
```

**Recommendation:** Option 1 is more user-friendly but requires clear communication that rewards may be pro-rata. Option 2 prevents the issue but may limit staking during high demand.

## [M-05] Subsequent stakes overwrite previous stake amounts

### Description
The `stake()` function uses assignment (`=`) instead of addition assignment (`+=`) when updating `userStake.amount`. This causes subsequent stakes to overwrite the previous stake amount instead of accumulating them. While rewards from previous stakes are preserved in `rewardDebt`, users cannot maintain multiple active stakes or compound their positions.

### Vulnerable Code
**Location:** `test.sol:350`
```solidity
function stake(address stakingToken, uint256 _amount) external {
    require(_amount > 0, "Amount must be greater than 0");
    Stake storage userStake = stakes[msg.sender];
    if (userStake.amount > 0) {
        userStake.rewardDebt += calculateReward(msg.sender);
    }
    IERC20(stakingToken).transferFrom(msg.sender, address(this), _amount);
    // BUG: Overwrites instead of accumulates
    userStake.amount = _amount;  // Should be: userStake.amount += _amount
    userStake.lastUpdate = block.timestamp;
    emit Staked(msg.sender, _amount);
}
```

### Technical Details
**Current behavior:**
1. User stakes 100 tokens → `amount = 100`, `rewardDebt = 0`
2. User stakes 50 more tokens → `amount = 50` (overwrites 100!), `rewardDebt = rewards_from_first_stake`
3. User now has only 50 tokens staked (not 150)
4. When withdrawing, user gets 50 tokens back (not 150)

**Expected behavior:**
1. User stakes 100 tokens → `amount = 100`
2. User stakes 50 more tokens → `amount = 150` (accumulated)
3. User can withdraw all 150 tokens

### Impact
- **Medium**: Users cannot compound their stakes or add to existing positions. This breaks expected DeFi staking behavior where users should be able to add to their stake over time. While rewards are preserved, the principal from previous stakes is effectively lost until withdrawal.

### Proof of Concept
```solidity
// User has 200 tokens
stake(token, 100);  // Stakes 100
// ... time passes, earns rewards ...
stake(token, 50);   // Stakes 50 more
// User expects: 150 staked, can withdraw 150
// Actual: 50 staked, previous 100 is "lost" (rewards calculated but principal overwritten)
withdraw();  // Returns 50 tokens, not 150!
```

### Mitigation
Use `+=` instead of `=` to support multiple stakes:

```solidity
function stake(address stakingToken, uint256 _amount) external {
    require(_amount > 0, "Amount must be greater than 0");
    Stake storage userStake = stakes[msg.sender];
    if (userStake.amount > 0) {
        userStake.rewardDebt += calculateReward(msg.sender);
    }
    IERC20(stakingToken).transferFrom(msg.sender, address(this), _amount);
    
    // FIX: Accumulate stake amounts
    userStake.amount += _amount;
    userStake.lastUpdate = block.timestamp;
    emit Staked(msg.sender, _amount);
}
```

**Note:** This fix assumes the protocol intends to support multiple stakes per user. If the design only supports single stakes, add a check to prevent subsequent stakes:
```solidity
require(userStake.amount == 0, "Already staked. Withdraw first.");
```

## [L-01] Solidity version constraint 0.8.16 contains known severe issues.
Consider updating to a more recent solidity version, as `0.8.16` is old and 
contains several known bugs. 

## [L-02] Standard libraries should be inherited from official repositories

### Description
The contract implements its own versions of standard library contracts (`IERC20`, `Context`, `Ownable`, `SafeMath`) instead of inheriting from well-established sources like OpenZeppelin. Custom implementations may contain subtle bugs, lack optimizations, and miss security updates that official libraries receive.

### Vulnerable Code
Custom implementations found throughout the contract instead of using:
- `@openzeppelin/contracts/token/ERC20/IERC20.sol`
- `@openzeppelin/contracts/access/Ownable.sol`
- `@openzeppelin/contracts/utils/Context.sol`
- `@openzeppelin/contracts/utils/math/SafeMath.sol`

### Impact
- **Low**: Custom implementations increase risk of bugs and miss security patches. While the current implementations appear functional, they lack the battle-testing and ongoing maintenance of official libraries.

### Mitigation
Replace custom implementations with OpenZeppelin equivalents:

```solidity
import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";
import "@openzeppelin/contracts/utils/Context.sol";
import "@openzeppelin/contracts/utils/math/SafeMath.sol";
```

## [L-03] Ownable constructor doesn't validate owner address

### Description
The `Ownable` constructor sets the owner to `msg.sender` without validating that it's not the zero address. While unlikely in practice (since `msg.sender` is always a valid address in a real transaction), this pattern doesn't follow best practices and could cause issues if the constructor is called in unusual contexts.

### Vulnerable Code
**Location:** `test.sol:46-48`
```solidity
constructor() {
    _setOwner(_msgSender());  // No validation
}
```

### Impact
- **Low**: In normal deployment, `msg.sender` is always valid. However, this lacks defensive programming and doesn't follow the same validation pattern used in `transferOwnership()`.

### Mitigation
Add validation or use `transferOwnership()` pattern:

```solidity
constructor() {
    address sender = _msgSender();
    require(sender != address(0), "Owner cannot be zero address");
    _setOwner(sender);
}
```

Or better, call the existing validation function:
```solidity
constructor() {
    transferOwnership(_msgSender());  // Reuses existing validation
}
```

## [L-04] Token decimals lack acceptable range validation

### Description
The constructor accepts `decimals_` parameter without validating it's within a reasonable range (typically 6-18 for ERC20 tokens). While extreme values (0 or >18) are technically valid, they can cause confusion, integration issues with DeFi protocols, and potential arithmetic problems.

### Vulnerable Code
**Location:** `test.sol:156`
```solidity
constructor(
    string memory name_,
    string memory symbol_,
    uint8 decimals_,  // No validation on this parameter
    uint256 totalSupply_,
    address feeReceiver_,
    address router
) {
    // ...
    _decimals = decimals_;  // Direct assignment without checks
}
```

### Impact
- **Low**: Unusual decimal values can cause:
  - UI/display issues in wallets and explorers
  - Integration problems with DeFi protocols expecting standard ranges
  - Potential arithmetic overflow/underflow in calculations

### Mitigation
Add range validation in constructor:

```solidity
constructor(
    // ... other params
    uint8 decimals_,
    // ... other params
) {
    require(decimals_ >= 6 && decimals_ <= 18, "Decimals must be 6-18");
    _decimals = decimals_;
    // ...
}
```

**Note:** The 6-18 range covers most legitimate ERC20 tokens (USDC=6, WBTC=8, most others=18).

## [L-05] Percentages should use standard `10_000` BPS

Instances:
1.
```
        swapTokensAtAmount = totalSupply_ * 1 / 1000;
```
2. 
```
        uint256 ownerAmount = totalSupply_ * 70 / 100;
```
3. 
```

        fees = amount * fee / 100;
```

## [L-6]: Unsafe ERC20 Operation

ERC20 functions may not behave as expected. For example: return values are not always meaningful. It is recommended to use OpenZeppelin's SafeERC20 library.

<details><summary>1 Found Instances</summary>

- Found in src/test.sol [Line: 349](src/test.sol#L349)

```solidity
    IERC20(stakingToken).transferFrom(msg.sender, address(this), _amount);
```

</details>

## [L-7]: Address State Variable Set Without Checks

Check for `address(0)` when assigning values to address state variables.

<details><summary>1 Found Instances</summary>


- Found in src/test.sol [Line: 72](src/test.sol#L72)

```solidity
    _owner = newOwner;
```

</details>

## [L-8]: Unchecked Return

Function returns a value but it is ignored. Consider checking the return value.

<details><summary>3 Found Instances</summary>

- Found in src/test.sol [Line: 349](src/test.sol#L349)

```solidity
    IERC20(stakingToken).transferFrom(msg.sender, address(this), _amount);
```

- Found in src/test.sol [Line: 363](src/test.sol#L363)

```solidity
    transfer(msg.sender, stakedAmount);
```

- Found in src/test.sol [Line: 389](src/test.sol#L389)

```solidity
    transfer(_user, reward);
```

</details>



## [I-01] State variables should use immutable/constant where possible

### Description
Several state variables are assigned in the constructor and never modified, making them good candidates for `immutable` or `constant` declarations. Using these keywords reduces gas costs (no storage slots needed) and clearly signals intent that these values will never change.

### Current Code
**Location:** Various locations in `test.sol`
```solidity
string private _name;           // Can be immutable
string private _symbol;         // Can be immutable
address public feeReceiver;     // Should be immutable
uint256 public fee;             // Can be constant (set to 3)
uint256 public swapTokensAtAmount; // Can be immutable
uint256 public stakingPeriod;   // Can be constant (set to 30 days)
uint256 public rewardRate;      // Can be immutable
```

### Impact
- **Informational**: Using `immutable`/`constant` saves gas on reads and makes code intent clearer. These variables are already effectively immutable but don't use the keyword.

### Mitigation
```solidity
string private immutable _name;
string private immutable _symbol;
address public immutable feeReceiver;
uint256 public constant FEE = 3;
uint256 public immutable swapTokensAtAmount;
uint256 public constant STAKING_PERIOD = 30 days;
uint256 public immutable rewardRate;
```

**Note:** `string` can be `immutable` in Solidity 0.8.16+, but `constant` is not allowed for strings.

## [I-02] Optimize storage layout for gas efficiency

### Description
State variables should be ordered to minimize storage slots used. Solidity packs variables into 32-byte slots. By ordering variables by size (uint256 together, then addresses, then bools/uint8s), the contract can use fewer storage slots, reducing deployment and runtime gas costs.

### Current Code
**Location:** `test.sol:128-140`
```solidity
// Current ordering wastes slots
string private _name;           // slot 0 (dynamic, separate)
string private _symbol;         // slot 1 (dynamic, separate)
uint8 private immutable _decimals;  // Not in storage (immutable)
uint256 private _totalSupply;   // slot 2
address public feeReceiver;     // slot 3 (20 bytes, wastes 12)
uint256 public fee;             // slot 4
bool private swapping;          // slot 5 (1 byte, wastes 31)
uint256 public swapTokensAtAmount; // slot 6
```

### Impact
- **Informational**: Poor storage layout increases gas costs for deployment and state reads/writes. While not a security issue, it affects operational costs.

### Mitigation
Group variables by size:
```solidity
// Group uint256 together (each uses full slot)
uint256 private _totalSupply;
uint256 public fee;
uint256 public swapTokensAtAmount;
uint256 public stakingPeriod;
uint256 public totalRewardsDistributed;
uint256 public rewardRate;

// Group addresses together (can pack 1 address + some small types)
address public feeReceiver;
address public immutable uniswapV2Pair;

// Small types together (packed into one slot)
bool private swapping;
uint8 private immutable _decimals;

// Dynamic types (always separate)
string private immutable _name;
string private immutable _symbol;
```

## [I-03] Magic values should be defined as constants

### Description
Literal values used in the code ("magic numbers") should be defined as named constants. This improves code readability, makes intent clear, and allows easy modification without searching through code.

### Current Code
**Location:** `test.sol:158, 161, 175, 179, 308`
```solidity
// Magic values without context
fee = 3;                                    // What does 3 mean?
swapTokensAtAmount = totalSupply_ * 1 / 1000;  // 1/1000 = 0.1%, but not clear
uint256 ownerAmount = totalSupply_ * 70 / 100; // 70% allocation
stakingPeriod = 30 days;                    // 30 days
fees = amount * fee / 100;                  // 100 = percentage base
```

### Impact
- **Informational**: Magic values reduce code maintainability and readability. Developers must infer meaning from context rather than having clear names.

### Mitigation
Define constants at the top of the contract:
```solidity
uint256 public constant FEE_BASIS_POINTS = 100;     // For percentage calculations
uint256 public constant FEE_PERCENT = 3;            // 3% fee
uint256 public constant SWAP_THRESHOLD_BPS = 10;    // 0.1% = 10/10000
uint256 public constant OWNER_ALLOCATION_PERCENT = 70; // 70% to owner
uint256 public constant STAKING_PERIOD = 30 days;
uint256 public constant REWARD_BASIS = 100;         // For reward calculations
```

Then use them:
```solidity
fee = FEE_PERCENT;
swapTokensAtAmount = (totalSupply_ * SWAP_THRESHOLD_BPS) / FEE_BASIS_POINTS;
uint256 ownerAmount = (totalSupply_ * OWNER_ALLOCATION_PERCENT) / FEE_BASIS_POINTS;
stakingPeriod = STAKING_PERIOD;
fees = (amount * fee) / FEE_BASIS_POINTS;
```
