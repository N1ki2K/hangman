# Edge Case Handling & Dynamic Content Management

## Executive Summary
This document addresses critical edge cases that can disrupt the guest booking journey: seasonal promotions, sudden inventory changes, facility maintenance, and system failures. Each scenario includes detection mechanisms, user communication strategies, and graceful fallback options to maintain conversion rates.

---

## 1. Seasonal Promotions & Campaigns

### 1.1 Promotional Architecture

**Challenge:**
- Promotions change frequently (weekly/monthly)
- Multiple concurrent offers (Spring Sale + Loyalty Member Discount)
- Need to update across site without breaking navigation

**Solution: Modular Promotion System**

**Promotion Types:**

**Type 1: Site-Wide Banners (Homepage Hero)**
```
┌──────────────────────────────────────────────┐
│  🌸 SPRING ESCAPE SALE                       │
│  Save 25% on Weekend Stays | Mar 1-31        │
│  [Book Now] [Terms & Conditions]      [✕]    │
└──────────────────────────────────────────────┘
```

**Implementation:**
- **CMS Field:** `promotionalBanner` (global setting)
- **Properties:**
  - `enabled`: Boolean (true/false)
  - `startDate`: 2026-03-01
  - `endDate`: 2026-03-31
  - `message`: "Spring Escape Sale - Save 25%..."
  - `ctaText`: "Book Now"
  - `ctaLink`: "/offers/spring-sale"
  - `dismissible`: true (user can close)

**Auto-Scheduling:**
- Banner appears/disappears based on date range
- No manual intervention needed (reduces human error)

**Type 2: Category-Specific Offers (Room Pages)**
```
Example: Executive Suites page

┌──────────────────────────────────────────────┐
│  💼 BUSINESS TRAVELER SPECIAL                │
│  Book 3+ nights in Executive Suites:         │
│  • Complimentary breakfast                   │
│  • Free high-speed WiFi upgrade              │
│  • Late checkout (2pm)                       │
│  Valid: Jan 15 - Feb 28, 2026                │
│  [View Availability]                         │
└──────────────────────────────────────────────┘
```

**Implementation:**
- **CMS Field:** `promotions` (array, attached to room category)
- Displayed conditionally on room detail pages
- Can stack with site-wide offers (show both)

**Type 3: Dynamic Pricing Badges**
```
┌──────────────────────────────────────┐
│  Deluxe Room - City View             │
│  [Image]                             │
│  📌 FLASH SALE: 20% Off Tonight Only │
│  Was: $400/night  Now: $320/night    │
│  [Book Now]                          │
└──────────────────────────────────────┘
```

**Implementation:**
- **Data Source:** Revenue Management System (RMS) API
- Real-time pricing updates
- Badge triggers when discount > 15%

### 1.2 Promotion Prioritization Logic

**Scenario: Multiple Offers Apply**

**User Qualifications:**
- Loyalty Member (10% discount)
- Spring Sale (25% off weekends)
- Booking 5+ nights (Extended Stay: 15% off)

**Hierarchy (Best Rate Wins):**
1. Check all applicable promotions
2. Calculate final price for each
3. Auto-apply best rate
4. Display: "You're saving $250 with our Spring Sale"
5. Show other offers: "As a loyalty member, you also earn 2X points"

**Code Logic Example:**
```javascript
function calculateBestRate(baseRate, applicablePromotions) {
  let bestRate = baseRate;
  let appliedPromo = null;

  applicablePromotions.forEach(promo => {
    const discountedRate = applyDiscount(baseRate, promo);
    if (discountedRate < bestRate) {
      bestRate = discountedRate;
      appliedPromo = promo;
    }
  });

  return { bestRate, appliedPromo };
}
```

### 1.3 Promotion Expiration Handling

**Edge Case 1: User Starts Booking Before Expiration, Completes After**

**Scenario:**
- User adds room to cart at 11:50 PM (promotion ends 11:59 PM)
- Completes checkout at 12:05 AM (promotion expired)

**Solution:**
- **Grace Period:** Extend promotion 30 minutes after end time (for in-progress bookings)
- **Session Lock:** Reserve promo rate for 15 minutes once booking started
- **Transparent Communication:**
  > "⏰ Your promotional rate is reserved for 12 more minutes. Complete booking to lock in this price."

**Edge Case 2: Promo Code Entered After Rate Selection**

**Scenario:**
- User selects room at $400/night
- Enters promo code "SAVE20" at checkout
- Code valid for 20% off → New rate: $320/night

**Solution:**
- **Dynamic Price Update:** Recalculate total in real-time
- **Visual Feedback:**
  ```
  Room Rate:        $400/night
  Promo (SAVE20):   -$80/night
  ─────────────────
  New Rate:         $320/night
  Total (2 nights): $640
  ```
- **Validation:** Check promo code against database
  - ✅ Valid → Apply discount
  - ❌ Invalid → "This code is not valid for your selected dates"
  - ⚠️ Expired → "This code expired on [date]. View current offers."

### 1.4 Seasonal Content Swaps

**Dynamic Homepage Hero (Based on Season/Event):**

**Spring (Mar-May):**
- Hero Image: Garden in bloom
- Headline: "Spring Awakening in [City]"
- CTA: "Explore Spring Packages"

**Summer (Jun-Aug):**
- Hero Image: Rooftop pool, sunset
- Headline: "Your Urban Summer Escape"
- CTA: "Book Summer Getaway"

**Fall (Sep-Nov):**
- Hero Image: Cozy lobby fireplace
- Headline: "Fall into Luxury"
- CTA: "View Autumn Offers"

**Winter (Dec-Feb):**
- Hero Image: Holiday decorations
- Headline: "Celebrate the Season in Style"
- CTA: "Holiday Packages"

**Event-Driven Overrides:**
- **New Year's Eve (Dec 30-Jan 1):** NYE Gala promotion
- **Valentine's Day (Feb 10-15):** Romance packages
- **Local Events:** Convention season, sports championships

**Implementation:**
- **CMS:** Content scheduling (auto-publish on date)
- **Fallback:** If no seasonal content, show default year-round hero

---

## 2. Inventory Changes & Availability

### 2.1 Real-Time Inventory Synchronization

**Challenge:**
- Room sold on OTA (Booking.com) while guest browsing hotel website
- Guest proceeds to checkout → room no longer available

**Solution: Multi-Channel Inventory Sync**

**Architecture:**
```
┌─────────────────────────────────────────────────┐
│ CENTRAL PROPERTY MANAGEMENT SYSTEM (PMS)       │
│ - Single source of truth for inventory         │
│ - Real-time availability tracking               │
└────────────┬────────────────────────────────────┘
             │
        ┌────┴────┬─────────┬──────────┐
        │         │         │          │
    ┌───▼──┐  ┌──▼──┐  ┌───▼───┐  ┌──▼────┐
    │Hotel │  │ OTA │  │ OTA 2 │  │ GDS   │
    │ Site │  │  #1 │  │       │  │       │
    └──────┘  └─────┘  └───────┘  └───────┘
```

**Sync Frequency:**
- **Ideal:** Real-time (via webhooks)
- **Minimum:** Every 5 minutes (polling)
- **Booking Widget:** Check availability before allowing add-to-cart

**API Check Flow:**
```
1. User selects dates + room type → Client-side AJAX request
2. Server queries PMS API: "Is this room available?"
3. Response:
   - ✅ Available → Allow booking, reserve for 15 min
   - ❌ Sold Out → Show "No Availability" + alternatives
   - ⚠️ Last Room → Show scarcity message
```

### 2.2 Overbooking Scenarios

**Edge Case: All Rooms Sold, But Booking Engine Still Shows Availability**

**Causes:**
- Sync delay (API lag)
- Manual reservation (phone booking not yet in system)
- Group block allocation

**Prevention:**
- **Buffer Inventory:** Hold 1-2 rooms as "emergency reserve" (not bookable online)
- **Real-Time Checks:** Validate availability at each booking step (not just initial search)

**Mitigation (If Overbooking Occurs):**
1. **Immediate Notification:** Alert revenue manager + front desk
2. **Guest Communication (Within 1 hour):**
   > "We sincerely apologize, but due to a system error, we're unable to accommodate your reservation. We're offering:
   > - Full refund (immediate)
   > - Complimentary stay at our partner hotel (equal or higher tier)
   > - $200 credit for future stay at our property"
3. **Root Cause Analysis:** Investigate sync failure, fix integration

### 2.3 Sold-Out Alternatives (UX Design)

**Scenario: User searches dates, preferred room sold out**

**Option 1: Show Alternative Room Types**
```
┌─────────────────────────────────────────────┐
│ ❌ Deluxe Rooms - Sold Out                  │
│                                             │
│ ✅ Available Alternatives:                  │
│                                             │
│ ┌─────────────────────────────────────────┐ │
│ │ Executive Suite                         │ │
│ │ Similar to Deluxe, but with extra space │ │
│ │ From $550/night                         │ │
│ │ [View Details] [Book Now]               │ │
│ └─────────────────────────────────────────┘ │
│                                             │
│ ┌─────────────────────────────────────────┐ │
│ │ Junior Suite                            │ │
│ │ Great for extended stays                │ │
│ │ From $500/night                         │ │
│ │ [View Details] [Book Now]               │ │
│ └─────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

**Option 2: Suggest Nearby Dates**
```
┌──────────────────────────────────────────────┐
│ No Deluxe Rooms available Mar 15-17, 2026   │
│                                              │
│ Try these nearby dates:                      │
│ • Mar 12-14 (3 days earlier) - Available    │
│ • Mar 18-20 (1 day later) - Available       │
│ • Mar 22-24 (1 week later) - Available      │
│                                              │
│ [Check These Dates] [Notify Me if Available]│
└──────────────────────────────────────────────┘
```

**Option 3: Waitlist Notification**
```
┌──────────────────────────────────────────────┐
│ 📧 Get Notified if This Room Becomes Available│
│                                              │
│ Email: [___________________________]         │
│ Phone (SMS): [_____________________]         │
│                                              │
│ We'll alert you within 24 hours if there's  │
│ a cancellation for your dates.               │
│                                              │
│ [Join Waitlist]                              │
└──────────────────────────────────────────────┘
```

### 2.4 Dynamic Inventory Messaging

**High Availability (>20 rooms):**
> "✅ Great choice! We have plenty of availability for your dates."

**Medium Availability (5-20 rooms):**
> "⚠️ Popular dates! 12 guests are viewing this room type."

**Low Availability (1-4 rooms):**
> "🔥 Only 3 rooms left at this rate. Book now to secure your stay."

**Last Room:**
> "⏰ This is the last available room for your dates. Complete booking in the next 10 minutes to reserve."

**Sold Out:**
> "❌ This room type is fully booked. View similar rooms or try different dates."

---

## 3. Facility Maintenance & Service Disruptions

### 3.1 Planned Maintenance Communication

**Scenario: Pool Closed for Renovation (Mar 1-31)**

**Communication Strategy:**

**1. Pre-Booking Disclosure (Booking Widget):**
```
┌───────────────────────────────────────────────┐
│ ⚠️ MAINTENANCE NOTICE                         │
│ Our outdoor pool will be closed for renovation│
│ from March 1-31, 2026.                        │
│ The fitness center and spa remain open.       │
│ [Learn More]                          [Close] │
└───────────────────────────────────────────────┘
```

**2. Affected Pages:**
- Homepage (banner notification)
- Spa & Wellness page (prominent alert)
- Booking confirmation email (under "Important Info")
- Pre-arrival email (reminder)

**3. Compensation (Optional but Recommended):**
- Offer spa credit ($50) for guests affected
- Highlight alternative amenities (fitness center, nearby pools)

**Booking Widget Logic:**
```javascript
if (selectedDates.overlap(maintenancePeriod)) {
  showMaintenanceAlert({
    facility: "Outdoor Pool",
    dates: "Mar 1-31, 2026",
    compensation: "$50 spa credit",
    alternatives: "Fitness center, rooftop relaxation area"
  });
}
```

### 3.2 Emergency Closures (Unplanned)

**Scenario: Restaurant Closed Due to Kitchen Equipment Failure**

**Immediate Actions (Within 1 Hour):**

**1. Update Website:**
- Add banner to Dining page: "⚠️ [Restaurant Name] temporarily closed for equipment repair. Expected reopening: [Date]. Room service and our rooftop bar remain open."
- Remove "Book Table" CTA (disable reservations)

**2. Contact Affected Guests:**
- Email all guests with reservations: "We apologize, but [Restaurant] is temporarily closed. We've secured a table for you at [Partner Restaurant] or can offer complimentary room service."

**3. Offer Alternatives:**
- Partner restaurant vouchers
- In-room dining credit
- Free breakfast (if dinner venue closed)

**CMS Emergency Toggle:**
```json
{
  "facility": "Signature Restaurant",
  "status": "closed",
  "reason": "Equipment maintenance",
  "expectedReopening": "2026-03-18",
  "alternatives": [
    "24/7 room service",
    "Rooftop Bar (full menu)",
    "Partner restaurant voucher"
  ],
  "compensation": "$75 dining credit",
  "showOnWebsite": true
}
```

**Dynamic UI Update:**
- Dining page hero image: Overlay "Temporarily Closed" badge
- Remove call-to-action buttons
- Add "View Alternatives" button

### 3.3 Room-Specific Issues (Last-Minute Changes)

**Scenario: Guest Booked Room 1205, But Pipe Burst (Day Before Arrival)**

**Workflow:**

**1. Identify Alternative Room:**
- Same category (Executive Suite)
- Same or better view
- Same or higher floor

**2. Guest Notification (Email + Phone):**
> "Hello [Guest Name],
>
> Due to an unexpected maintenance issue, we've moved your reservation to Room 1407, an Executive Corner Suite on a higher floor with enhanced city views. This is a complimentary upgrade at no additional cost.
>
> If you have any concerns, please call us at [phone]. We apologize for any inconvenience and look forward to welcoming you tomorrow.
>
> Warm regards,
> [Manager Name]"

**3. Compensation:**
- Automatic upgrade (if available)
- Welcome amenity ($50 value)
- Late checkout (if requested)

**PMS Integration:**
- Mark Room 1205 as "Out of Order" (blocks future bookings)
- Auto-reassign guest to alternative room
- Trigger notification workflow

### 3.4 Weather-Related Disruptions

**Scenario: Hurricane Warning (3 Days Out)**

**Guest Options:**

**Option 1: Flexible Cancellation**
- Waive cancellation fees (even for non-refundable rates)
- Full refund or credit for future stay

**Option 2: Postpone Stay**
- Rebook for later dates (no rate increase)
- Hold promotional rate if originally applied

**Option 3: Proceed with Stay**
- Confirm hotel operations (generator, supplies)
- Outline safety protocols

**Website Banner:**
```
┌─────────────────────────────────────────────────┐
│ 🌀 WEATHER ADVISORY                             │
│ Hurricane [Name] approaching [City]. Your safety│
│ is our priority. [View Policy] [Contact Us]     │
└─────────────────────────────────────────────────┘
```

**Email to Affected Guests (2-3 Days Before Arrival):**
> "Dear [Guest],
>
> We're monitoring Hurricane [Name] closely. Here are your options:
> 1. **Cancel:** Full refund, no penalties
> 2. **Reschedule:** Transfer to any future date (same rate)
> 3. **Keep Reservation:** We're fully prepared with backup power and supplies
>
> Reply or call [phone] by [date] to choose. We're here to help.
>
> Stay safe,
> [Hotel Team]"

---

## 4. System Failures & Technical Issues

### 4.1 Booking Engine Downtime

**Edge Case: PMS or Payment Gateway Offline**

**Detection:**
- **Health Checks:** Ping PMS API every 60 seconds
- **If Failure:** Switch to fallback mode

**Fallback Mode UI:**
```
┌────────────────────────────────────────────────┐
│ 🔧 BOOKING TEMPORARILY UNAVAILABLE             │
│                                                │
│ We're experiencing technical difficulties.     │
│ To complete your booking:                      │
│                                                │
│ 📞 Call: +1 (555) 123-4567 (24/7)             │
│ 📧 Email: reservations@hotelname.com          │
│ 💬 Live Chat: [Start Chat]                    │
│                                                │
│ We apologize for the inconvenience and will    │
│ honor any current promotional rates.           │
└────────────────────────────────────────────────┘
```

**Backend Actions:**
1. **Log Incident:** Alert DevOps team (Slack, PagerDuty)
2. **Disable Booking Widget:** Show contact options instead
3. **Status Page:** Update status.hotelname.com (if exists)
4. **Resolution:** Once PMS back online, re-enable widget
5. **Post-Mortem:** Investigate cause, prevent future occurrences

**SLA Target:**
- Booking engine uptime: 99.9% (max 8.76 hours downtime/year)
- Resolution time: <30 minutes (critical), <2 hours (non-critical)

### 4.2 Payment Processing Errors

**Scenario: Guest's Card Declined**

**Error Message (User-Friendly):**
```
┌────────────────────────────────────────────────┐
│ ❌ PAYMENT DECLINED                            │
│                                                │
│ Your payment could not be processed.           │
│                                                │
│ Possible reasons:                              │
│ • Insufficient funds                           │
│ • Card expired                                 │
│ • Billing address mismatch                     │
│                                                │
│ Please try:                                    │
│ • A different card                             │
│ • Updating your billing info                   │
│ • Contacting your bank                         │
│                                                │
│ [Try Another Card] [Contact Support]           │
└────────────────────────────────────────────────┘
```

**NEVER Display:**
- Raw error codes ("Error 4532: INSUFFICIENT_FUNDS")
- Bank-specific details (PCI compliance)

**Support Options:**
- Live chat (immediate help)
- Phone reservations (alternative payment method)
- Hold reservation for 30 minutes (grace period)

### 4.3 Session Expiration (Cart Abandonment)

**Edge Case: User's Booking Session Times Out (30 Min Idle)**

**Warning (5 Minutes Before Expiration):**
```
┌────────────────────────────────────────────────┐
│ ⏰ YOUR SESSION WILL EXPIRE IN 5 MINUTES       │
│ Click below to continue your booking.          │
│ [Continue Booking]                    [Dismiss]│
└────────────────────────────────────────────────┘
```

**Post-Expiration:**
```
┌────────────────────────────────────────────────┐
│ 🕐 YOUR SESSION HAS EXPIRED                    │
│                                                │
│ Your reservation was not completed.            │
│ The room you selected may still be available.  │
│                                                │
│ [Start New Booking] [Recover Cart]             │
└────────────────────────────────────────────────┘
```

**"Recover Cart" Functionality:**
- Store cart data in database (not just cookies)
- Allow user to resume if room still available
- If sold out: Suggest alternatives

---

## 5. Regulatory & Compliance Edge Cases

### 5.1 Rate Parity Violations

**Challenge:**
- OTA shows lower rate than hotel website (violates rate parity)
- Guest screenshots lower rate, demands price match

**Detection:**
- **Rate Shopping Tools:** Monitor OTA pricing daily
- **Alert System:** Notify revenue manager if discrepancy detected

**Resolution:**
1. **Investigate:** Verify if OTA rate is legit (not a flash sale or error)
2. **Escalate:** Contact OTA to correct pricing
3. **Guest Communication:** Honor best rate guarantee
   > "Thank you for bringing this to our attention. We'll match the lower rate plus give you an additional 10% off (per our Best Rate Guarantee)."

### 5.2 Accessibility Compliance (ADA/WCAG)

**Edge Case: Accessible Room Sold to Non-Disabled Guest**

**Problem:**
- Limited accessible inventory (5 rooms)
- Guest who doesn't need accessibility books one
- Guest with disability arrives → no accessible rooms left

**Prevention:**
1. **Booking Widget Question:**
   > "Do you require an accessible room? [Yes] [No]"
2. **If "No":** Hide accessible rooms from search (unless all others sold out)
3. **If "Yes":** Prioritize accessible room assignment

**Fallback (If Sold to Non-Disabled Guest):**
- Contact non-disabled guest: "We have a situation where a guest with a disability needs your room type. Can we offer you an upgrade to an Executive Suite at no extra charge?"
- 90% of guests accept upgrade (data from industry)

### 5.3 Privacy & Data Protection (GDPR/CCPA)

**Edge Case: Guest Requests Data Deletion Mid-Booking**

**Workflow:**
1. **Guest Submits Request:** "Delete all my data"
2. **Check for Active Bookings:**
   - If booking exists → "We need to retain your data for this reservation. After checkout, we'll delete per your request."
3. **Post-Stay Deletion:**
   - Remove from marketing lists (immediate)
   - Delete PII after legal retention period (7 years for financial records)

**Cookie Consent (EU Visitors):**
```
┌────────────────────────────────────────────────┐
│ 🍪 COOKIE NOTICE                               │
│ We use cookies to enhance your experience.     │
│ [Accept All] [Reject Non-Essential] [Settings] │
└────────────────────────────────────────────────┘
```

---

## 6. Multi-Language & Currency Edge Cases

### 6.1 Language Switching Mid-Booking

**Scenario: User starts booking in English, switches to Spanish**

**Expected Behavior:**
- Preserve cart contents (dates, room, add-ons)
- Translate UI (buttons, labels, descriptions)
- Keep pricing in selected currency (or convert)

**Implementation:**
- **Session Persistence:** Store cart in database (not just cookies)
- **URL Parameter:** `/es/book?sessionId=abc123`
- **Translations:** Pre-translated static content (not machine translation)

### 6.2 Currency Conversion (Real-Time)

**Scenario: User from UK views pricing (defaults to USD), wants GBP**

**Currency Selector (Top Right):**
```
┌──────────────────┐
│ USD ▼            │
│ ├─ USD           │
│ ├─ EUR           │
│ ├─ GBP ✓         │
│ ├─ JPY           │
│ └─ CNY           │
└──────────────────┘
```

**Conversion Display:**
```
Executive Suite
£445/night (approx. $550 USD)
*Exchange rates updated daily
```

**Important:**
- Charge in hotel's base currency (USD) to avoid FX fees
- Show converted price as estimate (not guaranteed)
- Disclaimer: "Final charge in USD. FX rates may vary."

---

## 7. User Journey Preservation Strategies

### 7.1 Breadcrumb Navigation (For Multi-Step Processes)

**Visual Indicator:**
```
Home > Rooms > Executive Suite > Booking > Guest Details > Payment
                                  ━━━━━━━
                             (Current Step)
```

**Rules:**
- Always show current step
- Allow backward navigation (to previous step)
- Don't allow skipping steps (linear flow)

### 7.2 Exit-Intent on Errors (Not Just Promotions)

**Trigger:** User encounters error (payment failed, room sold out)
**Action:** Show helpful exit popup (not discount)

```
┌────────────────────────────────────────────────┐
│ 😟 NEED HELP?                                  │
│                                                │
│ Our reservations team is available 24/7:       │
│ 📞 +1 (555) 123-4567                           │
│ 💬 Start Live Chat                             │
│                                                │
│ [Talk to Someone] [Close]                      │
└────────────────────────────────────────────────┘
```

### 7.3 Progress Saving (Long Booking Forms)

**Auto-Save Functionality:**
- Save form data every 30 seconds (local storage + backend)
- On return: "Welcome back! Continue where you left off?" [Resume] [Start Over]

**Email Link (Optional):**
- "Save this booking and return later"
- Sends email with unique link: "Resume your booking: [link]"

---

## 8. Monitoring & Alerting System

### 8.1 Real-Time Alerts (For Site Administrators)

**Alert Triggers:**

**Critical (Immediate Response - <5 Min):**
- 🔴 Booking engine down (PMS API timeout)
- 🔴 Payment gateway failure (100% card declines)
- 🔴 Website down (500 errors spiking)

**High Priority (Response - <30 Min):**
- 🟠 Inventory sync delay (OTA not updating)
- 🟠 Slow page load (Core Web Vitals failing)
- 🟠 Abandoned cart spike (>50% in 1 hour)

**Medium Priority (Response - <2 Hours):**
- 🟡 Review alert (1-star review posted)
- 🟡 Form submission errors (contact form failing)
- 🟡 Broken links detected (404 errors)

**Alert Channels:**
- Slack/Teams (instant notification)
- PagerDuty (escalation for critical)
- Email (summary digest for medium priority)

### 8.2 Analytics Dashboard (Weekly Review)

**Key Metrics:**

**Traffic:**
- Unique visitors (trend: up/down?)
- Bounce rate (target: <40%)
- Top landing pages

**Booking Funnel:**
- Conversion rate by step (where are drop-offs?)
- Cart abandonment rate (target: <35%)
- Average booking value (ABV)

**Technical:**
- Page load speed (Core Web Vitals)
- API uptime (PMS, payment gateway)
- Error rate (JS errors, server errors)

**Content Performance:**
- Top room categories viewed
- Blog traffic (SEO impact)
- Promotion CTR (click-through rate)

---

## 9. Edge Case Testing Protocol

### 9.1 QA Checklist (Before Each Promotion Launch)

**Test Scenarios:**

**✅ Promotion Visibility:**
- [ ] Banner appears on homepage at correct time
- [ ] Banner disappears after end date
- [ ] Promo code validation works (valid/invalid/expired)

**✅ Booking Flow:**
- [ ] Room availability updates in real-time
- [ ] Sold-out rooms show alternatives
- [ ] Payment processing (test cards: success, decline, fraud)

**✅ Edge Cases:**
- [ ] Session expiration warning appears (25 min mark)
- [ ] Cart recovery works after expiration
- [ ] Language switching preserves cart
- [ ] Currency conversion displays correctly

**✅ Mobile:**
- [ ] All features work on iOS Safari, Android Chrome
- [ ] Touch targets minimum 44×44px
- [ ] Forms easy to complete (no zoom-in required)

**✅ Accessibility:**
- [ ] Screen reader announces all content
- [ ] Keyboard navigation works (tab order logical)
- [ ] Color contrast meets WCAG AA standards

### 9.2 Load Testing (Peak Traffic Scenarios)

**Simulate:**
- **Black Friday Sale:** 10,000 concurrent users
- **Flash Sale:** 500 bookings in 1 hour
- **DDoS Attack:** Abnormal traffic patterns

**Tools:**
- Apache JMeter (load simulation)
- New Relic (performance monitoring)
- Cloudflare (DDoS protection)

**Success Criteria:**
- Site remains responsive (<3s page load)
- No booking errors (100% success rate)
- Auto-scaling triggers (add servers as needed)

---

## 10. Contingency Plans

### 10.1 Total Website Failure

**Backup Plan:**

**1. Static Landing Page (Hosted on Separate Server):**
- URL: fallback.hotelname.com
- Content: Hotel phone, email, apology message
- Updates: Estimated resolution time

**2. Social Media:**
- Post on Twitter, Facebook: "We're experiencing technical difficulties. Call us to book: [phone]"

**3. Email Campaign:**
- Send to recent site visitors: "Book by phone and receive 10% off"

**4. OTA Reliance:**
- Ensure OTA listings active (backup revenue stream)

### 10.2 Negative PR Crisis (Service Failure Goes Viral)

**Scenario: Guest posts viral video of service failure**

**Immediate Actions (Within 2 Hours):**
1. **Acknowledge:** Respond on same platform (Twitter, TikTok)
   > "We sincerely apologize for this experience. This does not reflect our standards. Our GM is reaching out directly to make this right."
2. **Resolve:** Contact guest privately, offer compensation
3. **Update Website:** (If needed) Homepage banner addressing issue
4. **Monitor:** Track sentiment, respond to all comments

---

## Conclusion

This edge case framework ensures **continuity of the guest journey** even when systems fail, inventory changes, or unexpected events occur. The key principles:

1. **Transparency:** Always inform guests of issues upfront
2. **Alternatives:** Offer solutions, not dead ends
3. **Automation:** Use technology to detect and resolve issues
4. **Human Touch:** Escalate complex cases to staff (not bots)
5. **Recovery:** Turn negatives into positives (compensation, upgrades)

**Implementation Priority:**
- **Month 1:** Inventory sync, real-time availability
- **Month 2:** Promotional system, session management
- **Month 3:** Maintenance protocols, alert system
- **Ongoing:** Continuous testing, refinement

---

**Next Document:** SPA vs Multi-Page Architecture Critical Analysis

**Document Version:** 1.0
**Last Updated:** 2026-01-14
