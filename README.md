# MarketLens AI

**Which stocks deserve a closer look, and what could change that view?**

MarketLens AI turns closing prices, company filings and economic announcements into a morning email covering **100 U.S. stocks across 11 sectors**.

Python calculates every score and selects the stocks. An optional AI writer explains the evidence. MarketLens has no brokerage access and cannot place trades.

> **From a simulated brief**  
> Seven of eleven sectors rose and 61 of the 100 stocks gained ground. Only 44 beat SPY, the fund used here to track the S&P 500. The rally looked broader when measured by gains than by outperformance.

## How the brief is generated

```mermaid
flowchart TB
    accTitle: MarketLens morning briefing architecture
    accDescr: Three data sources feed Python validation and scoring. The report combines rule-based results with optional checked commentary. A separate sender verifies the archive before emailing the brief. Later runs evaluate the original rankings.
    P["Alpaca<br/>Prices and volume"] --> V
    F["SEC EDGAR<br/>Filings and financials"] --> V
    N["Public feeds<br/>News and calendars"] --> V
    V["Check trading dates, freshness and coverage"]
    V --> S["Python · Score opportunity and risk"]
    S --> R["Rankings and rule-based text"]
    S -.-> A["Optional AI commentary"]
    A -.->|Accepted notes only| B
    R --> B["Build the seven-section brief"]
    B --> D["Amazon S3 · Archive reports and scores"]
    D --> E["Verify files and send via Amazon SES"]
    E --> O["Compare outcomes after 5 and 20 sessions"]

    classDef input fill:#eef2ff,stroke:#818cf8,color:#1e1b4b
    classDef core fill:#0f3349,stroke:#0f3349,color:#ffffff
    classDef optional fill:#fff7ed,stroke:#d97706,color:#78350f,stroke-dasharray:5 4
    classDef output fill:#e6f6f3,stroke:#0d9488,color:#134e4a
    class P,F,N input
    class V,S,R,B core
    class A optional
    class D,E,O output
```

**Collection.** On trading mornings, Amazon EventBridge Scheduler starts a Lambda function at 8:32 a.m. Toronto time. It pairs the previous session’s close with news available at the morning cutoff. To proceed, it needs 201 consecutive sessions of SPY history and fresh prices for at least nine sector funds and 80% of tracked stocks.

**Writing.** Python prepares the rankings, source links and default explanations. An optional OpenAI request supplies selected metrics and event labels for commentary. Python checks the returned notes for mismatched companies, unsupported numbers and trading instructions. If a note fails or the model is unavailable, the brief keeps the rule-based wording.

**Delivery.** Jinja templates produce HTML and plain-text emails. The generator archives both versions alongside a CSV of scores and a JSON snapshot of the evidence. It writes a manifest last to mark the set complete. At 8:45 a.m., a separate Lambda checks the date, recipient and file checksums, then reserves that day’s delivery before sending to prevent duplicates.

## Inside the email

| Section | What it tells the reader |
| --- | --- |
| **01 · Market snapshot** | How many stocks rose, how many beat SPY and whether sectors moved together. |
| **02 · Opportunities and risks** | Which stocks stand out, what drove each score and how much evidence was available. |
| **03 · Sectors** | Which sectors led or lagged SPY over five sessions and how leadership changed from the prior five. |
| **04 · News and catalysts** | Which filings or announcements deserve attention, with links to check the original sources. |
| **05 · Technical read** | What supports or weakens the case for the top three names, using moving averages, momentum and volume. |
| **06 · Final stance** | How broadly stocks participated in the market move and what would change the interpretation. |
| **07 · Risks and calendar** | Which upcoming or pending events could affect the assessment and what to check when results arrive. |

## How to read a score

**Opportunity** combines price trend (25%), company fundamentals (25%), directional news (20%), momentum relative to SPY (15%), sector strength (10%) and overall market trend (5%). Missing factors reduce evidence coverage. The remaining weights are rescaled.

**Risk** is scored separately using volatility, peak-to-trough declines, sensitivity to market moves and trading liquidity. An imminent earnings release can raise risk to **High** even when the opportunity score is strong.

> **Why an 83 can still mean Watch**  
> Suppose a company has strong price momentum but lacks usable fundamentals and directional news. Those two factors account for 45% of the score. The available evidence can still produce an 83 out of 100, but coverage is only 55%. Below 75% coverage, MarketLens caps a positive rating at **Watch**.

## How the rankings are evaluated

MarketLens preserves the evidence available when each brief was written. Starting at the first regular market open after Amazon SES accepts the email, it compares each stock’s price change with SPY and its sector fund over **5 and 20 trading sessions**. Local previews and test emails are excluded.

The sample is handpicked, news and earnings coverage is incomplete, and the evaluation windows overlap. Scores are experimental research signals. They do not estimate the probability of a gain.

---

*This repository documents the project. The implementation and live reports remain private. The examples above are illustrative.*
