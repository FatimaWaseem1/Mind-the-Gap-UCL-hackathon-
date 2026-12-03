# Mind-the-Gap-UCL-hackathon-
Auto-claims TfL Tube delay refunds and saves them to a savings pot. Built at the UCL Entrepreneurs Hack Sprint.
# Mind the Gap

**Tube delay refunds that claim themselves, then land in your savings pot.**

Built at the UCL Entrepreneurs Hack Sprint, Move track.

## The problem
If your Tube journey is delayed 15+ minutes for a reason within TfL's control, you're owed your fare back. Almost nobody claims: the rules are fiddly, the form is a hassle, and the refund is small. An estimated £56m a year goes unclaimed in London.

## The solution
Mind the Gap spots the delay, checks you're eligible, files the claim with one tap of consent, and sweeps the refund into a savings pot.

**Delayed → Detected → Claimed → Saved**

## Features
- Home dashboard with live line status, disruption alerts and recent journeys
- Eligibility engine following TfL's service delay refund rules:
  - 15+ min delay on Tube and DLR, 30+ min on Overground and Elizabeth line
  - Cause must be within TfL's control (strikes, weather, security alerts excluded)
  - Claim within 28 days, after a 48-hour wait for automatic refunds
- One-tap claim flow with explicit consent
- Savings pots with a default pot and swept-refund history
- Demo controls to simulate disruptions and log delayed journeys

## Run it
No build step. Open `index.html` in any browser, or visit the GitHub Pages link.

## What's real and what's mocked
| Part | Status |
|---|---|
| Eligibility rules engine | Built |
| Claim and savings pot flow | Built (front end) |
| TfL line status | Simulated; next step is TfL's free Unified API (`api.tfl.gov.uk/Line/Mode/tube/Status`) via a small backend |
| Journey history and claim filing | Mocked; TfL has no public API for these, so a TfL data partnership is the first real step |
| Bank pots | Mocked; next step is Open Banking |

## Roadmap
1. **Now:** Tube MVP
2. **Next:** TfL pilot with real journey data
3. **Then:** National Rail Delay Repay
4. **Later:** any bank via Open Banking

## Tech
Single-file HTML, CSS and vanilla JavaScript. No dependencies.
