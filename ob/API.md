# OB Protocol API

本文档面向前端、钱包和 Operator。正式合约部署在 BSC 主网，链 ID 为 `56`；所有金额均使用代币最小单位传入，USDT 与 OB 均为 `18` 位小数。部署地址从部署脚本输出或部署后的环境文件读取，不要写死在前端代码中。

## 调用约定

- 普通用户的写操作统一调用 `OB_GATEWAY_ADDRESS`（`ObV2Gateway`）。Gateway 会把用户地址附加到内部调用末尾，业务合约通过 `trustedGateway` 识别真实用户。
- 写入 ERC20 前，先对实际扣款合约完成 `approve`。购买卡牌需要给 `CardManager` 授权 USDT/OB；激活和续费需要给 `MiningSystem` 授权 USDT；提现、领取奖励不需要用户授权。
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
| `buyAssessmentToken(usdtAmount)` | USDT 数量 | 已配置考核代币时使用；先授权 USDT |
| `sellAssessmentToken(tokenAmount)` | 考核代币数量 | 已配置考核代币时使用；先授权考核代币 |
| `sellOb(obAmount)` | OB 数量 | 先授权 OB；普通地址需满足考核、累计可卖额度、24 小时额度和资格队列同步 |
| `refreshMyTeamLevel()` | 无 | 刷新调用者团队等级 |

卖出 OB 时默认 90% OB 销毁、10%转入 `OB_SALE_RECIPIENT`；手续费最高 40%。卖出额度按工作卡额度之和建立滚动 24 小时窗口。豁免地址跳过考核、卖出额度和提现限制。

## Keeper/任何地址可调用

以下方法不要求 Operator 身份，但由前端或定时任务按返回错误处理：

- `syncExpiredEligibility()`：清理到期团队资格队列。
- `executeDailyLiquidity()`：执行每日流动性操作；独立 24 小时窗口、池/Pair 余额条件和滑点条件必须满足。
- `executeDailyBuyback()`：Pair 模式下执行每日回购；不满足 Pair 模式或窗口条件会回退。
- `checkAndSwitchMode()`：根据流量、余额和价格条件检查交易模式切换。

## Operator 操作接口

Operator 地址由 Owner 配置，前端 Operator 控制台应直接调用对应合约（也可使用 Gateway 的允许目标转发，但管理页面建议显示实际目标合约）。

### 卡牌与奖励

- `CardManager.operatorMintMining(recipient,cardType)` / `operatorMintMiningBatch(...)`：铸造矿机卡，包括仅 Operator 可铸造的 U50/U130。
- `CardManager.operatorMintOrganization(recipient,cardType)` / `operatorMintOrganizationBatch(...)`：铸造组织卡。
- `CardManager.operatorMintNode(recipient,nodeType)` / `operatorMintNodeBatch(...)`：铸造节点卡并受节点供应上限约束。
- `CardManager.claimOperatorReward()`：提取当前调用地址累计的 100% USDT 购买奖励。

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

Owner 负责一次性初始化和高权限变更：`transferOwnership`、UUPS `upgradeToAndCall`、各合约依赖配置、Business authorization、手续费钱包、交易 Pair/Router、NFT transfer whitelist、OB sale recipient、提现豁免地址和 Gateway target。部署脚本会在交付前完成一次性配置；变更后必须重新读取关键状态并记录交易哈希。

## 事件监听

前端至少监听：`ReferralRegistered`、`MiningCardPurchased`、`PositionActivated`、`MintFeePaid`、`EarningsConsumed`、`PositionExited`、`CardComposed`、`OrganizationCardStaked`、`OrganizationRewardClaimed`、`NodeCardStaked`、`NodeRewardClaimed`、`RewardClaimed`、`AssessmentTraded`、`ObSold`、`SellWindowConsumed`、`TradingModeChanged`、`LiquidityAdded`、`DailyBuybackExecuted`。事件是增量更新来源，页面刷新时仍应调用只读接口校正状态。

## 错误处理

前端不要把所有 revert 统一显示为“失败”。常见错误包括：`PaymentExceedsMaximum`（报价超过用户上限）、`ReferralRequired`（未绑定邀请关系）、`LowerTierActivationForbidden`（低档卡顺序错误）、`AssessmentQualificationInsufficient`（交易考核不足）、`ObSellAllowanceExceeded`（累计产出可卖额度不足）、`DailySellLimitExceeded`（滚动 24 小时额度不足）、`EligibilityQueueUnsynchronized`（需要先同步资格队列）、`KeeperTooEarly`（运营窗口尚未到期）和 `NothingToClaim`（无可领取余额）。

## 部署与安全检查

使用 `script/DeployBsc.s.sol:DeployBsc` 部署，并以 `.env.example` 为变量模板。脚本强制校验 Chain ID `56`、BSC USDT 18 位精度、PancakeSwap Router/Factory、USDT/WBNB 参考交易对、所有角色地址和三组创世 EOA；部署完成后会硬断言关键代理、权限、minter、Gateway target、交互池依赖和创世仓位均已初始化。

`PriceOracle` 和 `UserDashboard` 与其余可升级业务模块一样通过 UUPS `ERC1967Proxy` 部署。前端、运维脚本和权限操作必须使用部署日志中的 `*_PROXY_ADDRESS`；对应的 `*_IMPLEMENTATION_ADDRESS` 仅用于源码验证、代理实现核对和后续升级管理。OB、三个 NFT 与 OB/USDT Pair 仍为直接部署地址。


| 合约 | Proxy 地址（业务使用） | Implementation 地址 |
|---|---|---|
| ObV2Gateway | `0x08dC93F7c7bcC0801a357b693E3fFC2008FC65cA` | `0x5879C23e8537Ac78787a9B9B26a8C023Ca58EC8E` |
| InteractionPool | `0x75dbFb9b26b67c290C985b00F2A16CF55045dC13` | `0x8Af631bBC5E5cA22e58207adBBB059008E4Ba3ce` |
| ReferralRegistry | `0x7DD7c427fe82B124A5A6d2406Fd5C540334dec95` | `0x7B3Bf2D631fCD24e3FF8c5230992D408FB7B1660` |
| CardManager | `0xC4cA32bE85fA64AAe1F9A1732bF194949f185237` | `0x8454e9d31BbBCA1B896be74933aC07E8dADECdCF` |
| RewardDistributor | `0x3Fe92806676e0926D875adFA782a5AE5EFC28518` | `0xc6558481d0FD27d860d79c9b4aCE05A0285D81f2` |
| NodeRewardPool | `0x8469711CDca709b18aD7B682E5246dd16E12fd1B` | `0x0033a96F73496B245d8d58eC940C94d78c348b18` |
| OrganizationBenefit | `0x3f3e81082fcc75A8753a50A4C2a7Bb8045B93FC1` | `0x04f9F76f393E1a6b80762201ACD612b205295E86` |
| TeamPerformance | `0xf9c6E9AF82596cC1762E3e91b6aD34135DfAeE38` | `0xC989fE6FeA84d3A9F94eC2D7a74a8d05771dD2e4` |
| TeamEligibilityManager | `0x91F29Ee1C6F1555e12d58523a8cF17Db796D0c4e` | `0x12384dE3176f95DF1D880C6Fe974841c61219fBB` |
| MiningEarningsLedger | `0xc3Ba7421CB888a2d96F8eb1436784BA9E7BD79B4` | `0xf0eA807dAC3E7302D73b27ef433344aE534eb88e` |
| MiningEarningsSettlement | `0x2eFA1f8768D2A7d4D98C69Ea0F19525a59B3B690` | `0x358Ab90d570340D8917516C23D7ed2BC2Ac1e668` |
| MiningSystem | `0xc5eFfA879604810A146E5bFA123a01Cc22a261d7` | `0xF260B2499D06D6e8963B804EBE3D4EA3F6C73f43` |
| TradingModeController | `0x06C7EB424Fbab5DB3221e6AE695aCbC1B1D61cc7` | `0x54bF91Bf365E760DA670a7639a4e16C75D5B4081` |
| TradingRouter | `0x50D3954147851175E2BDAbCDe2F9fD8d3C98B996` | `0x9ABaCfb94243fcf6f040405054FF8d2F0663F88b` |
| CardComposer | `0x216B953d2915d69BB8290E5cc4A6Cd88B7852a1c` | `0x666dEcFF638a922D945a7AFD03F2Ed142b3b52aC` |
| PriceOracle | `0x7133E2437D9a50bF63e84191c512140d734f7d34` | `0x9fFcD7f37F4D481A499BaBD2EF5c266290b86988` |
| UserDashboard | `0xEa12cdFbCe76c0580019DDf281718Aa82AC1dE67` | `0xD8D74e9e19Ebc03aAd948d0716F0FC856baB7127` |


| 合约 | 地址 |
|---|---|
| OB Token | `0x6317415af9ed3dB9EC24a1d79ae210a8fa50fC49` |
| OB/USDT Pair | `0x2D320d491555E8d4f205bC7ae7FC824eB7d01d1e` |
| MiningCard | `0xF0cA9d9062a36c974Af9556c4ba086927b3E4734` |
| OrganizationCard | `0x0B22E44A62b8C3D7eFCD2014e2474F00D93B10ee` |
| NodeCard | `0x7465202Cb6B705414A0FFF62838218e14B1D0c18` |


## 前端主要入口
| 用途 | 地址 |
|---|---|
| 聚合查询 UserDashboard | `0xEa12cdFbCe76c0580019DDf281718Aa82AC1dE67` |
| 网关 ObV2Gateway | `0x08dC93F7c7bcC0801a357b693E3fFC2008FC65cA` |
| 交易 TradingRouter | `0x50D3954147851175E2BDAbCDe2F9fD8d3C98B996` |
| 挖矿 MiningSystem | `0xc5eFfA879604810A146E5bFA123a01Cc22a261d7` |
| 价格 PriceOracle | `0x7133E2437D9a50bF63e84191c512140d734f7d34` |
| OB Token | `0x6317415af9ed3dB9EC24a1d79ae210a8fa50fC49` |
| OB/USDT Pair | `0x2D320d491555E8d4f205bC7ae7FC824eB7d01d1e` |