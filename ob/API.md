# OB Protocol API

本文档面向前端、钱包和 Operator。正式合约部署在 BSC 主网，链 ID 为 `56`；所有金额均使用代币最小单位传入，USDT 与 OB 均为 `18` 位小数。部署地址从部署脚本输出或部署后的环境文件读取，不要写死在前端代码中。

## 调用约定

- 普通用户的写操作统一调用 `OB_GATEWAY_ADDRESS`（`ObV2Gateway`）。Gateway 会把用户地址附加到内部调用末尾，业务合约通过 `trustedGateway` 识别真实用户。
- 写入 ERC20 前，先对实际扣款合约完成 `approve`。购买卡牌需要给 `CardManager` 授权 USDT/OB；激活和续费需要给 `MiningSystem` 授权 USDT；买卖考核代币需要给 `TradingRouter` 授权对应的 USDT 或考核代币；提现、领取奖励不需要用户授权。
- 所有交易都必须等待链上确认，并以事件或状态查询作为最终结果；不要仅依赖交易发送端返回值。
- 读操作可以直接调用业务合约的 `view` 方法，也可以优先调用 `USER_DASHBOARD_ADDRESS` 的聚合查询。
- `U50`、`U130`、节点卡只能由 Operator 铸造，用户不能购买；节点 NFT 质押后永久锁定，达到 5 倍收益上限后出局但不能取回 NFT。
- 三个创世豁免地址的仓位只能由对应地址通过 `getMyGenesisPositions()` 查询。链上数据本身不能绝对保密，前端不要向其他地址展示该接口返回值。

## 枚举值

### `MiningCardType`

| 数值 | 类型 | 面值 | 退出倍数 | 日产出（USDT 等值 OB） | 24 小时卖出额度 |
|---:|---|---:|---:|---:|---:|
| `0` | `U50` | 50 | 3 倍 | 0.7 | 1 |
| `1` | `U100` | 100 | 首张高档按规则 | 1.4 | 20 |
| `2` | `U130` | 130 | 3 倍 | 1.7 | 2 |
| `3` | `U300` | 300 | 首张高档按规则 | 4.3 | 60 |
| `4` | `U1000` | 1,000 | 首张高档按规则 | 15 | 200 |
| `5` | `U3000` | 3,000 | 首张高档按规则 | 33 | 600 |
| `6` | `U10000` | 10,000 | 首张高档按规则 | 90 | 3,000 |

卡牌铸币费（每 30 天）依次为：`U50=(10,3)`、`U100=(20,5)`、`U130=(30,3)`、`U300=(60,10)`、`U1000=(200,30)`、`U3000=(300,50)`、`U10000=(700,100)`；元组单位为 `(InteractionPool USDT, Foundation USDT)`。

### `MiningPaymentMethod`

- `0 = Usdt`：100% USDT；购买面值的 30%记录为当时 Operator 的可提现奖励，全部购买 USDT 仍进入 InteractionPool。
- `1 = UsdtAndOb`：50% USDT + 50% OB；OB 数量按现货报价计算，不产生 30% Operator 购买奖励。

### `NodeType`

`0 = Foundation`（无面值、不参与出局）、`1 = Genesis`（5,000 U）、`2 = CoFounder`（3,000 U）、`3 = Community`（1,200 U）。节点由 Operator 铸造，质押后按节点收益规则累计，毛收益达到面值 5 倍后出局。

## 用户读接口

### `UserDashboard`

| 方法 | 参数 | 返回 | 用途 |
|---|---|---|---|
| `overview(address account)` | 用户地址 | `Overview` | 工作卡数、已出局卡数、工作面值、24 小时卖出额度、激活时间、最大激活时间、动态/组织/节点待领取奖励 |
| `positions(address account,uint256 offset,uint256 limit)` | 地址、分页偏移、数量（1-100） | `MiningSystem.Position[]` | 查询挖矿仓位；超出总数返回空数组 |
| `earningsStatus(uint256 positionId)` | 仓位 ID | `EarningsStatus` | 查询已产出、已释放、未释放和已消费收益 |
| `assessmentStatus(address account)` | 用户地址 | `TradingRouter.AssessmentStatus` | 查询交易考核累计买入、卖出、要求、缺口和资格 |

### 常用业务只读接口

- `CardManager.previewBuyMiningCard(cardType,method)`：返回 `obAmount, usdtAmount, operatorReward`，用于购买前展示和设置 `maxOb`。
- `CardManager.miningFaceValue(cardType)`、`miningMintFee(cardType)`、`miningDailyRate(cardType)`、`miningSellLimit(cardType)`：读取卡牌参数。
- `CardManager.nodeFaceValue(nodeType)`、`nodeSupplyStatus(nodeType)`：读取节点面值、已铸造数量、上限和剩余数量。
- `MiningSystem.getPosition(positionId)`、`positionConsumedTotal(positionId)`、`workingSellLimitUsdt(account)`：读取仓位和卖出额度。
- `TradingRouter.previewSellOb(account,obAmount)`：返回卖出模式、现货折算毛额、手续费、预计到账、剩余额度、考核资格。
- `TradingRouter.remainingObSellAllowance(account)`：读取累计可卖 OB 额度。豁免地址返回最大 `uint256`。
- `TradingModeController.getTradingModeStatus()`：读取当前资金池/Pair 模式、切换原因、流量窗口和恢复条件。
- `PriceOracle.quoteObToUsdt(amount)` / `quoteUsdtToOb(amount)`：读取含池深度报价；`quoteObToUsdtSpot` / `quoteUsdtToObSpot`：读取现货报价。
- `ReferralRegistry.isRegistered(account)`、`inviterOf(account)`、`getDirectReferrals(account,offset,limit)`、`getUplines(account,maxDepth)`：读取邀请关系。
- NFT 合约的 `ownerOf(tokenId)`、`tokenCardTypes(tokenId)`、`tokenURI(tokenId)`：读取卡牌归属、类型和元数据。

## 用户写接口（通过 Gateway）

| Gateway 方法 | 参数 | 前置授权/说明 |
|---|---|---|
| `register(address inviter)` | 邀请人地址 | 首次注册；邀请人必须已注册或为 root |
| `buyMiningCard(cardType,method,maxOb)` | 卡牌类型、支付方式、OB 最大扣款 | 先授权 USDT；50/130 不可购买；`maxOb` 用于防止报价滑点 |
| `activateMiningCard(tokenId,stablecoin)` | NFT ID、USDT 地址 | 先授权 USDT；必须已注册；低档卡按顺序激活 |
| `payMintFee(positionId,stablecoin)` | 仓位 ID、USDT 地址 | 续费每 30 天一次；先授权 USDT；创世仓位费用为 0 |
| `withdrawReleased(positionId)` | 仓位 ID | 只提取按释放周期已释放部分，手续费为 0 |
| `withdrawImmediate(positionId)` | 仓位 ID | 提取当前可产出部分；普通地址按 15% 即时提现费，豁免地址为 0 |
| `composeMiningCard(positionId,cardType,maxWalletOb)` | 仓位、目标卡、钱包 OB 上限 | 使用收益和钱包 OB 合成；目标卡必须可合成 |
| `stakeOrganizationCard(tokenId)` | 组织卡 ID | NFT 必须属于调用者；质押后可获得组织奖励 |
| `claimOrganizationReward()` | 无 | 领取组织 USDT 奖励 |
| `stakeNodeCard(tokenId)` | 节点卡 ID | NFT 必须属于调用者；质押后永久锁定 |
| `claimNodeReward()` | 无 | 领取节点 OB/USDT 奖励 |
| `claimDynamicReward()` | 无 | 领取动态 OB/USDT 奖励 |
| `claimOperatorReward()` | 无 | Operator 领取累计的购卡 USDT 奖励 |
| `buyAssessmentToken(usdtAmount,minimumReceived,deadline)` | USDT 数量、最少收到的考核代币数量、Unix 截止时间 | 已配置考核代币时使用；先向 `TradingRouter` 授权 USDT；低于最小到账量或过期会回退 |
| `sellAssessmentToken(tokenAmount,minimumReceived,deadline)` | 考核代币数量、最少收到的 USDT 数量、Unix 截止时间 | 已配置考核代币时使用；先向 `TradingRouter` 授权考核代币；低于最小到账量或过期会回退 |
| `sellOb(obAmount)` | OB 数量 | 先授权 OB；普通地址需满足考核、累计可卖额度、24 小时额度和资格队列同步 |
| `refreshMyTeamLevel()` | 无 | 刷新调用者团队等级 |

卖出 OB 时默认 90% OB 销毁、10%转入 `OB_SALE_RECIPIENT`；手续费最高 40%。卖出额度按工作卡额度之和建立滚动 24 小时窗口。豁免地址跳过考核、卖出额度和提现限制。

### 考核代币交易保护参数

考核代币交易由 `TradingRouter` 直接调用 PancakeSwap Router。Gateway 接收的 `minimumReceived` 会原样传递给 `TradingRouter`，并最终作为 PancakeSwap 的 `amountOutMin`：

- 买入时，`usdtAmount` 使用 USDT 最小单位，`minimumReceived` 使用考核代币最小单位。
- 卖出时，`tokenAmount` 使用考核代币最小单位，`minimumReceived` 使用 USDT 最小单位。
- `deadline` 是 Unix 秒级时间戳。执行时 `block.timestamp > deadline` 会回退；调用方应使用较短有效期，例如当前时间后 5 至 10 分钟。
- PancakeSwap 交换完成后，`TradingRouter` 还会根据用户余额增量再次校验实际到账量；实际到账低于 `minimumReceived` 时整笔交易回退，考核累计数据不会增加。
- 当前接口允许 `minimumReceived` 为 `0`。传 `0` 表示调用方不设置有效的最低到账保护，此时合约只要求实际到账量不为零。正式调用应根据 PancakeSwap 报价和用户选择的滑点比例计算非零下限。

例如，PancakeSwap 预计 `100 USDT` 可买到 `50` 个考核代币，用户允许最大 2% 滑点，则应将 `minimumReceived` 设置为 `49` 个考核代币对应的最小单位，并设置短时 `deadline`。

## Keeper/任何地址可调用

以下方法不要求 Operator 身份，但由前端或定时任务按返回错误处理：

- `syncExpiredEligibility()`：清理到期团队资格队列。
- `executeDailyLiquidity()`：执行每日流动性操作；独立 24 小时窗口、池/Pair 余额条件和滑点条件必须满足。
- `executeDailyBuyback()`：Pair 模式下执行每日回购；不满足 Pair 模式或窗口条件会回退。
- `checkAndSwitchMode()`：根据流量、余额和价格条件检查交易模式切换。

## Operator 操作接口

Operator 地址由 Owner 配置。Gateway 不提供任意 calldata 转发；用户侧只使用上表中的强类型入口，管理操作直接调用对应业务合约。

### 卡牌与奖励

- `CardManager.operatorMintMining(recipient,cardType)` / `operatorMintMiningBatch(...)`：铸造矿机卡，包括仅 Operator 可铸造的 U50/U130。
- `CardManager.operatorMintOrganization(recipient,cardType)` / `operatorMintOrganizationBatch(...)`：铸造组织卡。
- `CardManager.operatorMintNode(recipient,nodeType)` / `operatorMintNodeBatch(...)`：铸造节点卡并受节点供应上限约束。
- `ObV2Gateway.claimOperatorReward()`：通过强类型 Gateway 入口提取当前调用地址累计的 100% USDT 购买奖励。

### 业务参数

- `MiningSystem.setReleaseDays(days)`：设置新的整数释放天数；变更只影响之后产生的 OB，历史收益保留产生时的释放周期。
- `ReferralRegistry.setReferralDepth(depth)`：设置邀请遍历深度，范围 1-100。
- `TradingRouter.configureAssessment(token,dailyRequirementUsdt)`：设置考核代币合约和每日 USDT 考核额；代币为零地址且额度为 0 表示关闭考核。资格要求为累计总交易额达标，且累计买入额必须严格超过要求的 50%。
- `TradingRouter.setNewUserProtectionDays(days)`：设置新用户保护期。
- `TeamPerformance.setHoldingRequirement(level,usdtAmount)`：设置 V2-V7 等级的 OB 持仓要求；传 0 表示关闭该等级持仓要求。
- `NodeRewardPool.setNetworkRewardBps(nodeType,bps)`：调整节点网络奖励比例，不能超过合约上限。
- `InteractionPool.setSwitchMultipliers(poolToPair,recovery,pairOutflow)` 或三个单项 setter：调整交易模式切换倍数。
- `TradingModeController.setFlowSwitchThresholds(dailyOutflowBps,sevenDayNetOutflowBps)`：调整每日/七日资金流切换阈值，单位为基点，最大 10,000。
- `TradingModeController.setPriceRecoveryThresholds(priceRecoveryBps,priceDropRecoveryBps)`：调整 Pair 模式恢复所需的价格阈值，单位为基点，最大 10,000。

### 运营资金与模式

- `InteractionPool.withdrawToken(token,recipient,amount)`：提取交互池资产，仅用于明确的 Operator 资金运营。
- `TradingModeController.checkAndSwitchMode()`：可由 Operator 控制台或 Keeper 触发检查。
- `Ob.burnPairBalance()`：任意地址每 24 小时触发一次 Pair 余额 0.5% OB 销毁。

## Owner 管理接口

Owner 负责一次性初始化和高权限变更：`transferOwnership`、UUPS `upgradeToAndCall`、各合约依赖配置、Business authorization、手续费钱包、交易 Pair/Router、NFT transfer whitelist、OB sale recipient 和提现豁免地址。部署脚本会在交付前完成一次性配置；变更后必须重新读取关键状态并记录交易哈希。

## 事件监听

前端至少监听：`ReferralRegistered`、`MiningCardPurchased`、`PositionActivated`、`MintFeePaid`、`EarningsConsumed`、`PositionExited`、`CardComposed`、`OrganizationCardStaked`、`OrganizationRewardClaimed`、`NodeCardStaked`、`NodeRewardClaimed`、`RewardClaimed`、`AssessmentTraded`、`ObSold`、`SellWindowConsumed`、`TradingModeChanged`、`LiquidityAdded`、`DailyBuybackExecuted`。事件是增量更新来源，页面刷新时仍应调用只读接口校正状态。

## 错误处理

前端不要把所有 revert 统一显示为“失败”。常见错误包括：`PaymentExceedsMaximum`（报价超过用户上限）、`ReferralRequired`（未绑定邀请关系）、`LowerTierActivationForbidden`（低档卡顺序错误）、`TransactionExpired(deadline)`（考核交易超过截止时间）、`InsufficientOutput(received,minimum)`（考核交易实际到账低于最低要求）、`AssessmentQualificationInsufficient`（交易考核不足）、`ObSellAllowanceExceeded`（累计产出可卖额度不足）、`DailySellLimitExceeded`（滚动 24 小时额度不足）、`EligibilityQueueUnsynchronized`（需要先同步资格队列）、`KeeperTooEarly`（运营窗口尚未到期）和 `NothingToClaim`（无可领取余额）。

## 部署与安全检查

使用 `script/DeployBsc.s.sol:DeployBsc` 部署，并以 `.env.example` 为变量模板。脚本强制校验 Chain ID `56`、BSC USDT 18 位精度、PancakeSwap Router/Factory、USDT/WBNB 参考交易对、所有角色地址和三组创世 EOA；部署完成后会硬断言关键代理、权限、minter、Gateway target、交互池依赖和创世仓位均已初始化。

`PriceOracle` 和 `UserDashboard` 与其余可升级业务模块一样通过 UUPS `ERC1967Proxy` 部署。前端、运维脚本和权限操作必须使用部署日志中的 `*_PROXY_ADDRESS`；对应的 `*_IMPLEMENTATION_ADDRESS` 仅用于源码验证、代理实现核对和后续升级管理。OB、三个 NFT 与 OB/USDT Pair 仍为直接部署地址。

部署脚本会显式将 `OB_INITIAL_RECIPIENT`、InteractionPool 和 TradingRouter 加入 OB Pair 交易白名单，并验证 Operator、Root Referral、Foundation、Insurance 与 Sale Recipient 均已写入对应 Proxy 状态。未在白名单中的普通地址不能直接与 OB/USDT Pair 转账。

## 部署结果
| 合约 | Proxy 地址 | Implementation 地址 |
|---|---|---|
| OB Gateway | `0x8e7377601343A2a6cfFDA444682F61FE794341C1` | `0x329C6A98dadffF7D555b060Bff865c645f93311d` |
| Interaction Pool | `0x0886f69A90E37DF485548417a5617f4c4b850cbB` | `0xB1f5FdC677B0E598D938e9eD96A9Feaff2d6EE7a` |
| Referral Registry | `0xb157DF2162b3e0727baA860068A9A06Ac7B84ae2` | `0x94dd18eB91FA36ee81D278d7AeAbF0e791169024` |
| Card Manager | `0x0661B9388d559730D65f39A4E0C64B774ca618f2` | `0x22eA59eFeDb03f323FD3d3362e73BD4937c039Fe` |
| Reward Distributor | `0x02e1b131AAe4Fc3fa27213Ed06c7cE9a773Ff519` | `0x5f477b6FB54187A8cCBFA554dbD7988FAe992300` |
| Node Reward Pool | `0x8521771240262b1b078D59a7E0AaE6Db05802160` | `0xd493150cb4DC7a7ca53c7AC6A027F42c13889aE0` |
| Organization Benefit | `0x26c8cd9fD301DD33487096608c2e1605d3Ee7bf6` | `0x99329eb9b0B12f02478299C419D4f4fD7496518f` |
| Team Performance | `0x26fD88cd0e54058632a625682c26ea8A8a1EeE02` | `0x8e1AC6242750Dab7734604216EA0439bdB951B0D` |
| Team Eligibility Manager | `0xc4A477d173414680ECDC5ce1C7d3092C9773A4e2` | `0xC361d87733163389bdBABe415d5F5eAD696A5E05` |
| Mining Earnings Ledger | `0x90554fc1DcFdc6D934E2241F92F9dBD2a1D3eB3C` | `0x398C1ec4ff9De1B225425795D1bBD4AD881866de` |
| Mining Earnings Settlement | `0xB52ea2257dCD1948C0aCd9aC81877eFE301BeeE3` | `0xeec970E4797F1a670bd32dC2dAa242Cb4019348A` |
| Mining System | `0x6E6f02982A1850fd3A86Fb04F9F475086B1757b1` | `0x6Dbd42866a3c6a6206037705eB2b4870f45D5Cf9` |
| Trading Mode Controller | `0xC1999599f7373A138b1F12F76e442Ce398d22cC8` | `0xD8259ABC45B07f7D195dFf6A0eaE358D1F0AB7EE` |
| Trading Router | `0xf432661823bA7d80ce2d3406666C1b221c2D4968` | `0x44D8302cC0613c258271f54D879E010D75C97D20` |
| Card Composer | `0x649401AECE3e547b7A4e0FfdE9D9dE97Ad9677D8` | `0xa0baffff466de4e26492b9F2772C3faf4Ef9BCc1` |
| Price Oracle | `0x995c135864a9ff42A52bD58deeA91a6d5d09b5b4` | `0x6C79a30C6a62BeE691fcd926008Bea20cB7c54f5` |
| User Dashboard | `0xd30A57B666813004634BE120735C567B85C31f0F` | `0x4C136ac1988eBb6E5D234b9F2D907f9E1c41BbB2` |

### 资产合约
| 合约 | 地址 |
|---|---|
| OB Token | `0x1237679550FE7AD121690136fC7793545BF2f5D1` |
| OB/USDT Pair | `0xeecD9527A2c34ef03e79416733408D2108386121` |
| Mining Card | `0xDbf3669B96Af981E06Ce799F15055D43219BF311` |
| Organization Card | `0x070FAE43b74A68f0AA9E532c55d0c08Bbc98322C` |
| Node Card | `0x765097df6962f259dAbAD8716a8C3aE4700025BD` |
