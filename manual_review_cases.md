# Manual Review Cases — 10 Ambiguous Customers
## D2C Customer Churn Intelligence Capstone — Part 2

These 10 customers represent cases where standard RFM segment assignment does not fully capture the nuance of what action to take. A human marketing manager should review each one before sending any campaign.

---

### Case Type 1: High-Frequency, High-Ticket, Recent Dropout (2 cases)

**Profile:** These customers placed many orders but raised multiple support tickets and have gone dormant recently. RFM assigns them to "At Risk" — but sending a discount without resolving complaints is a mistake.

**Why ambiguous:** High F and M scores suggest they were valuable. But high ticket_count (>1) and recent dropout suggests they left because of a negative service experience — not because they found a better product.

**Recommended action:**
- Do NOT send automated discount campaign
- Assign to Customer Success for personal outreach
- Script: "We noticed you haven't shopped recently. We've updated [issue area]. Can we make it right?"
- Offer a service recovery gift (free product sample) rather than a discount
- If CSAT < 3, escalate to supervisor-level outreach

---

### Case Type 2: Zero Orders But Actively Browsing (2 cases)

**Profile:** These customers signed up and browse regularly (5+ sessions in last 90 days) but have never placed an order. RFM assigns them to "Lost" — but they're clearly interested.

**Why ambiguous:** Their web behaviour signals intent. They are not lost — they have a **conversion barrier** (price, trust, first-purchase friction, payment method).

**Recommended action:**
- Strong first-purchase incentive: 20% off first order, valid 7 days
- Add social proof element: "Join 50,000 happy customers"
- Display trust signals: free returns, COD option
- If no conversion after offer: trigger cart-abandonment A/B test
- Do NOT suppress these customers — they are warm leads

---

### Case Type 3: High-Spend, Low-Frequency — Whale One-Time Buyers (2 cases)

**Profile:** Placed only 1–2 orders but each order was very high value (₹400+). RFM may assign them to "Needs Attention" or "Potential Loyalists" — but their spend profile is more like a Champion.

**Why ambiguous:** Their M score is high, F score is low. They could be buying as a gift, buying in bulk occasionally, or testing the brand. Standard frequency-based nudges won't resonate.

**Recommended action:**
- Dedicated personalised email from the brand founder
- Curated high-value bundle or subscription offer
- Do NOT send generic "50% off on combo packs" — cheapens the relationship
- Invite to VIP programme despite low frequency
- If their last order was a gift: send "gifting collection" campaigns

---

### Case Type 4: Low CSAT But Still Purchasing (2 cases)

**Profile:** These customers have average satisfaction score below 2.5 but have R score ≥ 3 (still recently active). They're buying despite being unhappy.

**Why ambiguous:** They haven't churned yet but are highly likely to soon. The RFM segment says "Loyal" or "Needs Attention" but the CSAT signal says "about to leave angry."

**Recommended action:**
- Immediate support ticket review — resolve any open complaints
- Do NOT send any promotional campaign until satisfaction is addressed
- Trigger: "How was your last order? We want to make it right" email
- Offer service recovery: refund, replacement, or free next-day delivery on next order
- Add to CRM watchlist: if next purchase within 14 days after resolution, score as recovered

---

### Case Type 5: High Return Rate + Moderate Frequency (2 cases)

**Profile:** These customers place orders regularly (frequency ≥ 3) but return more than 40% of what they buy. Standard RFM assigns decent F and M scores, but net revenue is much lower.

**Why ambiguous:** A blanket retention discount for these customers may increase returns, not revenue. They might be "try-before-you-buy" shoppers or have size/fit issues.

**Recommended action:**
- Analyse which product categories they return (likely Skincare or Haircare — harder to fit remotely)
- Send a "personalised skin/hair type quiz" to improve fit before next purchase
- Include detailed product guides in post-purchase email
- Consider limiting free returns policy for this segment (only after consultation)
- Do NOT send discount campaigns — risk of increasing return volume

---

*Note: All 10 customer IDs and detailed feature values are in `outputs/manual_review_cases.csv`.*
