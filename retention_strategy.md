# Retention Strategy by RFM Segment
## D2C Personal Care Brand — Customer Retention Playbook

**Based on:** RFM scores + support ticket signals + campaign engagement + 90-day web sessions  
**Snapshot Date:** 2024-06-30

---

## Segment Definitions & Retention Actions

### 1. Champions
**Profile:** R≥4, F≥4, M≥4 | Recent, frequent, high-spend  
**Churn Risk:** Low  
**Business Value:** ~45% of total revenue from ~22% of customers  

**Action:** Reward & Advocate  
- Invite to exclusive VIP beta / early product launches
- Personalised "thank you" with loyalty points multiplier (3×)
- Referral programme: "Give ₹200, Get ₹200"
- No discount — they don't need one, and it devalues the brand for your best customers

**Metric to track:** Referral conversion rate, NPS score

---

### 2. Loyal Customers
**Profile:** R≥3, F≥3, M≥3 | Regular, consistent spenders  
**Churn Risk:** Low-Medium  
**Business Value:** ~28% of total revenue  

**Action:** Upsell & Deepen  
- Cross-category bundle offers (e.g., Skincare + Haircare combo at 8% off)
- Loyalty points multiplier during low-activity months
- Personalised "based on your last purchase" recommendations
- Tier upgrade nudge: "You're 2 orders away from Gold"

**Metric to track:** Average order value growth, category diversity

---

### 3. Recent Customers
**Profile:** R≥4, F≤2 | Just purchased, habit not yet formed  
**Churn Risk:** High (one-purchase dropout risk)  
**Business Value:** Low currently, high potential  

**Action:** Activate — Form the Habit  
- Day 7 post-purchase: Product usage tips email (builds attachment)
- Day 21: First repurchase offer — 10% off second order
- Day 45: Social proof email — "Customers who bought X also loved Y"
- Do NOT send discount before Day 14 — prime window for organic repurchase

**Metric to track:** Day-30 repurchase rate

---

### 4. Potential Loyalists
**Profile:** R≥3, F≤2, M≥2 | Moderate spend, low frequency  
**Churn Risk:** Medium  
**Business Value:** Medium — could become Loyal if converted  

**Action:** Nurture  
- Onboarding email sequence: product education + category expansion
- 2nd purchase incentive: 10% off (only if Day 30+ since last order)
- Wishlist abandonment reminder

**Metric to track:** Frequency progression, session-to-purchase rate

---

### 5. Needs Attention
**Profile:** R=3, F=2, M=2 | Mid-tier engagement, slowing  
**Churn Risk:** Medium-High  
**Business Value:** Medium  

**Action:** Re-engage Before It's Too Late  
- "We've noticed you've been busy" personalised email
- Curated product recommendations based on past category
- Limited-time bundle (no blanket discount — personalise the offer)
- Push notification if mobile app user (63% mobile share!)

**Metric to track:** Reactivation within 30 days of campaign

---

### 6. At Risk
**Profile:** R≤2, F≥3, M≥3 | Was loyal, now lapsing  
**Churn Risk:** Very High  
**Business Value:** HIGH — these were good customers  

**Action:** Win-Back with a Compelling Offer  
- Win-back campaign with 15% discount (time-limited: 7 days)
- Subject line: "It's been a while — here's something for you, [Name]"
- If no response in 7 days: send a CSAT survey ("Was something wrong?")
- Resolve any open support tickets BEFORE sending

**Metric to track:** Win-back conversion rate, revenue recovered

---

### 7. Can't Lose Them
**Profile:** R≤2, F≥2, M≥2 | High historical value, now disengaged  
**Churn Risk:** Critical  
**Business Value:** HIGHEST at-risk revenue group  

**Action:** Urgent High-Value Recovery  
- Personal outreach from Customer Success team (not automated email)
- 20% personalised discount OR free product sample with order
- Dedicated customer success rep assigned for 30 days
- If no response after 2 attempts: escalate to "save" programme

**Metric to track:** % recovered, revenue saved vs cost of intervention

---

### 8. Hibernating
**Profile:** R≤2, F≤2 | Low engagement, small spend, sporadic  
**Churn Risk:** High, but low value at risk  
**Business Value:** Low  

**Action:** Light-Touch Seasonal Nudge  
- Quarterly seasonal campaigns only (festival sale, new collection)
- New product launch announcement — "You might have missed this"
- No discounts — ROI doesn't justify
- Test batch of 100 first; measure response before scaling

**Metric to track:** Click-through rate on nudge campaigns

---

### 9. Lost
**Profile:** R=1, F≤1 | Deep dormancy, minimal spend  
**Churn Risk:** Essentially churned  
**Business Value:** Very Low  

**Action:** Last Chance Then Suppress  
- One final "We've missed you — here's 10% off your next order" email
- If no engagement in 30 days: unsubscribe from active campaigns
- Retain in database for analytics; do not waste campaign budget
- Investigate: are these acquisition-channel failures?

**Metric to track:** Last-chance response rate; if <1%, suppress entire cohort

---

## Budget Prioritisation

With a constrained campaign budget (e.g., enough to reach 500 customers at ₹50/customer = ₹25,000):

| Priority | Segment | Why | Budget Allocation |
|---|---|---|---|
| 🔴 1st | Can't Lose Them | Highest LTV at risk, personal outreach | 30% |
| 🔴 2nd | At Risk | Were loyal — 15% offer cost-justified | 30% |
| 🟡 3rd | Needs Attention | Medium cost, moderate recovery likely | 20% |
| 🟡 4th | Recent Customers | Low cost, high lifetime value ahead | 15% |
| 🟢 5th | Hibernating | Test batch only | 5% |
| ❌ Skip | Champions | No discount; reward only | Use loyalty budget |
| ❌ Skip | Lost | Last-chance email only (near-zero cost) | Email only |

---

## Non-RFM Signal Integration

Two additional signals were incorporated:

1. **Support Ticket Count + Satisfaction Score:** Segments with high unresolved tickets receive human CS outreach before any automated campaign. Sending a discount to an unhappy customer backfires.

2. **90-Day Web Sessions:** Active web browsers in otherwise dormant RFM segments (e.g., Hibernating + high sessions) are prioritised for "curious but not converting" offers — these customers intend to purchase but have a conversion barrier.

---

*Strategy reviewed: July 2024. Recommend quarterly re-segmentation.*
