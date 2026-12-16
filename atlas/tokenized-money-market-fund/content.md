A tokenized money market fund (MMF) is a regulated fund holding short-term, high-quality assets—typically U.S. Treasury bills and overnight repurchase agreements—whose shares are issued and transferred as digital tokens on a blockchain rather than tracked solely on a transfer agent's ledger. The tokens represent legal ownership of fund shares, combining the yield and credit profile of a traditional cash-management vehicle with the programmability and near-instant settlement of onchain assets.

These products sit at the intersection of conventional asset management and the real-world asset (RWA) movement. More usefully, they belong to the category of cash infrastructure rather than speculative tokenization: the underlying investment remains deliberately dull, while the ownership and settlement rails become programmable.

## How the structure works

A traditional money market fund pools investor cash into a portfolio of short-duration instruments and aims to maintain a stable value while passing through interest. Tokenization does not change that underlying portfolio; it changes the *wrapper*. Instead of recording shares only in a fund administrator's books, a tokenized fund mints blockchain tokens that map one-to-one to shares. Ownership, transfers and, in some designs, subscriptions and redemptions are recorded on a public or permissioned chain.

Most current offerings are *permissioned*: only wallets that have passed know-your-customer and accreditation checks can hold the tokens, and transfers are restricted to a whitelist. This lets issuers use public infrastructure while enforcing the eligibility rules attached to regulated securities. BNP Paribas, for example, tested tokenized shares of a French money market fund on public Ethereum through its AssetFoundry platform under a permissioned, regulated framework.

The model is closer to putting a conventional fund register on programmable rails than to creating a new cryptocurrency. That distinction supplies both the attraction and the limitation. Tokens can move through blockchain-based workflows, but access remains governed by the fund's legal terms, transfer controls and approved intermediaries.

Yield reaches holders in one of two ways: through a rebasing or accruing token whose balance or price grows over time, or through periodic distributions. Because the assets are short-dated Treasuries and repo, the funds are designed for capital preservation and liquidity rather than capital appreciation.

## Why it matters: collateral and onchain cash

The practical appeal is that a tokenized MMF share can move at the speed of a blockchain transaction while still earning a regulated yield. That makes these tokens attractive as collateral and as a yield-bearing alternative to idle stablecoins.

This collateral use case is driving much of the category's growth. Circle's USYC has become one of the largest tokenized money market funds, with reporting describing it surpassing $3 billion in assets under management and, in subsequent coverage, becoming the world's largest such fund. It was built to enable round-the-clock creation and redemption against USDC through smart contracts for real-time collateral.

The trade-off is straightforward: trading desks, market makers and DeFi protocols can keep capital in an instrument that earns Treasury-bill yield while retaining a route back to transaction-ready tokens, but the fund share is not identical to cash. Eligibility restrictions, redemption mechanics and the operating hours of underlying markets still matter.

That collateral framing also explains the steady drumbeat of integrations. Uniform Labs' Multiliquid protocol launched to offer instant swaps between tokenized money market funds and stablecoins, presenting fragmented liquidity as the problem it intended to solve. Plume, Toku and WisdomTree also launched a payroll pilot under which eligible employees could receive part of their wages in shares of WisdomTree's tokenized fund WTGXX. The pilot tested tokenized cash inside an everyday financial workflow rather than only on a trading venue.

These examples reclassify the opportunity. The important contest is not simply which manager issues the largest fund; it is which systems make regulated fund shares usable across collateral, treasury, payroll and settlement workflows without severing their legal connection to the underlying security.

## The institutional wave

What separates the current cycle from earlier RWA experiments is who is participating. Large traditional financial institutions are issuing these products directly rather than treating tokenization solely as an external technology trial.

J.P. Morgan moved into the category in two steps. It first launched MONY—the My OnChain Net Yield Fund—a private vehicle on Ethereum seeded with about $100 million and opened to qualified investors. It followed with JLTXX, the JPMorgan OnChain Liquidity-Token Money Market Fund, which trades under that ticker on Ethereum and is designed to invest exclusively in U.S. Treasury securities and overnight repurchase agreements fully collateralized by Treasuries.

J.P. Morgan structured JLTXX specifically to meet reserve requirements for stablecoin issuers. That makes the product more than another digital share class: it is an attempt by an incumbent bank to supply the regulated cash layer beneath crypto settlement. The move is consistent with chief executive Jamie Dimon's April shareholder letter, which named blockchain and stablecoins as technologies the bank intends to engage with despite his long-standing skepticism of crypto more broadly.

BlackRock has pushed in the same direction. After its BUIDL tokenized fund became a flagship product for the sector, the firm filed with the SEC in May to launch additional tokenized funds, including a blockchain-native money market vehicle structured to hold stablecoin reserves. Fidelity has likewise developed a tokenized money market offering.

A meaningful validation arrived from the ratings agencies. Moody's awarded its top AAA rating to tokenized money market funds, covering products from issuers including Fidelity and BlackRock. Coverage connecting that milestone to sector data placed the tokenized Treasury segment at roughly $15 billion in assets under management. The rating speaks to assessed credit quality and liquidity; it does not remove smart-contract, custody, transfer or operational risk created by the tokenized wrapper.

WisdomTree, Franklin Templeton—an early mover with its onchain U.S. Government Money Fund—and Circle round out a field spanning crypto-native firms and legacy managers. The category is therefore no longer best understood as traditional finance experimenting with crypto. It is traditional cash management adopting blockchain-based distribution and settlement, with crypto firms competing to become its connective tissue.

## Stablecoins, the GENIUS Act and reserves

A key tailwind is stablecoin regulation. In the United States, the GENIUS Act established a federal framework for payment stablecoins, including requirements that issuers back their tokens with high-quality, liquid reserves. Tokenized money market funds are being explicitly engineered as eligible reserve assets: J.P. Morgan structured JLTXX to satisfy those requirements, and BlackRock's planned vehicle is likewise aimed at holding stablecoin reserves.

The logic is that a stablecoin issuer must hold reserves in safe, liquid instruments anyway. A tokenized Treasury fund lets the issuer hold those reserves in a form that is itself onchain, auditable in near real time and transferable, potentially tightening the operational loop between the reserve asset and the stablecoin it backs.

The distinction between the instruments remains important. A stablecoin such as USDC is a token pegged to a fiat currency and generally does not pass yield to ordinary holders. A tokenized money market fund is a registered security that pays yield and is sold to qualified or accredited investors under securities law. Stablecoins are optimized for payments and settlement; tokenized funds are designed for the reserve, savings and collateral layer beneath them.

That division is useful precisely because yield changes the legal and economic character of a product. Regulators have examined yield-bearing stablecoin models where the line between a payment token and an investment product becomes blurry. Tokenized MMFs offer a clearer separation: the payment instrument remains distinct from the regulated security generating the return.

## Ethereum and public-chain infrastructure

Most high-profile launches have chosen Ethereum as an issuance venue, including J.P. Morgan's MONY and JLTXX and BNP Paribas's pilot. Ethereum's established custody and compliance integrations, institutional infrastructure and continuing investment in [tokenization tooling](https://www.openzeppelin.com/news/openzeppelin-and-bitmine-to-launch-open-source-solutions-for-tokenized-deposits-and-funds-on-ethereum) help explain why it remains a natural settlement layer for regulated assets, even when access to the assets is restricted.

Other funds operate across multiple chains to reach different liquidity pools, but the dominant compliance pattern is public infrastructure with permissioned access. This arrangement gains interoperability and established technical standards at the cost of an open holder base. The blockchain may be public while the asset remains gated.

## Risks and open questions

The category is young and carries real caveats. Liquidity is the first. Tokenization promises continuous transfer, but underlying Treasury and repo markets do not trade around the clock. A token may move at 3 a.m.; that does not mean its portfolio can always be liquidated at the same moment or on identical terms. Redemption therefore depends on the issuer's design, available liquidity and intermediaries.

Uniform Labs framed a multibillion-dollar liquidity gap as the central problem its protocol exists to solve, underscoring that secondary markets for these tokens remain thin. The reader's test is practical: determine whether a fund token can merely be transferred between eligible wallets or can also be converted into the required settlement asset at a predictable price and time.

Smart-contract and custody risk add a layer not present in conventional funds. The legal enforceability of token ownership relative to the official share register also varies by jurisdiction and structure. Investors need to know whether the token itself constitutes the authoritative ownership record or whether it represents an entry reconciled against a separate register.

Regulatory treatment is still settling. South Korea's Financial Services Commission planned to release detailed tokenized-securities rules in July covering tokenized stocks, bonds and money market funds ahead of a fuller framework taking effect in February 2027. That timetable illustrates how major markets are building rules around structures that already exist in practice.

There is concentration risk as well. A small number of large issuers and a handful of underlying custodians and chains account for most assets, so the sector's resilience has not yet been tested through a serious market or liquidity stress. Institutional scale brings stronger distribution and established controls, but it can also concentrate operational dependencies.

## Outlook

Tokenized money market funds have moved from proof of concept to a multibillion-dollar segment, propelled by top credit ratings, the entrance of major asset managers and banks, and stablecoin reserve rules that give the products a clear institutional use.

The next phase will be defined less by whether fund shares can be minted onchain than by whether they can function as reliable cash infrastructure. Three variables matter: regulatory clarity across the United States and Asia, secondary-market liquidity and interoperability between funds and stablecoins, and adoption as collateral across both DeFi and traditional trading.

If issuers can preserve the protections of regulated funds while making subscriptions, transfers, collateral use and redemptions work across institutional systems, tokenized MMFs could become the default yield-bearing layer of onchain cash. If liquidity remains fragmented or regulation keeps the tokens inside narrow distribution channels, growth may stay concentrated among a few large issuers. The decisive test is whether the tokens become genuinely usable financial instruments, not merely conventional funds with blockchain addresses.
