# Breezy HubSpot Integration - Proof of Concept

## Project Overview

This proof-of-concept demonstrates how Breezy, a smart home thermostat company, can integrate their customer platform with HubSpot using a dual-pipeline architecture. The POC showcases:

- Contact syncing from Breezy's platform to HubSpot
- Dual-pipeline deal management for trials and active subscriptions
- AI-powered features for trial limit enforcement and upsell recommendations
- Multi-device customer tracking for expansion opportunities

**Business Context:** Breezy sells smart thermostats ($299) with a companion SaaS subscription "Breezy Premium" ($9.99/month or $99/year). Their marketing team needs unified customer data in HubSpot to run targeted campaigns and track subscription conversions.

---

## Setup Instructions

### Prerequisites

- Node.js (v14 or higher) - [Download](https://nodejs.org/)
- A HubSpot account (free tier works)
- An Anthropic API account (free tier available)
- Git

### Step 1: Clone the Repository

```bash
git clone [your-repo-url]
cd breezy-hubspot-integration
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Configure HubSpot Access

1. Log into your HubSpot account
2. Navigate to: Settings → Integrations → Private Apps
3. Click "Create private app"
4. Name it: "Breezy Integration POC"
5. Under Scopes, enable:
   - crm.objects.contacts.read
   - crm.objects.contacts.write
   - crm.objects.deals.read
   - crm.objects.deals.write
6. Click "Create app" and copy your access token

### Step 4: Configure Environment Variables

1. Copy the example environment file:

```bash
cp .env.example .env
```

2. Edit .env and add your tokens:

```
HUBSPOT_ACCESS_TOKEN=your_hubspot_token_here
ANTHROPIC_API_KEY=your_anthropic_key_here
```

### Step 5: Start the Application

```bash
npm start
```

You should see: `Server running on http://localhost:3001`

### Step 6: Open the Dashboard

Open your browser to: http://localhost:3001

---

## Testing the Integration Flow

### Test 1: Create a New Customer

1. Fill out the "Add New Customer" form
2. Enter: firstname, lastname, email, number of thermostats owned
3. Click "Sync Customer to HubSpot"
4. Verify the contact appears in the table below
5. Check your HubSpot portal to confirm

### Test 2: Create a Trial Deal

1. Click on a contact in the table to copy their Contact ID
2. In the "Create Deal" form:
   - Select Pipeline: "Breezy Premium Trials"
   - Select Deal Type: "Free Trial (30 days)"
   - Stage will auto-select to "Trial Active"
3. Click "Create Deal"
4. **AI Feature:** If this customer has had 3+ trials, AI will block it with personalized message
5. Verify deal appears in the deals table

### Test 3: Create Active Subscription

1. Select Pipeline: "Active Subscribers"
2. Select Deal Type: "Active - Monthly" or "Active - Annual"
3. Click "Create Deal"
4. Verify subscription appears with renewal date

### Test 4: AI Upsell Recommendation [Planned Feature - Not Built]

1. Find a Monthly subscription deal in the table
2. Click the "🤖 Upsell" button
3. AI analyzes customer profile (location, thermostats owned, tenure)
4. Generates personalized upgrade pitch to Annual plan
5. Shows savings calculation

---

## AI Usage Documentation

### Which AI tools did you use?

**Primary Tool:** Claude

- Used for all coding, architecture design, documentation, and problem-solving
- No other AI tools were used

### What tasks did you use AI for?

#### 1. Learning & Setup (90% AI)

- Understanding Express.js and Node.js patterns
- Troubleshooting environment setup
- Learning HubSpot API authentication
- **Why AI was critical:** I'm a consultant, not a software engineer. AI bridged the technical gap.

#### 2. Frontend Development (85% AI)

- Generated HTML/CSS/JavaScript structure
- Created form validation and API call patterns
- Built loading states and error handling
- **My contribution:** Directed requirements, refined UX, adjusted styling, reorganized layout

#### 3. HubSpot Data Architecture (20% AI)

- AI helped brainstorm additional properties
- Suggested deal pipeline stages
- **I led on:** Object model design, business rationale, strategic trade-offs based on my HubSpot consulting experience

#### 4. AI Feature Design (20% AI)

- AI generated mathematical analysis of upgrade timing
- Helped write API prompts
- **I led on:** Choosing valuable features, UX decisions, business value framing

#### 5. Documentation (60% AI)

- AI generated structure and technical instructions
- **I rewrote:** Business context, strategic rationale, client questions

### What did you learn? What was challenging?

I learned that I shouldn't make the POC more complex than it needs to be because I realized someone might need to run it on their own instance and they would get errors if they don't create a variety of new custom properties and pipelines that I had made in my demo portal.

### How did AI help (or not help)?

**Where AI Was Invaluable:**

- Accelerated learning curve & Boilerplate generation
- Debugging
- Code updates

**Where AI Fell Short:**

- Business strategy
- HubSpot-specific knowledge
- Edge cases
- Architectural decisions

**Honest Assessment:**

- Without AI: 8-10 hours
- With AI: ~2.5 hours
- AI handled "how to code this" grunt work
- I focused on "what should this do and why"
- AI is an accelerator, not a replacement for domain expertise

---

## HubSpot Data Architecture

### Entity Relationship Diagram

[See assets for visual diagram]

### Core Objects & Relationships

#### Contact Object (Standard)

Represents individual customers who purchased thermostats.

**Key Properties:**

- `email` - Unique identifier
- `firstname`, `lastname` - Customer name
- `phone`, `address` - Contact info
- `thermostats_owned` - Number of devices (custom property)
- `lifecyclestage` - Customer journey stage

**Why this structure:** Email as unique ID handles individual customers. Custom thermostats_owned property identifies expansion opportunities.

#### Deal Object (Standard)

Represents either trial attempts OR active subscriptions depending on pipeline.

**Key Properties:**

- `dealname` - Descriptive name
- `amount` - $0 (trial), $9.99 (monthly), $99 (annual)
- `dealstage` - Current pipeline stage
- `pipeline` - "Breezy Premium Trials" or "Active Subscribers"
- `subscription_type` - Trial, Monthly, or Annual (custom)
- `subscription_renewal_date` - Next payment/expiration (custom)

**Why this structure:** Dual pipeline separates trial conversion funnel from subscription management.

#### Company Object (Standard) - Optional

For households with multiple thermostats or future B2B expansion.

**Key Properties:**

- `name` - Household/business name
- `total_thermostats` - Aggregate device count
- `total_lifetime_value` - Sum of all subscriptions

**Associations:**

- Contact → Deal (1 to many) - One customer can have multiple trials and subscriptions over time
- Contact → Company (many to 1) - Multiple family members can belong to one household
- Company → Deal (1 to many) - Household can have multiple subscriptions

### Deal Pipeline Architecture

#### Pipeline 1: Breezy Premium Trials

**Purpose:** Track trial conversion attempts (many deals per contact allowed)

**Stages:**

1. **Trial Active** - Customer in 30-day trial period
2. **Trial Ending Soon** - Last 7 days of trial (trigger nurture campaign at day 23)
3. **Closed Won** - Trial converted to paid subscription
4. **Closed Lost** - Trial expired without conversion

**Business Logic:**

- Maximum 3 trials per customer per 12-month period
- AI enforces this limit when creating new trial deals
- Each trial attempt creates a new deal in this pipeline

#### Pipeline 2: Active Subscribers

**Purpose:** Track current subscription status (ONE deal per contact)

**Stages:**

1. **Active - Monthly** - Current monthly subscriber ($9.99/mo)
2. **Active - Annual** - Current annual subscriber ($99/yr)
3. **Renewed** - Successfully renewed (annual subscriptions)
4. **Churned** - Cancelled or failed payment

**Business Logic:**

- Only one deal per contact in this pipeline (may change once assumptions are validated)
- Represents their current subscription state
- `subscription_renewal_date` property tracks when next payment due
- Monthly deals: Renewal date updates monthly
- Annual deals: Renewal date updates annually

**Production Workflow (not in POC):** When a deal in "Breezy Premium Trials" moves to "Closed Won":

1. HubSpot workflow triggers
2. Automatically creates new deal in "Active Subscribers" pipeline
3. Sets stage based on subscription type (Monthly or Annual)
4. Calculates and sets renewal date

### Data Quality Considerations

**Required Fields:**

- Contact: email (enforced as unique)
- Deal: dealname, amount, dealstage, pipeline, subscription_type

**Data Hygiene:**

1. Email validation on contact creation
2. Deduplicate contacts by email before creating
3. Normalize phone numbers to consistent format
4. Validate thermostat counts (1-20 reasonable range)
5. Auto-calculate renewal dates based on subscription type

---

## AI Feature Explanation

### Feature 1: Trial Limit Enforcement & Customized Upsell Communication

**What it does:** When an existing customer attempts to start another trial, AI checks their trial history and either approves or blocks the attempt with a personalized message.

**Why I chose this:**

- Solves real business problem (preventing trial abuse while maintaining good customer experience)
- Shows AI handling rules + personalization (not just one or the other)
- Demonstrates region-aware, device-aware messaging

**How it works:**

1. User creates a deal with type "Free Trial"
2. System checks if contact exists (new customers auto-approved)
3. If existing customer, simulates trial history check (0-3 trials used)
4. Calls Claude API with:
   - Customer name, location, thermostat count
   - Trial history status
   - Regional context
5. AI generates personalized approval or rejection message
6. For multi-device customers at trial limit, AI emphasizes value of paid subscription across all devices

**AI vs Traditional Logic:**

- **Traditional rule:** "If trial_count >= 3, block with generic message"
- **AI enhancement:** Personalized message considers location (climate needs), device count (value calculation), and speaks naturally

### Feature 2: Monthly Upsell Recommendations

**What it does:** For customers on monthly subscriptions, AI analyzes their profile and generates personalized annual upgrade pitches.

**Why I chose this:**

- Direct revenue impact (drives subscription upgrades)
- Demonstrates AI understanding customer lifecycle
- Shows value of multi-device customer segmentation

**How it works:**

1. User clicks "Get Upsell" button for monthly subscriber
2. AI receives:
   - Customer tenure (months subscribed)
   - Location/region
   - Number of thermostats owned
   - Current spending
3. AI generates 2-3 sentence pitch that:
   - Acknowledges their loyalty
   - Frames upgrade based on tenure (month 3-4 = savings, month 7+ = convenience)
   - For multi-device customers, calculates total savings across all devices
   - Includes region-specific value prop (climate control for their area)
4. Displays recommendation with savings calculation

**Business value:**

- Monthly subscriber paying $9.99/mo = $119.88/year
- Annual subscription costs $99/year
- Savings: $20.88 per device per year
- For a 3-device customer: $62.64 annual savings

**AI vs Traditional Logic:**

- **Traditional:** "You could save $20.88 by going annual"
- **AI:** "Hi Sarah! You've been a Premium member in Boston for 5 months now. With winter approaching and 3 thermostats in your home, locking in annual pricing at $99 per device saves you $62.64 total and ensures uninterrupted climate control all season."

---

## Design Decisions

### Technical Choices

#### 1. Dual-Pipeline Architecture

**Decision:** Use two separate pipelines instead of one.

**Rationale:**

- Breezy Premium Trials tracks conversion funnel (many attempts per customer)
- Active Subscribers tracks current state (one deal per customer)
- Separates "trying to convert" from "actively paying"
- Better reporting: Trial conversion rate vs subscription retention rate

**Alternative considered:** Single pipeline with more stages - rejected because it mixes funnel metrics with subscription management.

**Production note:** Would use HubSpot workflow to auto-create Active Subscriber deal when trial converts.

#### 2. Vanilla JavaScript (No Framework)

**Decision:** Built frontend with plain HTML/CSS/JavaScript instead of React.

**Rationale:**

- This is a POC demonstrating API integration patterns
- Breezy's team will build this into their existing platform (likely React/Vue)
- Vanilla JS shows the mechanics clearly without framework complexity
- Faster setup (no build tools, no dependencies)

**Alternative considered:** React - rejected because it adds unnecessary complexity for a 2-hour POC.

#### 3. Frontend-Heavy AI Integration

**Decision:** AI API calls happen directly from browser, not proxied through backend.

**Rationale:**

- Simpler for POC demonstration
- Shows AI integration pattern clearly
- Faster development

**Production note:** Would move AI calls to backend for security (hide API keys) and caching (reduce costs).

#### 4. Simulated Data for AI Context

**Decision:** Simulate "months subscribed" and "trial count" with random numbers.

**Rationale:**

- POC doesn't have historical HubSpot data yet
- Demonstrates what the AI feature would look like with real data
- In production, would query HubSpot deal history

#### 5. Property Selection

**Decision:** Send limited properties now, documented full set needed later.

**Rationale:**

- POC focuses on proving integration patterns work
- Documented complete property list for production
- Easier to add properties later than remove them

### Assumptions About Breezy's Platform

**Assumption 1: Email as Unique Identifier**

- Each customer account has unique email
- **Risk:** Family members sharing email would conflict
- **Production recommendation:** Add device serial number as secondary identifier

**Assumption 2: One Deal Per Current Subscription**

- Active Subscribers pipeline has ONE deal per contact
- **Possible Reality:** Customer might pause/resume, creating complexity

**Assumption 3: Automatic Trial Start**

- New customers automatically get 30-day trial when they purchase thermostat
- **Reality:** Might be optional or tiered
- **Production recommendation:** Confirm activation logic with product team

**Assumption 4: Immediate Sync**

- Data syncs happen in real-time when customers purchase/convert
- **Reality:** Might be batch syncs nightly for performance
- **Production recommendation:** Implement queue system for high-volume

**Assumption 5: Single Subscription Per Customer**

- Each contact has one active subscription
- **Reality:** Might have separate subscriptions per thermostat
- **Production recommendation:** Clarify subscription model (per-device vs per-household)

---

## What I'd Improve With More Time

### 1. Duplicate Contact Detection (High Priority)

**Issue:** Currently could create duplicate contacts if email already exists.

**Solution:**

```javascript
// Pseudo-code
const existing = await searchContactByEmail(email);
if (existing) {
  return updateContact(existing.id, newData);
} else {
  return createContact(newData);
}
```

### 2. Deal Association Validation (High Priority)

**Issue:** User can enter any Contact ID - might not exist.

**Solution:** Dropdown populated from actual contacts, or validate ID before submission.

### 3. Webhook Integration (Medium Priority)

**Current:** POC only handles outbound (Breezy → HubSpot).

**Improvement:** Set up HubSpot webhooks to notify Breezy when:

- Contact properties change (sales team updates)
- Deal stages move
- Marketing campaigns update contact properties

**Benefit:** Two-way sync keeps systems aligned.

### 4. Batch Operations (Medium Priority)

**Issue:** Syncing 100+ customers requires 100 individual API calls.

**Solution:** Use HubSpot's batch API endpoint.

**Performance:** 100 contacts in ~2 seconds vs 30+ seconds.

### 5. Real Trial History Lookup (Medium Priority)

**Current:** AI feature simulates trial count with random number.

**Improvement:** Query HubSpot for past trial deals and calculate actual count.

### 6. Automated Testing (Production Must-Have)

**Current:** Manual testing only.

**Improvement:**

- Unit tests for API endpoints
- Integration tests for sync flows
- Test cases: valid/invalid data, duplicate detection, trial limits

---

## Questions I'd Ask Breezy Before Production

### Business Questions

**1. Trial & Subscription Logic:**

- Does every thermostat purchase include a free trial, or is it optional?
- Can customers pause subscriptions (seasonal homes)?
- What happens when a customer returns/RMAs a thermostat?
- Can customers transfer devices to new owners?

**2. Multi-Device Strategy:**

- Do customers pay per-device or per-household?
- Are there family plan discounts?
- How do you handle homes with multiple thermostats but different owners (roommates)?

**3. Subscription Management:**

- Are there different Premium tiers (Basic, Plus, Pro)?
- How do you handle failed payment retries?
- What's the cancellation/refund policy?
- Do you offer annual-to-monthly downgrades?

### Technical Questions

**4. Existing Systems:**

- What e-commerce platform? (Shopify, custom?)
- What payment processor? (Stripe, Braintree?)
- What subscription management tool? (Chargebee, Recurly, custom?)
- How are these systems currently connected?

**5. Data Volume & Timing:**

- How many thermostat sales per day/month?
- What percentage converts from trial to paid?
- Target customer count in 12 months?

### Strategic Questions

**7. Marketing Automation:**

- What campaigns do you want to trigger based on this data?
- Should trial expiration trigger automated emails or sales outreach?
- How do you currently segment customers for targeting?

**8. Reporting & Analytics:**

- What metrics must be reported in HubSpot vs your BI tools?
- Do you need real-time dashboards or is daily sync sufficient?
- What reports does leadership review weekly?

**9. Expansion Plans:**

- Planning B2B offerings? (apartments, commercial buildings)
- Will you add more products beyond thermostats?
- International markets planned? (affects HubSpot instance strategy)

**10. Customer Success:**

- Do you have a CSM team that manages high-value accounts?
- At what device/revenue threshold do customers get CSM support?
- How do you identify churn risk today?

---

## Additional Notes

### Original Requirement Evolution

The original assessment requested a simple deal creation form with three fields (dealname, amount, dealstage). After analyzing Breezy's business model, I designed a dual-pipeline architecture because:

1. **Trials vs Active Subscriptions are different business processes**
   - Trials = conversion funnel (measure conversion rate)
   - Active Subscriptions = revenue tracking (measure churn, LTV)

2. **Many trials per customer, but one active subscription**
   - Original spec didn't account for customers trying multiple trials
   - Separating pipelines makes this data structure clear

3. **Better aligns with real business needs**
   - Marketing teams need to see trial conversion funnel separately
   - Finance teams need clean active subscription reporting
   - Mixing them in one pipeline creates reporting complexity