# Should Koinos AI Use KOIN Instead of KAI?

## Executive conclusion

My recommendation is to **use KOIN as the transferable settlement asset for Koinos AI network services, while keeping the price catalogue in a stable reference unit such as USD and placing a non-transferable credit or balance abstraction in the user interface**. Those credits should be internal accounting units—not a second speculative token—and should not promise fixed-dollar redemption or purchasing power unless Koinos AI actually hedges and funds that promise.

This is not the same as pricing every job in a fixed amount of KOIN. Model rates should remain expressed in USD (or a clearly defined compute unit), and the system should convert the job price into KOIN using a pinned, auditable quote when the job is authorized. The exact KOIN reserved from the customer should then be the exact gross KOIN distributed among the provider, verifier, model creator, and protocol treasury. That structure preserves understandable pricing and makes the paid path solvent by construction.

The strongest argument for KAI is not that Koinos AI technically needs a separate token. Most proposed KAI functions—payments, provider compensation, royalties, verification rewards, agent budgets, collateral, and protocol fees—can be implemented with KOIN plus non-transferable accounting and reputation. The genuinely distinct capability KAI provides is **project-controlled issuance**: Koinos AI can mint an incentive asset instead of acquiring the asset before paying it out. That makes early subsidies easier to express, but it does not create electricity, hardware, purchasing power, or exit liquidity. A newly minted reward has economic value only if someone is willing to buy it.

The strongest argument against KOIN is therefore also clear: **KOIN requires real funding**. Koinos AI cannot mint KOIN. Free inference, verification work, and bootstrap rewards would need a finite, disclosed KOIN reserve, customer revenue, grants, or other external funding. If that funding cannot be secured, switching to KOIN exposes the weakness immediately. In my view, that transparency is a benefit rather than a defect: it prevents token issuance from being mistaken for sustainable network revenue.

The decision is technically feasible, but it is not a ticker substitution. The current alpha KAI contract burns user deposits, records a cumulative deposit counter, and mints provider claims against operator-submitted Merkle roots.[^3] A KOIN design cannot mint. It needs a new, audited settlement vault that holds prefunded KOIN and refuses to commit or pay liabilities above its funded balance.

The appropriate product decision is therefore:

1. Keep the current KAI balances explicitly test-only while Koinos AI remains in alpha. They are not mainnet assets and should not imply a future conversion right.
2. Add an asset-independent settlement interface and implement a KOIN-backed vault on the active test environment.
3. Use KOIN for mainnet paid settlement if the vault, oracle, accounting, security, and legal gates pass.
4. Fund any bootstrap pool from an explicit KOIN budget with a visible runway and stop conditions.
5. Reconsider a transferable KAI token only if real usage demonstrates a function that KOIN, internal credits, non-transferable reputation, and ordinary contractual governance cannot perform.

On the evidence available today, **KOIN plus internal compute credits is the better default; KAI should have to earn its complexity, not inherit it by assumption**.

## Scope, evidence, and confidence

This analysis addresses the economic and technical architecture of Koinos AI as of 11 September 2026. It distinguishes three categories throughout:

- **Observed fact:** directly supported by current product material, source code, or official Koinos documentation.
- **Analytical judgment:** an inference about incentives, risks, or likely outcomes.
- **Recommendation:** a proposed design or decision gate, not a description of released functionality.

The public Koinos AI website currently describes local inference as usable without KAI or KOIN, while decentralized network work is paid and rewarded in KAI. It also labels the product alpha software and distinguishes KAI's proposed AI-network economics from KOIN's node economics.[^1] The working white paper describes KAI allocations, liquidity, pricing, emissions, and several other economic parameters as provisional.[^2]

The code review uses immutable repository snapshots where possible:

- `therexdev/kaiapp` at commit `17e474c6e23526b22227c65f3c35c15e0eac7926` for the KAI contract and economics documents.
- `therexdev/kai` at commit `4d78ed3c728c5d4ae970ad8778df1b9660dcb284` for the scheduler and current settlement policy.

This is a product, systems, and token-design analysis. The regulatory section identifies issues for counsel; it is not legal advice. It also does not assume that present market prices or liquidity will remain unchanged, so no live price is used as a decision premise.

## The question contains three separate choices

“Use KOIN instead of KAI” can mean several different architectures. They should not be treated as equivalent.

### Option A: KAI as the transferable settlement token

Customers obtain or earn KAI, deposit it for network usage, and providers receive newly minted or redistributed KAI. Prices can still be expressed in USD and converted to KAI.

This is closest to the current alpha architecture. It gives Koinos AI control over issuance and token policy, but creates a second market, liquidity requirement, oracle, treasury, governance surface, and user concept.

### Option B: literal KOIN pricing and settlement

Every model rate and balance is quoted directly in KOIN—for example, a request always costs a fixed fraction of KOIN.

This is simple at the contract level but poor for buyers and providers. When KOIN moves against fiat electricity, hardware, hosting, and model costs, either customers or providers absorb an unpredictable change. This option should not be adopted.

### Option C: KOIN settlement with internal compute credits

Model rates remain in USD or a documented compute unit. A customer funds an account with KOIN or a conventional payment method. At job authorization, the scheduler pins a KOIN/USD quote, calculates the KOIN cost, and reserves that amount. Once the job is verified, the reserved KOIN is divided among the entitled parties.

This is the recommended design. KOIN is the transferable asset; “credits” are only an internal accounting and UX layer. They should not trade, transfer between users, promise appreciation, or function as a shadow token.

### Option D: KOIN and KAI side by side

Customers or providers choose between KOIN and KAI, or one token provides payment while the other provides governance, staking, rewards, or discounts.

This maximizes optionality on paper and complexity in practice. It creates two liquidity paths, exchange-rate risk between them, additional accounting, and repeated explanations to users. A dual-token model should be considered only after real demand identifies two genuinely different jobs that cannot be handled cleanly by one settlement asset plus non-transferable state.

## Current KAI architecture: what would actually have to change

### Observed facts

The current KAI contract is an alpha settlement contract with eight-decimal balances. An operator submits one immutable Merkle root for an epoch. A provider presents a Merkle proof and the contract mints the amount committed for that provider. A user deposit does the reverse: it removes KAI from the user's balance, reduces total KAI supply, and increments a cumulative per-account deposit counter that the off-chain scheduler observes.[^3]

The current scheduler separates AI-token measurement, compute units, USD value, and KAI settlement. It prices work independently of the KAI token amount and converts the resulting USD value into KAI using an oracle. Paid-work revenue is split among compute, verification, protocol, and, when applicable, creator royalty shares. The current policy also includes a capped network-wide bootstrap pool, a daily free allowance, and anti-abuse controls.[^4]

The economics work already found that provider break-even depends heavily on utilization and that, under the provisional rates tested, bootstrap subsidy can dominate provider income. It consequently replaced a per-provider subsidy with a network-wide pool capped at 1,500 test KAI per day; unused budget is not emitted under scheduler policy.[^5][^6]

The anti-Sybil design is not solved by the choice of token. The current documentation says reputation is measured but the eligibility gate is not armed, and explicitly recognizes that a sufficiently patient, compute-backed attacker can eventually build reputation.[^7]

### Analytical implications

The current paid and subsidized paths are economically different even though both end in KAI claims:

- **Paid work** represents customer-funded value and can be made closed-loop: customer debit equals provider, verifier, creator, and protocol credits.
- **Bootstrap work** is protocol-funded. Under KAI, an off-chain policy can authorize a mint. Under KOIN, the protocol must first own the KOIN it promises.

The current contract makes the submitted root immutable, but it does not itself enforce a maximum epoch issuance, a prefunded reserve, the scheduler's daily pool cap, or the business rules that produced each amount. Those controls are off-chain. An operator able to submit a malicious root can therefore create an arbitrary KAI liability within the integer limits of the contract.[^3] This is acceptable only as alpha evidence, not as a mainnet money-path security model.

A KOIN vault reverses the principal failure mode. The operator can no longer inflate the settlement asset, but a flawed or compromised contract could lose real prefunded KOIN. The migration trades **unbounded issuance risk** for **custody, solvency, and drain risk**. That is a better-bounded problem, but only if the vault imposes limits independently of the scheduler.

## Decision matrix

The following ratings are analytical judgments, not measured performance. “Strong” means the option handles the criterion relatively well without adding another major dependency.

| Decision criterion | Transferable KAI | Literal KOIN pricing | KOIN + internal credits | KOIN + KAI hybrid |
| --- | --- | --- | --- | --- |
| Understandable user pricing | Medium | Weak | **Strong** | Weak |
| Existing liquidity and exit path | Weak at launch | Stronger | **Stronger** | Weak/Medium |
| Ability to self-issue bootstrap rewards | **Strong mechanically** | Weak | Weak | Strong |
| Economic credibility of rewards | Weak until demand/liquidity exists | Medium | **Strong if prefunded** | Medium |
| Alignment with the Koinos ecosystem | Medium | Strong | **Strong** | Medium |
| Koinos AI strategic independence | **Strong** | Weak | Medium | Strong |
| Implementation continuity with current alpha | **Strong** | Weak | Medium | Weak |
| Solvency transparency | Weak without issuance constraints | Strong | **Strong** | Weak/Medium |
| Operational and legal surface | Weak | Medium | **Medium/Strong** | Weakest |
| Support for project-specific token governance | **Strong** | Weak | Weak/Medium | Strong |
| Ability to hide blockchain friction | Medium | Weak | **Strong** | Medium |
| Overall early-mainnet suitability | Medium/Weak | Weak | **Strongest** | Weak |

The matrix exposes the real trade: KAI is superior mainly where the project values autonomous issuance and token-specific governance. KOIN plus credits is superior where the priority is a credible marketplace with fewer assets, fewer cold-start problems, and clearer solvency.

## Advantages of using KOIN

### 1. It removes the second-token cold start

Koinos AI already has to bootstrap two difficult markets: customers seeking inference and providers supplying useful compute. A new KAI token adds a third: buyers and liquidity providers willing to give KAI a reliable market price.

Provider rewards denominated in a new token are only economically meaningful if providers can use or sell that token at acceptable depth and slippage. KOIN does not eliminate liquidity risk, but it avoids launching a second market from zero. It also removes the circular proposition in which providers are asked to contribute real hardware and electricity in return for an asset whose demand depends partly on those same providers accepting it.

### 2. It aligns application demand with the chain on which the application is built

KOIN already grants Mana for Koinos transactions and can be burned into VHP for block production. Official Koinos documentation describes those as its principal utilities.[^8] Settling Koinos AI activity in KOIN therefore creates one coherent economic path: application usage generates demand for the same asset that secures and resources the underlying network.

This alignment is strategically valuable for a product carrying the Koinos name. It does not guarantee a higher KOIN price, and it should never be marketed as doing so. It does, however, avoid fragmenting users, liquidity, and narrative between “the token for the chain” and “the token for the application.”

### 3. It makes provider compensation more credible

Providers incur costs in fiat-denominated electricity, hardware, internet access, and depreciation. Payment in KOIN remains volatile, but it begins with an existing network utility and market history. A new KAI token begins with no independent price discovery.

The economically important metric is not how many token units a provider earns. It is the purchasing power providers can realize after price movement, fees, and slippage. Using KOIN narrows the uncertainty from “will a new token market exist?” to “will the existing KOIN market be sufficiently liquid for this additional flow?” The latter still requires measurement, but it is a smaller unknown.

### 4. It prevents issuance from obscuring real subsidy cost

Koinos AI can mint KAI, but it cannot mint the goods and services providers need. If a bootstrap reward is worth USD 100 on paper but only USD 5 can be sold without moving the market, the economic subsidy is not USD 100.

A KOIN pool forces every subsidized payout to be funded. The balance, rate of expenditure, and remaining runway can be disclosed and audited. That discipline makes it harder to promise more rewards than the project can finance and easier to distinguish customer revenue from promotional expenditure.

### 5. It reduces token-policy and governance surface

A separate KAI token needs decisions on genesis supply, allocations, vesting, treasury ownership, emissions, burns, liquidity incentives, market making, listings, bridges, governance rights, upgrade control, and treatment across jurisdictions. The working white paper acknowledges that many of these parameters remain provisional.[^2]

Using KOIN does not remove governance. Koinos AI still needs rules for rates, fees, verification, treasury expenditure, models, disputes, and software upgrades. It removes the need to govern a second transferable monetary asset at the same time.

### 6. It reduces oracle bootstrap risk

Both architectures need a reliable USD reference because compute costs are not naturally stable in token units. KAI adds a more difficult initial oracle problem: a newly launched token may have one shallow venue, little volume, and a manipulable spot price. The project's own oracle rehearsal uses a KOIN market price as a moving surrogate precisely because KAI does not yet have a live market.[^17]

KOIN can still have thin or fragmented liquidity. The advantage is relative, not absolute: the system avoids needing a trustworthy price for a token it has just created.

### 7. It keeps value transfer and reputation separate

Reputation should be earned through verified service, reliability, age, and paid demand; it should not be freely purchased or transferred. The Koinos AI anti-Sybil design already treats reputation as non-transferable state.[^7] KOIN can carry payments and bonds while reputation remains an account- and device-bound eligibility signal.

This is cleaner than asking one token to serve simultaneously as money, reputation, governance weight, access right, and evidence of honest work.

### 8. It can still provide a crypto-invisible user experience

Koinos supports payer/payee semantics, allowing one account to sponsor another account's Mana when both authorize the transaction. Official documentation specifically describes dApps paying users' Mana so users do not need to own KOIN merely to interact with the chain.[^9][^10]

Koinos AI can therefore expose familiar balances, spending limits, card purchases, or prepaid credits while settling underneath in KOIN. Using KOIN does not require every user to manage a seed phrase or manually buy tokens. That is a wallet and payment-routing decision, not a reason to create KAI.

### 9. It leaves product branding intact

KAI can remain the assistant, product identity, or internal name without being a freely transferable token. Removing the token does not require removing the brand. This separation may actually reduce confusion between “KAI the application” and “KAI the financial asset.”

## Disadvantages and risks of using KOIN

### 1. Bootstrap incentives require real capital

This is the decisive disadvantage. Koinos AI has no authority to mint KOIN; KOIN supply changes through Koinos protocol and system-contract rules rather than an application-controlled Koinos AI mint.[^8][^11] A KOIN-denominated bootstrap pool must therefore come from one or more of the following:

- customer payments;
- a project-owned KOIN reserve;
- operating revenue or conventional investment converted into KOIN;
- a disclosed ecosystem grant;
- donations or sponsorships;
- a temporary, capped promotional budget.

None should be assumed. A funding source must be identified, authorized, and modeled before launch. If the project has no credible reserve, KOIN-only settlement may require a smaller free tier or a paid-market-first launch.

### 2. Koinos AI gives up autonomous monetary policy

With KAI, the project can choose supply, reward curves, burns, and distribution rules. With KOIN, the base asset's supply and protocol utility are governed outside Koinos AI. The application controls only the KOIN it owns and the contractual terms under which it charges and distributes it.

This limits experimentation with token-specific emissions, but it also prevents experiments from diluting a newly created provider asset. Whether that is a cost or a safeguard depends on the project's strategic goal.

### 3. The project captures less upside through a proprietary asset

A KAI token could, in principle, let the project treasury and early stakeholders capture value as network demand grows. KOIN settlement directs a portion of that monetary demand toward the broader Koinos ecosystem instead.

Koinos AI would need to capture value through transparent protocol fees, subscriptions, enterprise services, hosted capacity, payment-routing margin, or a KOIN-denominated treasury. That resembles a service business more than a token launch. It may be financially less explosive, but it is also easier to relate to real revenue.

### 4. It increases dependence on Koinos

KOIN settlement ties the marketplace more closely to Koinos chain availability, governance, token economics, integrations, and market access. A project-specific token could be bridged or redeployed across chains under project control, although that introduces bridge and fragmentation risk.

If Koinos AI's primary strategic objective is to become chain-neutral, KOIN-only settlement could eventually be restrictive. The technically cleaner response is an asset adapter that can support additional settlement assets later, not necessarily launching KAI before product-market fit.

### 5. KOIN volatility remains a business risk

Quoting jobs directly in fixed KOIN amounts would make real-world prices unstable. Even with USD pricing, KOIN volatility affects:

- the number of requests a user's deposited balance can buy;
- the fiat value a provider realizes after payment;
- the fiat runway of a KOIN bootstrap reserve;
- treasury accounting and tax treatment;
- the attractiveness of long-lived quotes.

The protocol should therefore quote close to execution, limit quote lifetime, reserve the exact KOIN amount before dispatch, and settle providers using the same quote. Long-term USD guarantees backed only by volatile KOIN should be avoided unless the project hedges that exposure.

### 6. Mana creates an unusual treasury constraint

Mana is attached to KOIN. KOIN with partially consumed Mana can be temporarily locked, and Mana regenerates over time.[^9] This matters for a high-frequency settlement vault.

The vault's KOIN should not also fund transaction execution. A separate sponsor account should pay transaction Mana, while the settlement vault holds fully transferable KOIN and only moves it to legitimate recipients. If vault funds are used as the payer resource, an operational mistake could leave part of the settlement balance temporarily unable to move even though the nominal KOIN balance appears sufficient.

### 7. Existing KOIN liquidity still needs stress testing

Using an existing token is not the same as having adequate liquidity. Provider sell flow, customer buy flow, treasury rebalancing, and price-oracle manipulation must be modeled against actual venue depth and realistic slippage.

The decision should not depend on a single current liquidity snapshot. It should depend on repeatable tests at several provider counts, payout intervals, and adverse market-depth scenarios.

### 8. A KOIN vault creates custody and smart-contract risk

The KAI alpha contract can create its settlement asset. A KOIN vault would hold an asset with external value. Bugs involving accounting, authorization, root submission, withdrawals, replay protection, upgrade authority, or emergency controls could directly lose funds.

This requires an adversarial audit, explicit invariants, limited privileges, and a staged cap. It is not sufficient to replace calls to `mint` with calls to `transfer`.

### 9. Migration creates expectation-management risk

Alpha KAI balances and testnet activity should be described as test data with no mainnet value. If users have been shown KAI balances, some may infer that those balances will convert into a mainnet token or KOIN. Unless the project has explicitly promised such a conversion, none should be implied.

The migration communication should state what is being retired, what is being preserved as historical testing evidence, whether any non-financial tester recognition will exist, and that no mainnet asset claim arises from testnet balances.

## Advantages of retaining KAI

### 1. Project-controlled issuance can fund early network participation

KAI lets the project issue bootstrap rewards without first buying KOIN. That can attract providers and generate operational data before customer revenue exists. It also lets unused budget remain unissued and allows emissions to target specific shortages or behaviors.

This is the clearest practical advantage of KAI. It should be described accurately as a mechanism for allocating a new asset—not as free economic value.

### 2. KAI can isolate application-specific policy

Koinos AI could define separate rules for provider rewards, model royalties, verification, agent services, staking, dispute bonds, burns, and governance without changing KOIN or relying on KOIN governance.

That autonomy may matter if the compute network grows into an independent protocol with participants who do not otherwise use Koinos. It also gives the project more flexibility to expand across chains.

### 3. It can create direct value capture for the Koinos AI network

If KAI demand grows with useful network demand and supply is responsibly managed, token value can accrue specifically to the Koinos AI economy rather than to all KOIN holders. A treasury allocation could finance development and ecosystem growth.

This is a possible outcome, not an automatic one. Poor liquidity, excessive emissions, weak utility, or speculative marketing can produce the opposite result.

### 4. It supports a dedicated bond or slashing asset

KAI could be escrowed for higher-assurance provider tiers and slashed for narrowly provable fraud. This keeps application penalties separate from KOIN balances.

However, a KOIN bond can perform the same economic function, and non-transferable reputation can govern eligibility without requiring any passive staking yield. A dedicated token is useful here, but not technically necessary.

### 5. It matches the current implementation and public narrative

The alpha contract, scheduler, website, white paper, provider UI, and documentation already assume KAI. Retaining it avoids migration work and public corrections. That lowers short-term engineering and communication cost.

Continuity is a valid cost consideration, but sunk implementation effort should not determine the long-term monetary architecture.

## Disadvantages and risks of retaining KAI

### 1. It adds a token market to an already difficult marketplace

Koinos AI must establish useful demand, reliable supply, verification, scheduling, privacy expectations, and provider economics. KAI adds liquidity providers, market makers, listings, price feeds, treasury policy, token distribution, and secondary-market communications.

Each dependency can block the others. Providers may wait for liquidity; buyers may wait for providers; liquidity providers may wait for volume; users may wait for stable pricing.

### 2. Minting does not solve provider unit economics

The project's own simulation found that chat-only provider economics at provisional prices require high utilization and that subsidy can dominate income.[^5][^6] Paying more KAI does not make the service sustainable unless demand exists for those KAI at a realizable price.

Large emissions can temporarily raise nominal rewards while increasing future sell pressure and dilution. The correct target is provider revenue with sufficient purchasing power, not a large token count.

### 3. Early liquidity makes the oracle fragile

Compute is priced against real-world costs. If a shallow KAI market is used to convert USD rates, a manipulated or stale price can make jobs dramatically too cheap or too expensive in KAI. Smoothing and circuit breakers reduce abrupt changes but do not create independent price discovery.

An oracle built from two aggregators reading the same underlying pool is operationally redundant but not economically independent. Mainnet design should prefer multiple economically independent venues or a guarded fallback rather than counting APIs alone.

### 4. It duplicates KOIN at the infrastructure layer

KAI transactions still execute on Koinos and consume Mana, which derives from KOIN. Sponsorship can hide this from users, but KOIN remains necessary underneath.[^9] KAI therefore does not remove dependency on KOIN; it adds another asset above it.

### 5. It expands governance and insider-risk questions

A transferable KAI token requires credible answers about who can mint, upgrade, pause, allocate, market-make, spend reserves, and change reward policy. The current alpha pattern gives the root-submitting operator substantial influence over minted claims.[^3]

Before mainnet, contract-enforced issuance ceilings, role separation, multisignature control, timelocks, transparent treasury reporting, and an incident process would be necessary. Token voting should not be assumed to solve these risks; concentrated holdings can simply convert economic concentration into governance concentration.

### 6. It increases regulatory and operational exposure

In the European Union, an offer to the public or admission to trading of a newly issued crypto-asset can engage MiCA requirements concerning the offeror, white paper, notification, publication, marketing, safeguarding, and holder rights, subject to classification and exemptions.[^16] Other jurisdictions may apply different securities, commodities, money-transmission, tax, consumer-protection, or promotional rules.

Using KOIN does not eliminate legal analysis, especially if Koinos AI holds customer assets, converts fiat, executes transfers, or offers custodial balances. It does avoid creating, distributing, and promoting an additional tradable asset. Non-transferable usage credits may reduce some token-specific issues, but their exact treatment still requires counsel.

### 7. It can weaken ecosystem coherence

For existing Koinos users, the question becomes: why must an application built on Koinos create a separate liquid token instead of using KOIN? A strong, non-circular answer is necessary.

“We can mint it” is not sufficient. A defensible answer would need a unique function, governance constituency, cross-chain requirement, or risk-isolation property that materially benefits users and providers.

## Can KOIN replace each proposed KAI function?

| Proposed KAI function | KOIN or non-token substitute | Is KAI uniquely required? |
| --- | --- | --- |
| Customer payment for inference | KOIN reserved at a pinned USD quote; card/fiat can be converted by a compliant provider | No |
| Provider compensation | Prefunded KOIN vault | No |
| Model-creator royalties | KOIN split from the same paid job | No |
| Verification rewards | KOIN split or funded verification budget | No |
| Protocol fee | KOIN treasury share | No |
| Agent spending budget | Internal, non-transferable spending limit backed by KOIN | No |
| Free-tier usage | Off-chain quota; no token balance needed | No |
| Bootstrap provider subsidy | Finite KOIN reserve | No technically; KAI is easier to issue |
| Provider collateral | Escrowed KOIN bond with narrow slashing rules | No |
| Provider reputation | Non-transferable reputation keyed to identity/device evidence | KAI is unsuitable as reputation |
| Governance | Multisig, timelock, contractual governance, later explicit governance system | No; KAI may be chosen politically |
| Discounts or membership | Account entitlements, subscriptions, credentials, or NFTs if needed | No |
| Project fundraising/value capture | Equity, revenue, grants, KOIN treasury fees, or KAI issuance | **This is KAI's most distinct role** |
| Cross-chain portability | Asset-adapter architecture and additional accepted assets | No, although KAI may simplify a unified brand |

The table suggests that KAI is not required for service mechanics. Its strongest unique rationale is financial and governance-oriented: issuing a project-specific asset and assigning its future value. That decision deserves separate treatment from the technical need to pay for compute.

## Recommended economic architecture

### Keep the unit of account separate from the settlement asset

Model rates should remain denominated in USD per input/output token, per compute unit, or another documented real-cost reference. KOIN should be the settlement asset.

For a paid job:

1. The scheduler calculates the maximum USD cost.
2. It obtains a valid KOIN/USD quote and pins it for a short validity window or settlement epoch.
3. It calculates the maximum KOIN cost, including disclosed conversion and protocol margins.
4. It reserves that exact KOIN amount from the customer's funded balance before dispatch.
5. The worker completes the job and verification determines the billable amount.
6. The unused reservation is released.
7. The final KOIN amount is divided among provider, verifier, creator, and treasury using the versioned split policy that applied when the job was accepted.
8. The epoch root commits those exact KOIN liabilities; claims transfer prefunded KOIN rather than minting it.

This structure prevents a price change between execution and claim from creating an unfunded obligation. The provider may choose when to sell the received KOIN, but the protocol does not recalculate a larger KOIN payout after the customer has already been charged.

### Do not promise a fixed USD balance backed only by KOIN

There are two safe user-balance models:

- **KOIN balance with a live USD estimate:** the account owns a specific amount of deposited KOIN; each job converts its USD price at execution.
- **Non-redeemable compute credits purchased at the current quote:** the commercial terms must state whether their service purchasing power is fixed and how the operator hedges it.

The first model is simpler and solvent by construction. The second is friendlier to users but makes the operator bear KOIN/USD risk. It should be offered only if Koinos AI immediately converts or hedges the received value, maintains an adequate reserve, or contractually defines the credits so they do not create an unbounded USD redemption liability.

### Separate paid revenue from bootstrap expenditure

Paid work should always be fully customer-funded. Bootstrap rewards should come from a distinct KOIN pool with:

- a funded on-chain balance;
- a per-epoch and cumulative spending ceiling;
- an owner-approved runway policy;
- public accounting of deposits, spending, and remaining reserve;
- anti-Sybil eligibility that never reduces payment for genuine paid work;
- automatic cessation when the pool is empty or a safety threshold is reached;
- no promise that the pool will continue indefinitely.

A subsidy reserve is marketing and network-development expenditure. It should not be included when assessing whether ordinary customer demand can sustain provider economics.

### Preserve fee and royalty flexibility

The existing conceptual split can remain: compute share, verification share, protocol share, and bounded creator royalty. Each job should commit the split-policy version so later governance changes cannot retroactively alter accepted work.

All shares should sum to the exact customer-funded KOIN amount. Rounding residue should follow a documented deterministic rule rather than silently accumulating in the operator's favor.

### Value flow

```mermaid
flowchart LR
    U[User payment] --> Q[USD/CU job quote]
    Q --> R[Exact KOIN reserved]
    R --> V[KOIN settlement vault]
    V --> P[Compute provider]
    V --> X[Verifier]
    V --> C[Model creator]
    V --> T[Protocol treasury]
    B[Prefunded bootstrap reserve] --> V
    S[Separate Mana sponsor] -. pays transaction resources .-> V
```

The bootstrap reserve may supplement provider compensation for qualifying work, but it must remain visibly separate from customer-paid value.

## Technical feasibility and required contract changes

### Feasibility conclusion

**Yes, KOIN settlement is technically feasible on Koinos.** The official KOIN contract exposes token transfers, checks authority over the source account, and lets a contract caller transfer KOIN it owns.[^11] Koinos supports inter-contract calls, and its authority and payer/payee model allows sponsored user interactions.[^10][^13][^18]

The currently published KOIN system-contract ABI reviewed here does not expose the newer allowance methods described by the pending KCS-4 proposal.[^11][^12] The design should therefore not depend on ERC-20-style `transferFrom` behavior unless the deployed mainnet contract is independently verified to support it. The preferred prototype is one vault `deposit` call that atomically invokes the KOIN transfer from the authorized depositor and records the credit only after that transfer succeeds. If the deployed authority behavior requires a multi-operation transaction instead, the transfer and credit intent must be cryptographically linked so a bookkeeping call cannot create credit without payment. Both normal accounts and smart-wallet accounts must be tested against the actual deployed KOIN contract.

### Proposed vault responsibilities

The replacement settlement contract should, at minimum:

- accept KOIN deposits and associate them with a beneficiary account;
- let users withdraw unreserved KOIN;
- reserve balances for accepted jobs before dispatch;
- release or refund unused reservations after failure or final billing;
- store one immutable root per epoch;
- verify one claim per beneficiary and epoch;
- transfer the exact committed KOIN amount to each beneficiary;
- reject any root whose declared total exceeds the funded epoch bucket;
- keep paid liabilities and bootstrap liabilities separately auditable;
- enforce per-epoch and cumulative bootstrap caps on-chain;
- expose total deposited, reserved, claimable, claimed, refundable, and available balances;
- support an emergency pause for new work without trapping valid withdrawals or already earned claims;
- use versioned leaf formats and domain separation including chain ID, contract ID, asset ID, epoch, beneficiary, amount, and policy version.

### Core solvency invariant

The contract and off-chain ledger should continuously satisfy:

```text
vault KOIN balance
  >= user-withdrawable KOIN
   + reserved paid-job KOIN
   + committed-but-unclaimed provider/royalty/fee KOIN
   + committed-but-unclaimed bootstrap KOIN
```

The same KOIN cannot simultaneously back a user's withdrawable balance and a provider's claim. State transitions must move value atomically between categories.

For every epoch:

```text
sum(all paid claims) <= KOIN irreversibly reserved from paid jobs
sum(all bootstrap claims) <= funded bootstrap epoch budget
```

The contract should enforce these limits even if the scheduler, database, operator, or root-building code is compromised.

### Key and authority separation

At least four authorities should be logically distinct:

1. **Settlement root authority:** may commit an epoch root within funded limits; cannot withdraw vault assets or upgrade the contract.
2. **Treasury authority:** may fund the bootstrap pool and receive protocol fees; cannot fabricate provider claims.
3. **Mana sponsor authority:** pays transaction resources under a strict allowlist and spending limits; does not own settlement funds.
4. **Upgrade/emergency authority:** multisignature and preferably timelocked; can pause narrowly defined operations and upgrade only under public procedure.

The settlement vault itself should never use its KOIN as general-purpose Mana. A separate sponsor should pay transaction resources so settlement liquidity is not temporarily locked by unrelated Mana consumption.[^9][^10]

### Oracle requirements

The existing median, smoothing, step limits, floors/ceilings, stale-hold behavior, and epoch pinning are useful ingredients.[^17] For real-money settlement, the oracle should additionally require:

- economically independent price venues where available, not merely multiple APIs reading one pool;
- minimum liquidity and volume filters;
- time-weighted or manipulation-resistant observations;
- a maximum quote age;
- deviation checks between sources;
- a maximum job quote lifetime;
- an explicit halt on new paid jobs when no trustworthy quote exists;
- a versioned record of the quote used for each reservation;
- public monitoring and incident thresholds.

Holding a stale price indefinitely may preserve service availability, but it can make the marketplace exploitable during a rapid market move. For paid mainnet work, safety should take precedence over dispatch when price integrity is unknown.

### Required tests and audits

Before holding material KOIN, the implementation should pass:

- conservation and solvency property tests across deposits, reservations, refunds, roots, claims, and withdrawals;
- concurrent-job tests that attempt to reserve the same balance twice;
- duplicate-claim, replay, wrong-chain, wrong-contract, wrong-asset, and malformed-proof tests;
- malicious-root tests proving the operator cannot exceed funded epoch limits;
- oracle spike, crash, divergence, manipulation, all-sources-down, and stale-data tests;
- chain-reorganization and finality tests;
- database rollback and settlement replay tests;
- smart-wallet and normal-account deposit tests;
- Mana depletion and sponsor-unavailability tests;
- emergency pause and recovery tests that preserve legitimate withdrawals and claims;
- an independent contract audit and a separate economic/adversarial review.

## Provider, user, and ecosystem effects

### Users

KOIN plus internal credits offers the simplest story if implemented well: local use remains free of token requirements; network use has a familiar quoted price; blockchain mechanics stay behind the interface; and advanced users can fund directly with KOIN.

The primary user risks are volatility, oracle fairness, custodial ambiguity, and confusing “credits” with an investment. The UI should show the exchange rate, quote expiry, estimated versus reserved amount, refunds, and whether a balance is withdrawable KOIN or non-withdrawable service credit.

### Compute providers

Providers gain a more established settlement asset and avoid depending on a new KAI market. They lose exposure to any speculative upside KAI might achieve and cannot be subsidized from costless project issuance.

Provider dashboards should separate:

- customer-funded earnings;
- bootstrap rewards;
- pending versus committed versus final claims;
- KOIN amount;
- quoted fiat value at job time;
- current estimated fiat value;
- fees and royalty deductions.

This prevents a temporary subsidy from being mistaken for sustainable demand.

### Model creators and verifiers

Their royalties and verification rewards can use the same KOIN settlement root. Small balances can accumulate off-chain until they cross a payout threshold, reducing on-chain overhead while preserving a verifiable ledger.

### Koinos AI treasury

The treasury loses the ability to manufacture its settlement inventory. It gains clearer revenue accounting: protocol fees are KOIN actually paid by customers, while subsidies are KOIN actually spent by the project.

This makes runway analysis more uncomfortable but more meaningful.

### KOIN holders and the Koinos ecosystem

KOIN settlement could add application demand and visibility, but no price outcome is guaranteed. Provider sales and treasury conversions also create sell flow. Claims that Koinos AI will necessarily increase KOIN's price should be avoided.

The stronger ecosystem benefit is structural: users, builders, providers, and block producers share one transferable base asset while still participating in different applications and reward systems.

### Existing KAI testers

Testers contributed useful operational evidence. Recognition can be non-financial—badges, acknowledgements, access, or future testing privileges—without creating an implied conversion of test KAI to mainnet KOIN.

Any financial conversion or airdrop would be a separate distribution decision requiring explicit economics, anti-Sybil review, legal review, and public terms. It should not happen accidentally through ambiguous wording.

## Strategic and governance implications

### KOIN settlement does not mean KOIN governance

Using KOIN for payment does not automatically grant KOIN holders control over Koinos AI. Product governance should be designed explicitly. Early-stage control may be better handled by disclosed maintainers, multisignature operational authority, timelocks, public change logs, and narrowly scoped emergency powers.

If community governance becomes useful later, voting eligibility and power should be based on the decision being governed—not simply on transferable wealth.

### A modular settlement layer protects strategic independence

Koinos AI can avoid both premature KAI issuance and permanent single-asset lock-in by defining a settlement adapter now. The scheduler should depend on operations such as:

```text
quote(asset, usdAmount)
reserve(account, assetAmount, quoteId)
release(reservationId)
commitEpoch(asset, root, totalLiability)
claim(epoch, beneficiary, amount, proof)
```

KOIN can be the first mainnet asset. A future stable asset, fiat payment rail, or other chain integration could be added through a separately audited adapter if real customer demand justifies it. This preserves product flexibility without forcing a KAI market into existence.

## Regulatory, accounting, and operational considerations

### A new KAI token adds a distinct issuance event

A transferable mainnet KAI would require jurisdiction-specific analysis of classification, offer, admission to trading, marketing, token allocation, treasury activity, custody, staking, rewards, and consumer disclosures. In the EU, MiCA's Title II establishes requirements for many public offers and admissions to trading of crypto-assets other than asset-referenced or e-money tokens, subject to its definitions and exemptions.[^16]

If KAI were designed to maintain stable value against USD or another asset, it could raise a different and potentially more demanding classification analysis. The protocol should not describe KAI as “stable” merely because model prices use USD.

### KOIN is simpler, not legally invisible

Accepting KOIN for services may still involve:

- custody or administration of client crypto-assets;
- transfer or exchange services;
- fiat conversion and payment processing;
- consumer refunds and insolvency treatment;
- revenue recognition and tax valuation;
- sanctions and anti-money-laundering controls where applicable;
- disclosures about volatility, execution price, and irreversible transactions.

A self-custodial vault with user-authorized deposits and withdrawals may reduce some custody exposure, but that conclusion belongs to qualified counsel in each target market.

### Internal credits need precise terms

Recommended compute credits should be non-transferable, non-withdrawable, usable only for defined services, and not marketed for appreciation or yield. Their expiration, refundability, exchange-rate treatment, and behavior if the service closes must be explicit.

Those characteristics can reduce speculative ambiguity, but they do not guarantee a particular legal classification.

## What comparable compute networks suggest

Comparable networks do not prove that one Koinos AI design will work, but they show the value of separating predictable service pricing from a volatile settlement or incentive asset.

Akash documentation describes deployment escrow funded in ACT, a USD-pegged compute credit, with AKT available under a fallback circuit breaker; its managed console can abstract funding from the user.[^14] Render describes jobs priced predictably in fiat while payment uses the equivalent native RENDER or fiat amount, with protocol-governed emissions rewarding participants.[^15]

The useful lesson is not “copy Akash” or “copy Render.” It is that **the price unit, user funding method, settlement asset, and incentive schedule can be separate layers**. Koinos AI can price compute in USD, settle real paid work in KOIN, keep reputation non-transferable, and fund temporary incentives from an explicit reserve.

## Migration plan

### Phase 0: decision freeze and accounting clarification

- State publicly that existing KAI is testnet-only and has no mainnet value or guaranteed conversion.
- Freeze any mainnet KAI supply, allocation, sale, listing, or liquidity commitment while the comparison is tested.
- Document paid revenue, bootstrap subsidy, free usage, royalties, and protocol fees as separate ledgers.
- Define measurable success criteria before choosing the mainnet asset.

### Phase 1: asset-independent scheduler

- Introduce a settlement-asset interface without changing current test behavior.
- Include asset ID, chain ID, quote ID, split-policy version, and total epoch liability in settlement records.
- Preserve the current guaranteed-paid-floor protection so changing network demand cannot make previously authorized spending uncollectable.
- Add shadow accounting that expresses every current KAI settlement event as the KOIN amount that would have been reserved and paid.

### Phase 2: KOIN vault on the active test environment

- Deploy a bounded vault using valueless test KOIN.
- Test deposits, refunds, reservations, claims, sponsorship, key separation, and oracle failure.
- Cap every component aggressively.
- Reconcile the on-chain vault balance with the off-chain liability ledger after every epoch.
- Run adversarial and property-based tests before inviting external testers.

### Phase 3: limited funded pilot

- Fund a small, explicitly limited KOIN reserve.
- Admit a controlled number of providers and users.
- Publish paid-versus-subsidized earnings and reserve runway.
- Measure provider cash-out slippage, quote accuracy, completion rates, refund behavior, and treasury operations.
- Stop automatically if solvency, price integrity, finality, or reconciliation invariants fail.

### Phase 4: mainnet decision

Choose KOIN for mainnet if:

- the settlement vault passes independent audit;
- paid jobs remain fully funded under stress;
- provider payouts have acceptable realized value and slippage;
- the KOIN oracle meets manipulation and availability thresholds;
- the bootstrap reserve has a disclosed funding source and owner-approved runway;
- transaction sponsorship is reliable without using vault assets as Mana;
- legal and accounting reviews cover the intended markets and payment flows;
- user research confirms that the credit abstraction is understandable.

Only reopen the KAI decision if KOIN fails a requirement that a new transferable token would actually solve rather than merely move elsewhere.

## Conditions that could justify KAI later

A mainnet KAI token would become defensible if evidence establishes all of the following:

1. **Unique necessity:** a specific high-value function cannot be performed adequately with KOIN, internal credits, reputation, credentials, or ordinary governance.
2. **Organic demand:** buyers need KAI for a working service, not primarily for expected appreciation or provider sell liquidity.
3. **Sustainable provider economics:** customer-funded revenue covers useful work at realistic utilization; subsidies are temporary and separately measured.
4. **Credible liquidity:** market depth, oracle independence, exit slippage, and market-making obligations survive adverse scenarios.
5. **Bounded issuance:** caps, allocations, vesting, treasury controls, burns, and changes are transparent and contract-enforced where practical.
6. **Security:** contracts, bridges, custody, root submission, upgrades, and emergency controls are independently audited.
7. **Governance:** tokenholder rights and operator powers are explicit; concentration and conflicts are disclosed.
8. **Legal readiness:** classification, offering, marketing, custody, taxation, and target-jurisdiction requirements have been reviewed.

Until those conditions exist, issuing KAI would front-load financial complexity ahead of demonstrated necessity.

## Key decision metrics

The project should compare KOIN and KAI using observed data rather than token narratives:

- percentage of provider earnings funded by customers versus subsidy;
- provider revenue per compute hour and realized fiat value after slippage;
- utilization and break-even by hardware class and electricity-cost range;
- customer acquisition, conversion, retention, and paid usage;
- quote error and oracle availability;
- market depth needed for daily provider payout flow;
- treasury runway under low, base, and high usage;
- free-tier abuse and subsidy concentration;
- number and severity of settlement reconciliation failures;
- user support burden attributable to wallets, assets, and price volatility;
- engineering and audit cost per settlement asset;
- legal and operational cost of issuing a new token versus using KOIN.

If KAI only appears superior when rewards are valued at an assumed token price with no corresponding buy-side depth, the comparison is not economically valid.

## Final recommendation to Rex

I would support moving from a planned transferable KAI token to **KOIN-backed settlement with non-transferable compute credits**, subject to a funded-reserve and vault-security pilot.

The recommendation is not “make everything cost a fixed number of KOIN.” Keep compute prices in USD, pin the KOIN conversion when a job is accepted, reserve the exact amount before routing, and distribute that same KOIN among all recipients. Use a separate, prefunded KOIN pool for temporary bootstrap incentives and show its runway publicly.

This removes the need to bootstrap a second liquid token and aligns Koinos AI usage with the Koinos ecosystem. It also forces the project to confront the real cost of provider subsidies. That is the main downside: KOIN rewards must be funded rather than minted. But minting KAI would not remove that cost; it would transfer the cost to future token buyers and providers through dilution and sell pressure.

I would not launch mainnet KAI unless real product usage proves that KAI has a necessary role KOIN cannot perform. Right now, I do not see such a role.

### Short version suitable for a private reply

> I think using KOIN is the stronger default, but I would not price compute directly in fixed KOIN amounts. I would keep rates in USD, convert them to KOIN when each job is accepted, reserve that KOIN before routing, and use non-transferable internal credits for the user experience. Most proposed KAI functions—provider payments, royalties, verification, fees, agent budgets, and even bonds—can already be handled with KOIN plus reputation and internal accounting. The one major thing KAI adds is the ability to mint bootstrap rewards without first funding them, but minting does not create real provider purchasing power or liquidity. With KOIN, subsidies would need a transparent, finite reserve, which is harder but economically more honest. I would keep KAI as testnet-only during alpha, pilot a KOIN-backed vault, and only revisit a mainnet KAI token if real usage proves a unique need that KOIN cannot satisfy.

## Sources

[^1]: Koinos AI, [product website and current alpha positioning](https://www.koinosai.com/), accessed 11 September 2026.

[^2]: Koinos AI, [Working Draft v0.2 white paper](https://www.koinosai.com/whitepaper.pdf), August 2026. The document presents KAI as the proposed AI-network coordination and settlement asset while identifying supply, liquidity, emissions, fees, and other parameters as provisional.

[^3]: `therexdev/kaiapp`, [`contracts/kai/assembly/Kai.ts` at commit `17e474c6`](https://github.com/therexdev/kaiapp/blob/17e474c6e23526b22227c65f3c35c15e0eac7926/contracts/kai/assembly/Kai.ts), reviewed 11 September 2026.

[^4]: `therexdev/kai`, [`lib/scheduler.js` at commit `4d78ed3c`](https://github.com/therexdev/kai/blob/4d78ed3c728c5d4ae970ad8778df1b9660dcb284/lib/scheduler.js), reviewed 11 September 2026.

[^5]: `therexdev/kaiapp`, [`docs/economics-sim-01.md` at commit `17e474c6`](https://github.com/therexdev/kaiapp/blob/17e474c6e23526b22227c65f3c35c15e0eac7926/docs/economics-sim-01.md), 15 August 2026.

[^6]: `therexdev/kaiapp`, [`docs/economics-sprint-02.md` at commit `17e474c6`](https://github.com/therexdev/kaiapp/blob/17e474c6e23526b22227c65f3c35c15e0eac7926/docs/economics-sprint-02.md), 16 August 2026.

[^7]: `therexdev/kaiapp`, [`docs/anti-sybil-reputation-weighting.md` at commit `17e474c6`](https://github.com/therexdev/kaiapp/blob/17e474c6e23526b22227c65f3c35c15e0eac7926/docs/anti-sybil-reputation-weighting.md), reviewed 11 September 2026.

[^8]: Koinos Developer Hub, [Tokenomics](https://docs.koinos.io/overview/tokenomics/), accessed 11 September 2026.

[^9]: Koinos Developer Hub, [Mana](https://docs.koinos.io/overview/mana/), accessed 11 September 2026.

[^10]: Koinos Developer Hub, [Payer semantics](https://docs.koinos.io/developers/payer-payee/), accessed 11 September 2026.

[^11]: `koinos/koinos-contracts-cpp`, [KOIN system-contract source at commit `80f55538`](https://github.com/koinos/koinos-contracts-cpp/blob/80f55538a5fbf6526e2e1df93d9bf4981eb6c2e7/contracts/koin/koin.cpp), reviewed 11 September 2026.

[^12]: `koinos/koinos-contract-standards`, [KCS-4 pending token standard at commit `ef6f3d8e`](https://github.com/koinos/koinos-contract-standards/blob/ef6f3d8edc75673842e927edba1232fe47df51e4/KCSs/kcs-4.md), reviewed 11 September 2026.

[^13]: Koinos Developer Hub, [Smart contracts and inter-contract communication](https://docs.koinos.io/architecture/smart-contracts/), accessed 11 September 2026.

[^14]: Akash Network, [Core concepts: escrow and ACT compute credits](https://akash.network/docs/getting-started/core-concepts/), accessed 11 September 2026. Used only as an architectural comparator.

[^15]: Render Network, [Burn-Mint Equilibrium](https://know.rendernetwork.com/basics/burn-mint-equilibrium), accessed 11 September 2026. Used only as an architectural comparator.

[^16]: European Union, [Regulation (EU) 2023/1114 on markets in crypto-assets](https://eur-lex.europa.eu/eli/reg/2023/1114/oj), especially Title II, accessed 11 September 2026.

[^17]: `therexdev/kai`, [`deploy/app.env` oracle rehearsal configuration at commit `4d78ed3c`](https://github.com/therexdev/kai/blob/4d78ed3c728c5d4ae970ad8778df1b9660dcb284/deploy/app.env), reviewed 11 September 2026.

[^18]: Koinos Developer Hub, [Authority](https://docs.koinos.io/developers/authority/), accessed 11 September 2026.
