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

卡牌铸币费（每 30 天）依次为：`U50=(10,3)`、`U100=(20,5)`、`U130=(30,5)`、`U300=(60,10)`、`U1000=(200,30)`、`U3000=(300,50)`、`U10000=(700,100)`；元组单位为 `(InteractionPool USDT, Foundation USDT)`。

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
| `earningsStatus(uint256 positionId)` | 仓位 ID | `EarningsStatus` | 查询已产出、已释放、当前可提现和已消费收益；不返回立即提现额度 |
| `nodePositions(address account,uint256 offset,uint256 limit)` | 地址、分页偏移、数量（1-100） | `NodePositionDetail[]` | 查询 NodeCard 的 Token ID、类型、质押时间和所属聚合代次 |
| `nodeRewardStatuses(address account)` | 用户地址 | `NodeRewardStatus[4]` | 查询四种 NodeType 当前聚合代次、有效份额、收益、上限和同步出局条件 |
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
| `activateMiningCard(tokenId,stablecoin)` | NFT ID、USDT 地址 | 先授权 USDT；必须已注册；U300 及以下只能由小到大且各一次，激活 U1000 及以上后不得再激活 U300 及以下 |
| `payMintFee(positionId,stablecoin)` | 仓位 ID、USDT 地址 | 续费每 30 天一次；先授权 USDT；创世仓位费用为 0 |
| `withdrawReleased(positionId)` | 仓位 ID | 只提取按释放周期已释放部分，手续费为 0 |
| `stakeOrganizationCard(tokenId)` | 组织卡 ID | NFT 必须属于调用者；质押后可获得组织奖励 |
| `claimOrganizationReward()` | 无 | 领取组织 USDT 奖励 |
| `stakeNodeCard(tokenId)` | 节点卡 ID | NFT 必须属于调用者；质押后永久锁定 |
| `claimNodeReward()` | 无 | 领取节点 OB/USDT 奖励；领取时自动结算四种 NodeType，达到上限的聚合节点组会同步出局并移除有效份额 |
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
- `NodeRewardPool.syncNodeGroup(account,nodeType)`：可选的 Keeper 维护方法，用于同步长期未领取但已达到上限的聚合节点组。用户调用 `claimNodeReward()` 时会自动执行相同检查，前端不应提供或要求用户手动同步。该方法不会领取、转移或清空用户的待领取奖励。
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

- `MiningSystem.setReleaseDays(days)`：设置新的全局整数释放天数。已经释放的收益保持不变；全部尚未释放收益从修改时刻开始按新周期重新线性释放；之后新增收益同样使用当前周期。
- `ReferralRegistry.setReferralDepth(depth)`：设置邀请遍历深度，范围 1-100。
- `TradingRouter.configureAssessment(token,dailyRequirementUsdt)`：设置考核代币合约和每日 USDT 考核额；代币为零地址且额度为 0 表示关闭考核。资格要求为累计总交易额达标，且累计买入额必须严格超过要求的 50%。
- `TradingRouter.setNewUserProtectionDays(days)`：设置新用户保护期。
- `TeamPerformance.setHoldingRequirement(level,usdtAmount)`：设置 V2-V7 等级的 OB 持仓要求；传 0 表示关闭该等级持仓要求。
- `TeamPerformance.setOperatorLevelFloor(account,level)`：为至少真实激活过一张矿机卡的用户设置 V0-V7 团队等级下限。有效等级取业绩计算等级与该下限的较高值；`level=0` 清除下限。非 Operator、用户未参与质押或等级大于 7 时交易回滚。
- `NodeRewardPool.setNetworkRewardBps(nodeType,bps)`：调整节点网络奖励比例，不能超过合约上限。
- `NodeRewardPool.aggregateStatus(account,nodeType)`：查询当前代次、有效份额、聚合毛收益、聚合上限、待领取奖励和是否已达到同步出局条件。
- `NodeRewardPool.groupExit(account,nodeType,generation)`：查询历史代次的出局时间、份额和最终聚合收益。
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
| OB Gateway | `0x51aFDA34535EFbe290942CBb049113519Deba267` | `0x08573C7F23af5CC92CA9B5BE845e399D106D8026` |
| Interaction Pool | `0x47CD36eEe13352c13A08bb3cFc7EFB4A42541415` | `0x15E7ED2AFd868Cd74cF9AFa215C21878Fd69a598` |
| Referral Registry | `0x687D20F2c7cD3C50C05aa390Db6F3D379F288Dfa` | `0x6bD73f7FE8EeA5a66E8667bADd1318a7e0e6a02A` |
| Card Manager | `0x0cB923Ff3e1bcD27b7E120E66c4422564A677a2A` | `0x5278A714d56d1674b62dB0bEc650404d94A2a982` |
| Reward Distributor | `0x56f93027F1E4a834841eDBcD5AF66D42389D0601` | `0x65396e8cDe4686a8fD4F16E7426F391D8c9dB6F2` |
| Node Reward Pool | `0xAb2ac3B3F709E741d3e7ABF43Bf9f50AAc25208A` | `0x98fF85E2cacEe7Bca80bDE8F9BC3455dfB3adD04` |
| Organization Benefit | `0xf483D673Ad9a7eaACDc2CC45aE5c58162c95968e` | `0xEb2FF59EDdA81bd3AC748863dcb4202CEa2A045e` |
| Team Performance | `0xc6E4556C85847F6EB5215B34367f556bFc962d55` | `0xf526aa853Ba6B8008F50e8Cd3EC5a2F7987B21B3` |
| Team Eligibility Manager | `0xfE4a2d497DCE1e59fBc6d53d210C979dc95883ca` | `0xD464038d543d17B99c6c7C42676bc700275a1488` |
| Mining Earnings Ledger | `0xe47a18A88f592C3d4D95723aDe79F3F4c77996b9` | `0x6482D7F8f0499E512E12E84dfd4e718Fb0Faa73F` |
| Mining Earnings Settlement | `0xF041C4a31a0d7593f30be12d19D3bBB2a4d1bb62` | `0xc8F816564b3E689B0EC590838122Dd13E2002559` |
| Mining System | `0x775f7f96B17AA24D3A35301fbaf8EFE26A28Dfd3` | `0x57abAe9575Bb890B0683503fE64C929511614c13` |
| Trading Mode Controller | `0xB76b56BD730cbaC1E5D9e896285AC84D0fC95870` | `0xd150a39e7dE3Bf2699B9b6Fd3A1Ab48DadBE1C35` |
| Trading Router | `0xCe2E5BF9147Ef6475e8d99682E535BbA8122F9dD` | `0x58E5CCb498C9179aE04Bd9368382B2ee6678175e` |
| Price Oracle | `0xAa327E9a66e6FF0aAaeeef9867E0E96CF861F4f1` | `0x96E24B2f09BE9Ec8A8FFf00679f4c22261AB8B7B` |
| User Dashboard | `0x2DC5b781B404d8De9ceB9Bf48D6F18700e8DA6d3` | `0x03A2101F42b3b94B4C611Aa161b2dD98C03cC367` |


### 非代理合约列表
| 合约 | 地址 |
|---|---|
| OB Token | `0x805CFE426381BCFfed83415C0c064A99Df9E6cAD` |
| OB/USDT Pair | `0x9DAeA5DE2000aB6C9649C7fb4Ea150F9359A692E` |
| Mining Card | `0x594fcc72233E84B76c1a21a7A465400A24827855` |
| Organization Card | `0x088acA843E6B6C5f394864b54ECeaB0FCc7950E5` |
| Node Card | `0xe3714621F24FB7823f9d96FbDfD518B199210AE5` |
