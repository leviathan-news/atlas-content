Perpetual futures — contracts that let traders take leveraged long or short positions on an asset without an expiry date — have become the dominant trading instrument in crypto. They now extend into real-world assets, pre-IPO equity and AI-driven automation. The category is no longer merely a leveraged wrapper around Bitcoin: it is becoming an always-on distribution system for synthetic exposure.

## What a Perpetual Contract Actually Is

A perpetual future, commonly shortened to “perp,” is a derivative that tracks an underlying asset’s price through a mechanism called the **funding rate**. Unlike traditional futures, which settle on a fixed date, perps never expire. Instead, a periodic payment — positive or negative — flows between long and short holders to keep the contract price anchored to the spot market. When longs dominate, longs pay shorts; when shorts dominate, shorts pay longs.

The core appeal is leverage without the administrative overhead of rolling contracts every quarter. A trader can open a 10x leveraged BTC position and hold it indefinitely, paying or collecting funding along the way. That convenience comes with a corresponding cost: a sufficiently adverse price move against an undercollateralized position results in liquidation.

Most perps are **inverse**, meaning they are collateralized in the base asset, or **linear**, meaning they are collateralized in a stablecoin such as USDC or USDT. The linear, stablecoin-margined structure has become standard on both centralized and onchain venues because it simplifies profit-and-loss accounting in fiat terms. Inverse contracts retain crypto exposure in the collateral itself, while linear contracts make the account easier to read; the trade-off is that stablecoin collateral introduces its own issuer and depegging risks.

A perp is therefore best understood not as a conventional future with the expiry removed, but as a continuously refinanced position. Funding replaces the quarterly roll, liquidation replaces the lender’s margin call, and an oracle or index supplies the reference price against which solvency is measured.

## The Infrastructure: Centralized vs. Onchain

For most of crypto’s history, perps were a centralized-exchange product. Binance, OKX and Bybit built enormous books — handling trillions in annual notional — through traditional order-matching engines with custodial collateral. Their advantage was familiar: deep liquidity, fast execution and a single account containing collateral, orders and risk controls. The cost was equally familiar: users had to trust the venue to hold assets, calculate positions correctly and remain solvent.

The decentralized alternative emerged gradually. Early AMM-based perpetual protocols suffered from oracle manipulation and thin liquidity. The architecture that changed the competitive landscape was the **onchain order book**: a matching engine paired with transparent, verifiable settlement and non-custodial collateral.

**Hyperliquid** crystallized this model. Operating on its own purpose-built L1, Hyperliquid runs a central limit order book where trades, funding payments and liquidations settle onchain without a centralized-exchange intermediary. By May 2026, Hyperliquid’s perps volume had reached a record **6.63% of total global CEX perpetual-futures volume and 14.4% relative to Binance** — both all-time highs, driven largely by the HIP-3 framework for permissionless market creation. That growth was notable enough that the NYSE’s parent company, ICE, publicly stated it was “learning from” Hyperliquid rather than dismissing it.

The important reclassification is that an onchain perp venue is not simply a decentralized copy of a crypto exchange. Once outside developers can create markets and wallets can embed execution, the venue begins to resemble financial infrastructure: the core system supplies matching, margin and settlement, while other products own the customer relationship.

Hyperliquid’s reach has also expanded through integrations. Infinex, for example, added spot markets — starting with the HYPE/USDC pair, which logged $138 million in early volume — directly inside its Hyperliquid-connected perps interface. That blurs the line between spot and derivatives trading within a single interface. The benefit is a smoother trading workflow; the cost is that users may move between products with materially different liquidation and settlement risks without experiencing much visual friction.

## Who Is Trading and How

The perps user base has broadened beyond professional arbitrageurs and crypto-native funds. Several structural changes are pushing the instrument toward a wider audience.

**Simplified onboarding.** PancakeSwap’s perps product introduced a “Simple Mode” and launched a “Try Perps on Us” promotion covering first losses — an explicit effort to lower the psychological barrier for retail traders unfamiliar with funding rates or liquidation mechanics. AI-powered copilots on the same platform further reduce the learning curve. Simpler interfaces can make position entry easier, but they cannot simplify the underlying leverage: a friendly screen still routes the user into a product whose losses can accelerate sharply.

**Autonomous trading.** The Virtuals protocol integration with Hyperliquid allows large-language models — Claude, ChatGPT and Codex — to execute perps trades programmatically through HIP-3 markets via its EconomyOS infrastructure. This turns perp markets into an execution layer for AI agents rather than a screen requiring continuous human attention. Automation can respond faster and operate continuously, while also multiplying the consequences of a flawed instruction, risk limit or market signal.

**Retail incentive design.** Venues such as Rocket Perps, built on the DeFi App, route a share of trading revenue into token buybacks and structure products so traders earn rewards even on losing trades. That reframes perpetual trading as a yield-generating activity rather than a visibly zero-sum bet. The useful test is to separate trading performance from incentives: if the position loses money before rewards, the rewards are a subsidy, not evidence that the strategy worked.

Distribution is becoming as important as the matching engine. A venue may provide liquidity and settlement while wallets, aggregators and multi-market terminals determine which contract the trader sees. That resembles online retail more than a traditional exchange floor: infrastructure controls fulfillment, but the storefront controls attention.

## Expanding Asset Classes

The most significant structural shift in the perps market is its expansion beyond crypto-native assets.

**Real-world asset perps.** Coinbase, which became the first US exchange permitted to offer global crypto perps trading, pushed into non-crypto underlyings. Within two months of launching stock and metals perps, the platform crossed **$1.5 billion in trading volume** across more than 20 real-world-asset contracts covering equities, commodities and indices. Those products settle around the clock rather than only during the roughly 30% of each week when traditional markets are open. [The Block’s reporting on Coinbase’s US stock-perpetual listings](https://www.theblock.co/news/business/2026-12-15-coinbase-stock-perps-the-us-57-listings-jpmorgan-visa-tesla-455631) offers an observable test of how far that catalog expansion has progressed.

OKX expanded its X-Perps offering in Europe to include Magnificent Seven technology stocks alongside gold and oil. DecibelTrade, built on Aptos, added perps on SPY, QQQ and the Korean index EWY with around-the-clock onchain execution.

This is not the same thing as putting the underlying securities onchain. It is synthetic exposure: traders gain price sensitivity without receiving the stock, commodity or shareholder rights. The design expands access and trading hours, but it also introduces basis risk whenever the perpetual market must infer a fair price while the primary market is closed.

**Pre-IPO and private-company perps.** Coinbase launched pre-IPO perps with a SpaceX contract, allowing traders to express a view on private valuations before a public listing. The model is nascent and carries unusual risks because price discovery in illiquid private markets is inherently noisier. It nevertheless addresses genuine demand for exposure to companies that have remained private longer than historical norms. Ventuals briefly offered private-company perps on Hyperliquid before shutting down, illustrating both the appetite for these instruments and the operational difficulty of sustaining them.

A private-company perp is closer to a prediction about an eventual valuation than to a liquid hedge against a continuously traded share. Its usefulness therefore depends on the quality of the reference price, the rules governing market disruption and the venue’s ability to maintain liquidity through long periods without a definitive public-market signal.

**Prediction-market perps.** Kalshi’s perps product, launched into private rollout, topped **$1 billion in volume within one week** before its public debut — a signal that time-based and event-based derivatives may have a deep liquidity pool when presented through the right interface. Coinbase also announced time-based prediction markets as part of its expanded derivatives suite.

The boundary between a perp and a prediction market is becoming less about interface and more about the variable being tracked. Crypto prices, equity indices, private valuations and event probabilities can all be expressed as continuously margined exposures, provided a venue can define a credible reference value and liquidation process.

## Privacy-Preserving Perps

A smaller but technically ambitious frontier is **private perpetuals** — contracts in which position sizes, directions and strategies remain encrypted from public view while settlement stays verifiable on a blockchain.

PriveX is building in this direction using garbled circuits, a cryptographic technique from secure multi-party computation. The premise is that fully transparent onchain order books expose trade intent, creating front-running and information leakage for large traders. Encrypting intent at the protocol level could attract institutional flow that avoids onchain venues for precisely this reason. PremiumBlock’s non-custodial Risk Hub takes a parallel approach, bundling user-created prediction markets, perps and other instruments in a self-custody framework.

Privacy and auditability pull in opposite directions. Concealed orders can protect strategies and improve execution for large participants, but they make it harder for outsiders to inspect concentration, manipulation and liquidation risk. The relevant test is not whether a protocol advertises privacy; it is whether users can verify collateral and settlement integrity without revealing the information the privacy layer is meant to protect.

These architectures remain early-stage. Their direction nevertheless reflects a maturation in what onchain perps are expected to offer: not merely self-custody, but execution quality and information protection comparable to professional markets.

## The US Regulatory Shift

For most of crypto’s history, US traders were effectively locked out of the highest-leverage perpetual products. The CFTC’s jurisdiction over derivatives, combined with ambiguity around crypto asset classification, pushed much of the activity offshore.

That is changing. Coinbase becoming the first US exchange authorized to offer global crypto perps was a landmark, and the platform markets its offering as “US Perps” — 22 assets, no expiration and institutional-grade liquidity. Regulatory frameworks forming around stablecoins and crypto market structure more broadly are creating pathways for other venues. Orderly’s infrastructure is positioning itself to let a developer launch a compliant perpetual-trading platform in under an hour for $10, treating regulation as infrastructure that can be productized rather than merely a blocker.

The shift does not erase the distinction between regulatory permission and commercial success. Satori Finance, a Coinbase-backed perps exchange, shut down. Distribution, liquidity depth, risk controls and fee structure still determine whether a venue survives. Authorization can open the door, but it cannot create a durable market on its own.

The legal classification of the instrument also matters beyond terminology. Whether a product is treated as a future, swap or another derivative category affects who may list it, who may trade it and which supervisory framework applies. The practical test is visible in product availability: a regulatory change matters to traders only when it produces contracts that can legally be offered, adequately collateralized and reliably settled.

## Risks Traders Should Understand

No explanation of perpetuals is complete without the mechanics of loss:

- **Funding-rate drag.** A persistent one-sided market means one side pays continuously. A long position in a strongly bullish market may pay 0.1% or more per eight-hour funding period, annualizing to a cost above 100% if the rate persisted.
- **Liquidation cascades.** High leverage amplifies small price moves into account-wiping events. Cascading liquidations can create feedback loops in which forced selling pushes prices further against other leveraged positions.
- **Oracle risk.** Perps price themselves against external or composite reference prices. A manipulated or stale oracle can trigger incorrect liquidations. Onchain venues address this to varying degrees, but the risk is never zero.
- **Counterparty and smart-contract risk.** Centralized perps carry custodial and venue-solvency risk. Onchain perps carry smart-contract, bridge, oracle and governance risk. Non-custodial does not mean risk-free.
- **Basis risk on real-world-asset perps.** Perps on stocks or commodities settle synthetically in crypto-native collateral rather than delivering the underlying asset. Prices can diverge, especially when the primary market is closed.
- **Interface risk.** Aggregators and simplified terminals can obscure which venue, collateral system or liquidation engine sits behind a trade. Traders should be able to identify the actual counterparty or protocol before opening a position.
- **Incentive risk.** Token rewards, rebates and loss subsidies can make a venue appear more profitable than its underlying trading economics. Returns should be evaluated both before and after incentives.

## Outlook

The perps market is compounding in two directions simultaneously: deeper penetration of existing crypto markets and lateral expansion into equities, commodities, private companies and prediction markets. Hyperliquid’s order-book model demonstrated that onchain venues can capture meaningful share from centralized incumbents when execution quality is competitive. Coinbase’s regulatory clearance opened a geography that had been structurally excluded from many of the highest-volume products.

The category’s next contest is no longer simply centralized versus decentralized. It is a contest among distribution, market design and credible settlement. A protocol can build the best matching engine and still lose if traders reach rival liquidity through a better wallet. A broker can win regulatory access and still fail if spreads are poor. A permissionless venue can list new markets quickly and still struggle if its reference prices cannot withstand stress.

The next credible inflection points are privacy-preserving execution reaching production quality, AI agents becoming meaningful contributors to perps volume, and further regulatory clarity enabling additional asset classes — particularly equity derivatives — to trade continuously in crypto-settled markets.

If venues can combine deep liquidity, intelligible risk controls and trustworthy reference prices, perpetuals can become durable infrastructure for an always-on synthetic financial system. If any of those variables fail, leverage will expose the weakness faster than product breadth can conceal it.
