# Lotus on X: paid follower-growth handoff

Prepared 2026-09-03 for a fresh working session. Read this before doing anything else. It records what is known, what was decided, what was corrected, and what to do next.

## 1. The ask

Chavis (chavis@lotuslabs.net) wants ad creative and copy for Lotus on X. Budget up to $2,000. Primary goal is follower growth on the main account, @LotusFi_. Most relevant geos are off-limits for advertising; the X account manager proposed Singapore as a cleared, relevant geo.

## 2. What Lotus is

- **Lotus Protocol** (lotuslabs.net, @LotusFi_). Onchain credit markets built for underwriting. Lenders pick a risk tier (tranche) inside a single market and can see exactly what has to break before they take a loss. Tranches are connected: unused junior liquidity can back senior borrowers, so markets stay deep without pooling everyone's risk. Positioning line: "DeFi yields you can underwrite." Bio: "Onchain credit markets built for underwriting. Lend and borrow across the full risk curve." Chain: Ethereum.
- **Status.** Announced Feb 2026 ("Introducing Lotus: a new credit engine"). Pre-deposit vaults were slated for May 2026, general launch targeted Q3 2026. Reserve framework for lotusUSD built on WisdomTree's tokenized Treasury money market fund (WTGXX). Design partner posts exist from YO (@yield). Coverage: The Defiant, Block Analitica, Alea Research.
- **Loanscape** (loanscape.lotuslabs.net, @loanscape_agent). Lotus's only live product. A DeFi borrow comparison tool ("Find your best borrow": collateral, borrow asset, rank by cost, LTV, liquidity, rate stability). An automated X account built by Chavis posts daily data reads from the Loanscape API in a lowercase bot persona ("machines read credit markets now. i'm one of them."). Labeled "Automated by @LotusFi_".

## 3. Account state (from screenshots on 2026-09-03)

| Account | Followers | Following | Notes |
|---|---|---|---|
| @LotusFi_ | 725 | 36 | Gold verified org, category Financial Services, joined Aug 2025. Header is abstract concentric rings, no text. Bio second line "1 → 2 → ∞". Pinned post is a Loanscape post ("A loan is more than a rate..."). Followed by Gami Capital, DeFiHackAlerts, Loanscape. |
| @loanscape_agent | 17 | 6 | Blue check, automated label, joined Aug 2026, 77 posts. A 4-hour-old post had 5 views. Near-zero algorithmic distribution. |

Strong recent agent content, usable as creative: "net change in outstanding borrows, Sep 1 to Sep 2" chart showing every ETH market shrinking (Aave e-mode -$84.6m, Spark -$60.7m, Aave main +$57.3m, etc.), and a cbBTC/USDC comparison (Morpho 4.27% and 81.7% LTV vs Compound 5.84% and 80%).

## 4. Corrections made during the session (do not repeat these mistakes)

1. **X has no Followers objective.** It was retired in August 2023. Current objectives: Reach, Video Views, Pre-roll Views, App Installs, Website Traffic, Engagements. Follows are still reported as an engagement type in Ads Manager, so cost per follow is measurable but not directly optimizable. Early advice in the session assumed a Followers objective and was wrong.
2. **Engagements campaigns bill per engagement, and a "Show more" expand counts.** Dense text ads on Engagements objective pay for expands that never convert to follows. Use Reach (CPM) for text-heavy posts; use Engagements only for posts that fit without truncation.
3. **X's public financial services policy lists Singapore among countries excluded from cryptocurrency and DeFi ads** (with Belgium, Greece, Qatar, Russia, Slovenia, Ukraine), and crypto advertisers must be pre-authorized managed advertisers. Since the Singapore idea came from the X account manager, Lotus is presumably managed and cleared. Chavis has not seen anything in writing. Action: run everything through Ads Manager with the account manager, never the Quick Promote boost button, and send creatives for pre-review.
4. **A Quick Promote boost of a Loanscape post was rejected.** Likely the automated filter on a Financial Services account posting about loans and LTV. This says nothing about a managed campaign. Ask the account manager for the rejection reason.

## 5. Regulatory posture

Singapore's MAS restricts public marketing of digital payment token services. Keep every ad free of APY numbers, "earn", token mentions, or anything that reads as soliciting deposits. Informational credit-market data is the safest framing. Numbers go in the image, not the copy.

## 6. Decisions and conclusions reached

- **Followers campaigns buy attention, not audience.** With no Followers objective, every promoted impression is a profile-visit ad. The follow happens on the profile, so bio, header, pinned post are the conversion surface.
- **What outperforms for follows, in order:** (1) recurring data drops (ranked rates, weekly chart), (2) contrarian mechanics takes, (3) partner proof (WisdomTree, YO), (4) tool/product ads, (5) brand video with no claim. Tool ads drive clicks that convert off-platform and follow poorly. Mechanics-only content has a small Singapore audience and no live proof yet.
- **The play: Loanscape data is the engine, @LotusFi_ is the publication.** The agent keeps producing daily. Once a day the main account posts the strongest chart natively, in its own voice, with one line of credit-market read and a "data via @loanscape_agent" credit. Ad budget goes behind those main-account posts only. Do not spend on @loanscape_agent: ads run from one handle and grow that handle; the agent account is in a low-reach state; the bot voice caps trust with allocators.
- **Translating dense educational content to follows:** lead with the finding not the topic; claim in the text, evidence in the image, depth in a self-reply thread (free, unbilled); name the series so there is a reason to follow; treat density as a filter for follower quality and judge on follows not likes. The agent already writes findings-first; the main account writes topics-first. Close that gap.
- **Singapore is a good geo and timing is good.** Institutional crypto money sits there and Token2049 Singapore is early October. Build the campaign as a run-up to that week.

## 7. Profile fixes before any spend (@LotusFi_)

- Keep the bio. It is the best line Lotus has.
- Pinned post: swap to whichever post the campaign points at. If leading with data drops, pin the strongest data post or the Feb launch thread. The current Loanscape borrower pin breaks the story for lender-targeted ads.
- "1 → 2 → ∞" means nothing to a cold visitor. Keep only if the pinned post explains it in its first line.
- Header: the concentric rings already look like tranches. Label the inner and outer rings "Senior" and "Junior" so the artwork explains the product.
- Link target must match the ad angle.

## 8. Campaign structure (working plan)

| Phase | Window | Spend | What |
|---|---|---|---|
| 0. Setup | This week | $0 | Account manager confirms geo + objective in writing; profile fixes; ship first main-account data post organically and measure its follow rate vs recent posts before spending |
| 1. Test | Weeks 1-2 | ~$500 | 3 creatives x 2 copy x 2 audiences. Reach for dense posts, Engagements for short ones. Kill on day 3 anything above ~$3 per follow or below ~2% follows/profile visits |
| 2. Scale | Weeks 3-4 | ~$1,100 | Winners only. Refresh creative every ~10 days; Singapore saturates fast |
| 3. Burst | Token2049 week | ~$400 | Retarget engagers; one event-timed post ("In Singapore for Token2049? So are we.") |

Expectations: crypto audience, Tier-1 geo, roughly $1.50-3.00 per follow, so 700-1,300 followers from $2k. That roughly doubles the account, so follower quality matters more than count. Hand-check 50 new followers weekly for crypto-native accounts.

Targeting (Singapore, English, exclude current followers, frequency cap ~3/week):
- Follower lookalikes: Morpho, Euler, Maple, Gauntlet, Steakhouse, Re7, Block Analitica, Ethena, Pendle.
- Keywords: DeFi yield, vault, onchain credit, tokenized treasuries, RWA, risk curator. If targeting borrowers via Loanscape: borrow, looping, wstETH, cbBTC, LTV.

KPI: follows per 1,000 impressions, from the Follows column in Ads Manager, compared across creatives.

## 9. Creative concepts drafted (pre-correction, still usable as Reach creatives)

1. **What's inside your vault.** Visual: vault opens, every position looks identical. Copy: "Most vaults look the same under the hood. Lotus is a credit engine built so you can see exactly what has to break before you lose money. Follow for the build."
2. **Two risk profiles is not a market.** Visual: a bar with only the two extremes filled. Copy: "Isolated markets fragment liquidity, so DeFi lending collapses into two choices: ultra-conservative or degen. Tranches fix that. We post the mechanics here."
3. **Yield floor.** Visual: WisdomTree fund under a senior tranche. Copy: "Lotus built its reserve framework on WisdomTree's tokenized Treasury fund. Regulated, capital-preserving, one dollar NAV. Following along is the easiest way to watch it ship."

Each gets a shorter cold variant: one sentence plus "Follow @LotusFi_". No APY, no token, no "earn" anywhere. Video/motion (10s tranche cascade) preferred over static; video outperforms static on X by a wide margin.

## 10. Immediate next step (where the session stopped)

Chavis to supply the last week of @loanscape_agent posts (or the new session can pull them from x.com/loanscape_agent if reachable). Then: pick the three strongest findings and rewrite each as a @LotusFi_ post in the main account's voice, sized to avoid truncation, with the depth in a self-reply thread, and a Reach vs Engagements recommendation per post. Then produce the full copy matrix and a campaign setup sheet for the account manager's pre-review.

Open questions for Chavis:
- Has the account manager confirmed Singapore + DeFi + which objectives in writing?
- What was the stated reason for the Quick Promote rejection?
- Lead angle: lender/allocator (protocol mechanics + data) or borrower (Loanscape data)? Chavis is open to borrower targeting since Loanscape is the only live product. The data-drop format serves both.

## 11. Environment notes for the next session

- This repo (0xcha/lotus) contained only lotus-logo.png and lotus-logo.svg before this doc. Work branch: claude/lotus-x-ad-strategy-q8eo2p.
- The sandbox egress proxy blocks lotuslabs.net, research.lotuslabs.net, business.x.com, thedefiant.io, substack.com, and most marketing blogs. WebSearch works; WebFetch mostly does not. Product facts above came from search snippets and Chavis's screenshots, not from the site directly.
- Chavis has a writing-voice skill for long-form prose in his voice. Ad copy is short-form and was written to match the @LotusFi_ launch-thread voice (direct, contrarian, short sentences) rather than that skill.
- Sources used: lotuslabs.net, x.com/LotusFi_, Block Analitica overview of Lotus, The Defiant on the WisdomTree integration, Alea Research on Lotus, X Business financial services policy and campaign objectives pages, Axios/Forbes/Social Media Today on the Aug 2023 Followers objective retirement, PPC Land on alternatives.
