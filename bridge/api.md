# WhaleRealm 前端合约 API

本文档面向 WhaleRealm 前端和订单索引服务，描述当前部署的合约地址、用户调用方法、链上查询方法、事件以及完整跨链调用链。

本文档以仓库中的 Solidity 合约和部署记录为准。所有业务合约均使用 UUPS 代理；前端必须调用 **Proxy（代理）地址**，不能调用 Implementation（实现）地址。

## 1. 网络与地址

### 1.1 网络标识

| 网络 | EVM Chain ID | Hyperlane Domain | 原生币用途 |
| --- | ---: | ---: | --- |
| BSC | 56 | 56 | 支付 BSC 交易 Gas 和 BSC → ENI 的 Hyperlane 费用 |
| ENI | 263 | 263 | 支付 ENI 交易 Gas 和 ENI → BSC 的 Hyperlane 费用 |

> ENI 的 RPC、原生币符号和区块浏览器地址未记录在当前部署文件中，前端配置前应向 ENI 链方确认，不能自行猜测。

### 1.2 前端必须使用的业务合约

| 网络 | 合约 | 地址 | 用途 |
| --- | --- | --- | --- |
| BSC | USDT | `0x55d398326f99059fF775485246999027B3197955` | 用户存入和赎回收到的原始资产 |
| BSC | USDC | `0x8AC76a51cc950d9822D68b83fE1Ad97B32Cd580d` | 用户存入和赎回收到的原始资产 |
| BSC | BridgeVault Proxy | `0x2259EE6ed78E03FD876889b260fDbC7CC37d09d6` | 用户调用 `deposit` 的入口，保管原始资产 |
| BSC | BscHyperlaneRouter Proxy | `0xD5A0943E40C7A607C8FA6bc4e1D3B5391e8d8e46` | 发送锁仓消息、处理 ENI 的赎回消息 |
| ENI | mUSDT Proxy | `0x81f53464047caF08Ac00643f41f20b3c2c4360BC` | USDT 在 ENI 上的映射资产 |
| ENI | mUSDC Proxy | `0xD8dd944B5D0d49874F7c908315677739e0021467` | USDC 在 ENI 上的映射资产 |
| ENI | EniHyperlaneRouter Proxy | `0x7B1F537f8681F23c529D889a9b9C8daF8999D893` | 用户调用 `redeem` 的入口、处理 BSC 的铸币消息 |

BSC USDT/USDC 地址来自 `deployments/56-bsc-business.json`；其余业务地址同时记录在 `deployAddr.md` 和部署清单中。

### 1.3 Hyperlane 应用合约

| 网络 | 合约 | 地址 |
| --- | --- | --- |
| BSC | Mailbox | `0x2971b9Aec44bE4eb673DF1B88cDB57b96eefe8a4` |
| BSC | Application ISM | `0x5B16DA9f8b62D2Ac6aFF627FF00864F9716341cF` |
| BSC | Application Hook | `0xf66D519f082A61D9a5880f591336298481E59060` |
| BSC | Merkle Tree Hook | `0xFDb9Cd5f9daAA2E4474019405A328a88E7484f26` |
| BSC | Interchain Gas Paymaster | `0x78E25e7f84416e69b9339B0A6336EB6EFfF6b451` |
| ENI | Mailbox | `0x4650678ebD9B8198A6D668bc1E58Fa7371B9651D` |
| ENI | Application ISM | `0x94AD81e38Ea92dF6224b792F0662A90a14487D33` |
| ENI | Application Hook | `0xB3799Ea2234B6D66471a4282f3572e37029c85b6` |
| ENI | Merkle Tree Hook | `0xf054053AcEB67e53D3223E6A3e0e5113445d91b6` |

前端报价应调用当前源链 Router 的 `mailbox()` 和 `applicationHook()` 查询实际地址，不应只依赖写死配置。

### 1.4 Hyperlane 基础设施地址

这些地址通常不由普通用户前端直接调用，列出用于部署核验和运维页面。

#### BSC

| 合约 | 地址 |
| --- | --- |
| Static Message ID Multisig ISM Factory | `0x4B1d8352E35e3BDE36dF5ED2e73C24E35c4a96b7` |
| Static Aggregation Hook Factory | `0x73AC2db1efB07A3432a2A1128e40a63DA149351f` |
| Validator Announce | `0x7024078130D9c2100fEA474DAD009C2d1703aCcd` |
| Proxy Admin | `0x65993Af9D0D3a64ec77590db7ba362D6eB78eF70` |

#### ENI

| 合约 | 地址 |
| --- | --- |
| Static Merkle Root Multisig ISM Factory | `0x2088d5c78F2a015C85b72fF0a22b7d82baB76884` |
| Static Message ID Multisig ISM Factory | `0x47b729d13113524B15C4B150777072a621f15Da4` |
| Static Aggregation ISM Factory | `0x01df54CbA7fFC2559dc5EAC3DCd3C0D809F0A4A0` |
| Static Aggregation Hook Factory | `0x355aB425357b5B342Fb68370757F03703e7Bb44f` |
| Domain Routing ISM Factory | `0x5A0B009f53d024B6A50B4d6a53fa234b8DE55F9D` |
| Incremental Domain Routing ISM Factory | `0xB814eA4694C75ff3BE9d3fd0Ad69d3a73C4a4160` |
| Static Merkle Root Weighted Multisig ISM Factory | `0x015643048b0210609A9C09f9D23163323CB08c60` |
| Static Message ID Weighted Multisig ISM Factory | `0x9177F4Ba092FaaAae6563A31803e0527E0acc082` |
| Interchain Account Router | `0x44DfB2335BA7782A85D874521ddda5D7C2F0Dbd2` |
| Validator Announce | `deployAddr.md` 中的值不完整，暂不可用 |
| Test Recipient | `0x186E4a11668061d4439fa83E2118fd77e274b77b` |
| Proxy Admin | `0x3D1986090c874fa01f090667cB19F2e946d15E32` |

> `deployAddr.md` 当前记录的 ENI Validator Announce 为 `0x4557a9df9Ce0B63b216ce09aFccF98DDfc`，不是合法的 20 字节 EVM 地址，疑似复制时被截断。修正来源文件并完成链上核验前，前端和运维工具都不能使用该值。

### 1.5 实现合约（禁止作为业务调用地址）

| 网络 | 实现合约 | 地址 |
| --- | --- | --- |
| BSC | BscHyperlaneRouter Implementation | `0x8b0feBacd665463607E42056dFa6784B5D332D26` |
| BSC | BridgeVault Implementation | `0xFd76C3a52EB104e36820E67022e94Fa1929Ca347` |
| ENI | EniHyperlaneRouter Implementation | `0xc0d7f8010b4892c2e9313582D2b0dC41305EC2d0` |
| ENI | mUSDT Implementation | `0x869d138862E82dcd9E384Ac3c2358dbA8e3AEd40` |
| ENI | mUSDC Implementation | `0xA0ec37CDdaBb85FD9755Ca2eB5881BeCF63afb1e` |

当前部署记录中的管理员多签为 `0x45e13D58122035B8b9e1e3D6849d95561420e993`。上线前仍应通过 `hasRole` 在链上核验实际角色。

## 2. 金额、手续费和通用约定

- 所有金额参数都是代币最小单位，前端必须使用 `parseUnits`，不能使用 JavaScript 浮点数。
- 当前部署脚本要求 BSC USDT 和 USDC 为 18 位小数；mUSDT/mUSDC 继承 ERC-20 默认值，也是 18 位。前端仍应调用 `decimals()` 获取实际值。
- `feeBps` 和 `redeemFeeBps` 的分母为 `10_000`。例如 `200` 表示 2%。
- 资产手续费计算为 `max(grossAmount * feeBps / 10_000, minimumFee)`，Solidity 除法向下取整。
- 用户实际到账 `netAmount = grossAmount - fee`。
- Hyperlane 费用使用源链原生币支付，通过交易的 `value` 传入，与代币手续费是两笔不同的费用。
- Router 只使用实际报价，多传的原生币会退回付款人；少传会以 `InsufficientFee(supplied, required)` 回滚。
- 日额度的日期键为 `floor(block.timestamp / 86400)`，按照 UTC 自然日计算。
- 首期消息永不过期，`deadline` 固定为 `2^48 - 1`。
- `messageId` 是 WhaleRealm 业务消息 ID；`hyperlaneMessageId` 是 Hyperlane 消息 ID。两者不能混用。

## 3. BSC → ENI：锁仓并铸造

### 3.1 完整调用链

1. 前端在 BSC 读取用户 USDT/USDC 余额、授权额度以及 Vault 资产配置。
2. 授权不足时，用户调用代币 `approve(BridgeVault, amount)`。
3. 前端获取 Hyperlane 原生币报价，并展示代币手续费、预计到账量和原生币费用。
4. 用户调用 BSC BridgeVault 的 `deposit(token, amount, recipient)`，同时传入原生币 `value`。
5. Vault 按实际收到的代币数量计算费用、增加负债并调用 BSC Router 的 `dispatchLock`。
6. BSC Router 调用 Hyperlane Mailbox 的 `dispatch`，发出 `MessageDispatched`；Vault 发出 `DepositInitiated`。
7. Validator/Relayer 将消息提交到 ENI Mailbox，Mailbox 调用 ENI Router 的 `handle`。
8. ENI Router 校验消息、额度和重放状态后铸造 mUSDT/mUSDC，发出 `MintCompleted`。

### 3.2 ERC-20 授权

```solidity
function balanceOf(address account) external view returns (uint256);
function allowance(address owner, address spender) external view returns (uint256);
function approve(address spender, uint256 amount) external returns (bool);
function decimals() external view returns (uint8);
function symbol() external view returns (string memory);
```

`spender` 必须是 BSC BridgeVault Proxy：`0x2259EE6ed78E03FD876889b260fDbC7CC37d09d6`。

### 3.3 `BridgeVault.deposit`

```solidity
function deposit(address token, uint256 amount, address recipient)
    external
    payable
    returns (bytes32 messageId);
```

通俗说明：把用户的 BSC USDT/USDC 锁进 Vault，并发送一条消息，让 ENI 给 `recipient` 铸造扣除手续费后的 mToken。

| 参数 | 说明 |
| --- | --- |
| `token` | BSC USDT 或 USDC 地址 |
| `amount` | 希望从钱包转入的数量，使用最小单位 |
| `recipient` | ENI 上接收 mUSDT/mUSDC 的地址，可以与当前钱包不同 |
| `msg.value` | Hyperlane 原生币费用，使用 BNB 支付 |

返回值 `messageId` 适合 `eth_call` 模拟；真实交易的最终值应从 `DepositInitiated` 或 `MessageDispatched` 事件读取。

调用前必须检查：

- 钱包当前链为 BSC（56）。
- `allowance(user, vault) >= amount`。
- Vault 未全局暂停，`paused() == false`。
- `assetConfig(token).enabled == true`。
- `assetConfig(token).paused == false`。
- `depositPaused(token) == false`。
- `minAmount <= amount <= maxAmount`。
- 当日资产额度和用户额度足够。
- `recipient` 不是零地址、Vault 或 BSC Router。

> Vault 使用实际到账余额计算 `grossAmount`。前端展示输入金额时不能假设所有 ERC-20 都一定足额到账；最终金额以 `DepositInitiated.amount` 为准。

### 3.4 BSC → ENI 事件

```solidity
event DepositInitiated(
    bytes32 indexed messageId,
    uint256 indexed sourceChainId,
    uint256 indexed targetChainId,
    address token,
    address sender,
    address recipient,
    uint256 amount,
    uint256 fee,
    uint256 nonce
);

event MessageDispatched(
    bytes32 indexed messageId,
    bytes32 indexed hyperlaneMessageId,
    uint8 operation
);

event MintCompleted(
    bytes32 indexed messageId,
    address indexed token,
    address indexed recipient,
    uint256 amount
);
```

- `operation == 0` 表示 `LOCK_MINT`。
- `DepositInitiated.amount` 是 Vault 实际收到的总量。
- `MintCompleted.amount` 是扣除资产手续费后的到账量。
- 订单服务应以 `messageId` 关联源链和目标链事件。

## 4. ENI → BSC：销毁并解锁

### 4.1 完整调用链

1. 前端在 ENI 读取用户 mUSDT/mUSDC 余额、冻结状态和 Router 路由配置。
2. 前端获取 Hyperlane 原生币报价，并展示销毁总量、资产手续费、BSC 预计到账量和原生币费用。
3. 用户直接调用 ENI Router 的 `redeem(bridgedToken, amount, recipient)`；不需要 ERC-20 `approve`。
4. ENI Router 计算费用和额度，然后通过 mToken 的 `bridgeBurn` 销毁用户的全部 `amount`。
5. ENI Router 调用 Mailbox `dispatch` 并发出 `BurnInitiated`。
6. Validator/Relayer 将消息提交到 BSC Mailbox，Mailbox 调用 BSC Router 的 `handle`。
7. BSC Router 校验消息后调用 Vault `release`。
8. Vault 减少原始负债，将扣除手续费后的 USDT/USDC 转给 `recipient`，发出 `WithdrawCompleted`。

### 4.2 `EniHyperlaneRouter.redeem`

```solidity
function redeem(address bridgedToken, uint256 amount, address recipient)
    external
    payable
    returns (bytes32 messageId, bytes32 hyperlaneMessageId);
```

通俗说明：销毁用户在 ENI 上的 mUSDT/mUSDC，并通知 BSC Vault 把扣除手续费后的原始 USDT/USDC 发给 `recipient`。

| 参数 | 说明 |
| --- | --- |
| `bridgedToken` | ENI mUSDT 或 mUSDC Proxy 地址 |
| `amount` | 要销毁的 mToken 总量，使用最小单位 |
| `recipient` | BSC 上接收 USDT/USDC 的地址 |
| `msg.value` | Hyperlane 原生币费用，使用 ENI 原生币支付 |

调用前必须检查：

- 钱包当前链为 ENI（263）。
- `balanceOf(user) >= amount`，不需要授权 Router。
- Router 和对应 mToken 均未全局暂停。
- `isFrozen(user) == false`。
- `bscTokenByBridgedToken(bridgedToken)` 返回非零地址。
- `routeByBscToken(bscToken).enabled == true` 且 `paused == false`。
- `redeemPaused(bscToken) == false`。
- `minAmount <= amount <= maxAmount`，当日资产额度和用户额度足够。
- `recipient` 不是零地址或 ENI Router。

### 4.3 ENI → BSC 事件

```solidity
event BurnInitiated(
    bytes32 indexed messageId,
    bytes32 indexed hyperlaneMessageId,
    address indexed token,
    address sender,
    address recipient,
    uint256 amount,
    uint256 fee,
    uint256 nonce
);

event MessageProcessed(bytes32 indexed messageId, uint8 operation);

event WithdrawCompleted(
    bytes32 indexed messageId,
    address indexed token,
    address indexed recipient,
    uint256 amount
);
```

- `operation == 1` 表示 `BURN_UNLOCK`。
- `BurnInitiated.amount` 是销毁总量，`WithdrawCompleted.amount = amount - fee`。
- `messageId` 和 `hyperlaneMessageId` 可直接从源链同一个 `BurnInitiated` 事件取得。

## 5. Hyperlane 原生币报价

业务 Router 没有单独暴露 `quoteFee` 方法。前端需要构造消息体，然后调用源链 Mailbox：

```solidity
function quoteDispatch(
    uint32 destinationDomain,
    bytes32 recipientAddress,
    bytes calldata messageBody,
    bytes calldata metadata,
    address hook
) external view returns (uint256 fee);
```

本项目的参数为：

- `destinationDomain`：BSC → ENI 为 `263`；ENI → BSC 为 `56`。
- `recipientAddress`：目标 Router 地址左侧补零为 `bytes32`。
- `messageBody`：按第 6 节结构执行 `abi.encode`。
- `metadata`：`0x`。
- `hook`：源链 Router 的 `applicationHook()`。

BSC → ENI 报价时，消息中的 `grossAmount` 应使用预计实际到账量。当前部署的标准 USDT/USDC 可按用户输入金额构造；如果以后接入转账扣费代币，前端无法在转账前精确知道 Vault 实收金额，应由后端模拟或新增只读报价接口后再接入，不能盲用用户输入值。

两种方向的报价消息都使用当前读取到的 `nonce() + 1`。并发交易可能令 nonce 在签名前变化，因此该报价只能作为本次提交的即时估算；提交前应重新读取配置和报价，并为 `msg.value` 留出余量。

建议在报价时调用源链 Router 的以下 getter 获取实时配置：

```solidity
function mailbox() external view returns (address);
function applicationHook() external view returns (address);
function remoteDomain() external view returns (uint32);
function remoteRouter() external view returns (bytes32);
function nonce() external view returns (uint256);
```

报价和交易之间可能出现配置或网络费用变化。推荐适量上浮 `msg.value`，Router 会把未使用的原生币退回用户。不要直接把 `InterchainGasPaymaster` 地址当作用户付款入口；当前业务合约通过 Mailbox 和 Application Hook 完成报价与派发。

## 6. 跨链消息格式

### 6.1 消息结构

```solidity
struct Message {
    uint8 version;
    uint8 operation;
    uint256 sourceChainId;
    uint256 targetChainId;
    uint32 sourceDomain;
    uint32 targetDomain;
    address sourceRouter;
    address targetRouter;
    address sourceToken;
    address targetToken;
    address sender;
    address recipient;
    uint256 grossAmount;
    uint256 fee;
    uint256 netAmount;
    uint256 nonce;
    uint48 deadline;
}
```

固定规则：

| 字段 | 规则 |
| --- | --- |
| `version` | 当前为 `3` |
| `operation` | `0 = LOCK_MINT`，`1 = BURN_UNLOCK` |
| `grossAmount` | 用户锁仓或销毁的总量 |
| `fee` | 从资产中扣除的协议手续费 |
| `netAmount` | 用户目标链到账量；必须满足 `grossAmount = fee + netAmount` |
| `nonce` | 源业务合约递增 nonce，当前交易使用 `nonce() + 1` |
| `deadline` | 固定为 `281474976710655`，即 `2^48 - 1` |

编码与 ID：

```text
messageBody = abi.encode(Message)
messageId   = keccak256(messageBody)
```

### 6.2 BSC → ENI 字段

| 字段 | 值 |
| --- | --- |
| `operation` | `0` |
| `sourceChainId/sourceDomain` | `56 / 56` |
| `targetChainId/targetDomain` | `263 / 263` |
| `sourceRouter` | BSC Router Proxy |
| `targetRouter` | ENI Router Proxy |
| `sourceToken` | BSC USDT 或 USDC |
| `targetToken` | ENI mUSDT 或 mUSDC |
| `sender` | BSC 付款钱包 |
| `recipient` | ENI 收款钱包 |

### 6.3 ENI → BSC 字段

| 字段 | 值 |
| --- | --- |
| `operation` | `1` |
| `sourceChainId/sourceDomain` | `263 / 263` |
| `targetChainId/targetDomain` | `56 / 56` |
| `sourceRouter` | ENI Router Proxy |
| `targetRouter` | BSC Router Proxy |
| `sourceToken` | ENI mUSDT 或 mUSDC |
| `targetToken` | BSC USDT 或 USDC |
| `sender` | ENI 付款钱包 |
| `recipient` | BSC 收款钱包 |

## 7. 前端查询接口

### 7.1 BridgeVault 查询

```solidity
function paused() external view returns (bool);
function router() external view returns (address);
function targetChainId() external view returns (uint256);
function nonce() external view returns (uint256);
function depositPaused(address token) external view returns (bool);
function liability(address token) external view returns (uint256);
function released(bytes32 messageId) external view returns (bool);
function surplus(address token) external view returns (uint256);

function assetConfig(address token) external view returns (
    bool enabled,
    bool paused,
    uint16 feeBps,
    uint128 minimumFee,
    uint128 minAmount,
    uint128 maxAmount,
    uint128 depositDailyLimit,
    uint128 depositUserDailyLimit,
    uint128 releaseDailyLimit,
    uint128 releaseUserDailyLimit
);

function dailyDeposited(address token, uint256 day) external view returns (uint256);
function userDailyDeposited(address token, address user, uint256 day) external view returns (uint256);
function dailyReleased(address token, uint256 day) external view returns (uint256);
function userDailyReleased(address token, address user, uint256 day) external view returns (uint256);
```

前端可按以下方式计算存款剩余额度：

```text
assetRemaining = max(depositDailyLimit - dailyDeposited(token, day), 0)
userRemaining  = max(depositUserDailyLimit - userDailyDeposited(token, user, day), 0)
available      = min(maxAmount, assetRemaining, userRemaining, walletBalance)
```

### 7.2 ENI Router 查询

```solidity
function paused() external view returns (bool);
function mailbox() external view returns (address);
function applicationIsm() external view returns (address);
function applicationHook() external view returns (address);
function remoteChainId() external view returns (uint256);
function remoteDomain() external view returns (uint32);
function remoteRouter() external view returns (bytes32);
function nonce() external view returns (uint256);
function redeemPaused(address bscToken) external view returns (bool);
function bscTokenByBridgedToken(address bridgedToken) external view returns (address);
function processed(bytes32 messageId) external view returns (bool);
function hyperlaneMessageIds(bytes32 messageId) external view returns (bytes32);

function routeByBscToken(address bscToken) external view returns (
    address bridgedToken,
    bool enabled,
    bool paused,
    uint16 redeemFeeBps,
    uint128 minimumFee,
    uint128 minAmount,
    uint128 maxAmount,
    uint128 mintDailyLimit,
    uint128 mintUserDailyLimit,
    uint128 redeemDailyLimit,
    uint128 redeemUserDailyLimit
);

function dailyMinted(address token, uint256 day) external view returns (uint256);
function userDailyMinted(address token, address user, uint256 day) external view returns (uint256);
function dailyRedeemed(address token, uint256 day) external view returns (uint256);
function userDailyRedeemed(address token, address user, uint256 day) external view returns (uint256);
```

`dailyMinted` 和 `dailyRedeemed` 的 key 是 ENI mToken 地址，不是 BSC 原始代币地址。

### 7.3 BSC Router 查询

```solidity
function paused() external view returns (bool);
function mailbox() external view returns (address);
function applicationIsm() external view returns (address);
function applicationHook() external view returns (address);
function vault() external view returns (address);
function remoteChainId() external view returns (uint256);
function remoteDomain() external view returns (uint32);
function remoteRouter() external view returns (bytes32);
function remoteToken(address bscToken) external view returns (address eniToken);
function processed(bytes32 messageId) external view returns (bool);
function hyperlaneMessageIds(bytes32 messageId) external view returns (bytes32);
```

### 7.4 mUSDT/mUSDC 查询及普通 ERC-20 方法

```solidity
function name() external view returns (string memory);
function symbol() external view returns (string memory);
function decimals() external view returns (uint8);
function totalSupply() external view returns (uint256);
function balanceOf(address account) external view returns (uint256);
function allowance(address owner, address spender) external view returns (uint256);
function transfer(address to, uint256 value) external returns (bool);
function approve(address spender, uint256 value) external returns (bool);
function transferFrom(address from, address to, uint256 value) external returns (bool);
function paused() external view returns (bool);
function isFrozen(address account) external view returns (bool);
function bridgeRouter() external view returns (address);
```

冻结账户不能转入、转出、授权或赎回。代币全局暂停时，转账、授权、铸造和销毁均会失败。

## 8. 协议跨链接口（普通前端不要直接调用）

以下方法构成完整跨链执行链，但调用者受到严格限制。

### 8.1 BSC Router `dispatchLock`

```solidity
function dispatchLock(
    address token,
    address sender,
    address recipient,
    uint256 grossAmount,
    uint256 fee,
    uint256 netAmount,
    uint256 nonce,
    uint48 deadline
) external payable returns (bytes32 messageId, bytes32 hyperlaneMessageId);
```

只能由当前 BridgeVault 调用。用户直接调用会收到 `UnauthorizedBridgeCaller`。

### 8.2 Router `handle`

```solidity
function handle(uint32 origin, bytes32 sender, bytes calldata body) external payable;
```

BSC Router 和 ENI Router 都实现此方法。它只能由各自配置的 Hyperlane Mailbox 调用：

- ENI `handle` 处理 `LOCK_MINT`，铸造 mToken。
- BSC `handle` 处理 `BURN_UNLOCK`，调用 Vault 释放原始资产。

普通前端、管理员和 Relayer 都不应直接调用 Router `handle`；Relayer 应把消息提交给官方 Mailbox。

### 8.3 Vault `release`

```solidity
function release(
    bytes32 messageId,
    address token,
    address recipient,
    uint256 amount,
    uint256 liabilityReduction
) external;
```

只能由持有锁定 `RELEASER_ROLE` 的 BSC Router 调用。`amount` 是用户收到的净额，`liabilityReduction` 是本次销毁对应的总负债减少量。

### 8.4 mToken `mint` 和 `bridgeBurn`

```solidity
function mint(address to, uint256 amount) external;
function bridgeBurn(address from, uint256 amount) external;
```

只能由当前 ENI Router 调用。管理员和用户都不能通过这些方法任意增发或销毁。

## 9. 事件与订单状态

推荐状态映射：

| 前端状态 | 判断依据 |
| --- | --- |
| `WalletConfirming` | 已请求钱包签名，尚未取得交易哈希 |
| `SourcePending` | 已取得源链交易哈希，receipt 尚未成功 |
| `SourceConfirming` | 源链 receipt 成功，等待业务要求的确认数 |
| `Signing` | 已发现 `DepositInitiated` 或 `BurnInitiated`，目标链尚无完成事件 |
| `TargetPending` | 已观察到 Hyperlane 交付尝试或目标链交易哈希 |
| `Completed` | BSC → ENI 发现 `MintCompleted`；ENI → BSC 发现 `WithdrawCompleted` |
| `FailedRetryable` | 源链成功，但目标链提交因 RPC、Gas、暂停或额度等原因暂未成功 |
| `ManualReview` | 路由/金额不一致、资金不足、消息验证失败等需要人工处理 |

索引事件时必须同时保存：

- 源链 ID、源交易哈希和日志索引。
- `messageId` 和 `hyperlaneMessageId`。
- 资产、发送人、接收人、总量、手续费、净额和 nonce。
- 目标链交易哈希及完成事件。

目标事件可能因为 Relayer 重试而延迟，但同一 `messageId` 只能成功执行一次。不要因为等待时间较长就让用户再次存款或再次销毁。

## 10. 常见错误

| 自定义错误 | 通俗说明 | 前端建议 |
| --- | --- | --- |
| `ZeroAddress()` | 地址不能为零地址 | 检查 token 和 recipient |
| `ZeroAmount()` | 数量为零，或扣费后没有可到账金额 | 检查输入和最低手续费 |
| `UnsupportedAsset(token)` | 资产未配置或未启用 | 隐藏该资产并刷新链上配置 |
| `AssetPaused(token)` | 该资产整体暂停 | 禁止提交并显示维护提示 |
| `DepositPaused(token)` | BSC → ENI 存款方向暂停 | 只禁用该方向 |
| `RedeemPaused(token)` | ENI → BSC 赎回方向暂停 | 只禁用该方向 |
| `InvalidRecipient(recipient)` | 收款地址不允许 | 检查零地址和业务合约地址 |
| `InvalidConfiguration()` | Router、Mailbox 或远端配置不完整 | 停止交易并告警 |
| `InvalidMessage()` | 跨链消息字段或金额校验失败 | 进入人工审核，不能重发新业务消息 |
| `MessageAlreadyProcessed(messageId)` | 消息已经执行过 | 查询目标链完成事件 |
| `LimitExceeded(amount, limit)` | 超过单笔或当日额度 | 展示当前允许的最大值 |
| `InsufficientFee(supplied, required)` | 原生币 Hyperlane 费用不足 | 使用 `required` 重新报价 |
| `NativeRefundFailed()` | 多余原生币无法退回付款地址 | 不要使用拒收原生币的合约钱包 |
| `Insolvent(token, balance, liability)` | Vault 余额不足以覆盖负债 | 立即停止并进入最高级别人工处理 |
| `AccountIsFrozen(account)` | 账户被冻结 | 禁止转账或赎回并提示联系支持 |
| `InvalidMailbox(caller)` | 非官方 Mailbox 调用了入站接口 | 安全告警 |
| `InvalidOrigin(origin)` | 消息来自错误 Domain | 安全告警 |
| `InvalidRemoteRouter(sender)` | 消息来自错误 Router | 安全告警 |

标准 ERC-20 还可能因为余额或授权不足回滚；AccessControl 方法可能返回角色不足错误。

## 11. ethers v6 最小调用示例

### 11.1 BSC 存入

```ts
import { Contract, parseUnits } from "ethers";

const USDT = "0x55d398326f99059fF775485246999027B3197955";
const VAULT = "0x2259EE6ed78E03FD876889b260fDbC7CC37d09d6";

const token = new Contract(USDT, [
  "function decimals() view returns (uint8)",
  "function allowance(address,address) view returns (uint256)",
  "function approve(address,uint256) returns (bool)",
], signer);

const vault = new Contract(VAULT, [
  "function deposit(address,uint256,address) payable returns (bytes32)",
  "event DepositInitiated(bytes32 indexed messageId,uint256 indexed sourceChainId,uint256 indexed targetChainId,address token,address sender,address recipient,uint256 amount,uint256 fee,uint256 nonce)",
], signer);

const amount = parseUnits("100", await token.decimals());
const owner = await signer.getAddress();

if (await token.allowance(owner, VAULT) < amount) {
  await (await token.approve(VAULT, amount)).wait();
}

// hyperlaneFee 由第 5 节的 Mailbox.quoteDispatch 获取，并可适量上浮。
const tx = await vault.deposit(USDT, amount, eniRecipient, { value: hyperlaneFee });
const receipt = await tx.wait();
```

### 11.2 ENI 赎回

```ts
import { Contract, parseUnits } from "ethers";

const MUSDT = "0x81f53464047caF08Ac00643f41f20b3c2c4360BC";
const ENI_ROUTER = "0x7B1F537f8681F23c529D889a9b9C8daF8999D893";

const mToken = new Contract(MUSDT, [
  "function decimals() view returns (uint8)",
  "function balanceOf(address) view returns (uint256)",
  "function isFrozen(address) view returns (bool)",
], provider);

const router = new Contract(ENI_ROUTER, [
  "function redeem(address,uint256,address) payable returns (bytes32,bytes32)",
  "event BurnInitiated(bytes32 indexed messageId,bytes32 indexed hyperlaneMessageId,address indexed token,address sender,address recipient,uint256 amount,uint256 fee,uint256 nonce)",
], signer);

const amount = parseUnits("100", await mToken.decimals());
const tx = await router.redeem(MUSDT, amount, bscRecipient, { value: hyperlaneFee });
const receipt = await tx.wait();
```

## 12. 管理接口速查

普通用户前端不得调用本节方法。管理后台应要求多签、展示当前配置，并在升级或关键配置变更前执行 Drain Checker。

### BridgeVault

```solidity
configureAsset(address token, AssetConfig config)
proposeRouter(address newRouter)
executeRouter()
setDepositPaused(address token, bool paused)
withdrawSurplus(address token, address recipient, uint256 amount, bytes32 reconciliationId)
pause()
unpause()
```

### BSC Router

```solidity
proposeApplicationIsm(address ism)
executeApplicationIsm()
proposeApplicationHook(address hook)
executeApplicationHook()
proposeRoute(address localToken, address remoteToken)
executeRoute(address localToken)
proposeMailbox(address mailbox)
executeMailbox()
proposeVault(address vault)
executeVault()
proposeRemote(uint256 chainId, uint32 domain, bytes32 router)
executeRemote()
pause()
unpause()
```

### ENI Router

```solidity
proposeApplicationIsm(address ism)
executeApplicationIsm()
proposeApplicationHook(address hook)
executeApplicationHook()
proposeRoute(address bscToken, RouteConfig config)
executeRoute(address bscToken)
configureRoute(address bscToken, RouteConfig config)
proposeMailbox(address mailbox)
executeMailbox()
proposeRemote(uint256 chainId, uint32 domain, bytes32 router)
executeRemote()
setRedeemPaused(address bscToken, bool paused)
pause()
unpause()
```

### mUSDT/mUSDC

```solidity
freeze(address account, bytes32 reasonCode)
unfreeze(address account, bytes32 reasonCode)
proposeBridgeRouter(address newRouter)
executeBridgeRouter()
pause()
unpause()
```

Mailbox、Vault、远端 Router、资产路由、ISM、Hook 和 Token Router 的变更均属于高风险操作。相关合约需要暂停，提案和执行必须位于不同区块，并且必须先确认没有在途业务消息。

## 13. 上线前核验清单

- 使用 Proxy 地址创建合约实例，拒绝 Implementation 地址。
- 通过链上 getter 核验两端 `mailbox`、`applicationIsm`、`applicationHook`、`remoteDomain` 和 `remoteRouter`。
- 核验 BSC `vault()`、`remoteToken()`，以及 ENI `bscTokenByBridgedToken()`、`routeByBscToken()`。
- 核验所有业务合约 `paused()`、方向暂停和资产暂停状态。
- 读取实际 `decimals()`，不要仅依赖静态配置。
- 用 Mailbox `quoteDispatch` 获取费用，并为费用变化留出余量。
- 以源链事件中的 `messageId` 和 `hyperlaneMessageId` 作为订单最终标识。
- 只把 `MintCompleted` 或 `WithdrawCompleted` 作为跨链完成依据。
- 保存交易哈希、日志索引和区块号，处理链重组和 Relayer 重试。
- 配置地址与链上 getter 不一致时停止交易并告警，不要自动采用未知地址。

## 14. 运维校验值

`deployAddr.md` 记录的官方运行文件 SHA-256：

| 组件 | SHA-256 |
| --- | --- |
| Validator | `65bd0f9863d692439a1eca2ce467bd1348e88bdbff7fb70b1d636b530124e1fb` |
| Relayer | `8d405cbcd3795e426afd9a79b345092f235f7180fc71d2b9bd5a1f5fcd39b008` |

这些哈希用于运维启动校验，不是合约地址，也不参与前端交易构造。
