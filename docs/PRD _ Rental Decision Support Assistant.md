# **AI Rental Decision Assistant — PRD (Toronto MVP)**

## **1\. Problem & Context**

### **Target User Personas**

This product targets **renters in Toronto** who are actively searching for housing and want a more efficient, confidence‑building way to discover and evaluate options.

Primary personas include:

* Working professionals relocating to Toronto  
* Students and first‑time renters  
* Renters seeking affordable, mid‑market housing

Out of scope:

* Roommate seekers  
* Shared accommodation matching

---

### **Core Problem**

Renters experience significant friction and fatigue during the rental search due to:

1. **Fragmented discovery**

   * Listings spread across multiple sites (Craigslist, PadMapper, Kijiji, etc.)  
   * No single place to understand “what’s good” for their preferences  
2. **Difficulty evaluating fit**

   * Hard to compare listings meaningfully beyond rent price  
   * Context (neighborhood, transit, trade‑offs) requires manual research  
3. **Cognitive overload**

   * Repetitive searching  
   * Manual note‑taking  
   * Uncertainty about whether better options exist  
4. **Light but real action friction**

   * Writing outreach messages repeatedly  
   * Figuring out what to say to landlords

Users are often **burnt out, unsure, and time‑constrained**, especially in a competitive market like Toronto.

---

### **Current Alternatives**

Renters currently rely on:

* Manual searches across multiple listing sites  
* External tools for maps, transit, and neighborhood checks  
* Informal advice from friends  
* Real estate agents (costly, not accessible to all)

These solutions are fragmented, time‑consuming, and offer little decision support.

---

### **Why This Matters**

Rental decisions are high‑stakes and time‑sensitive. Poor tooling leads to:

* Missed opportunities  
* Suboptimal choices  
* Anxiety and search fatigue

There is clear value in a product that helps renters **think clearly**, not just browse listings.

---

## **2\. Agent Job To Be Done (JTBD)**

### **Primary JTBD**

When I’m looking to rent a place in Toronto, help me discover, evaluate, and compare rentals that match my needs and budget, so I can confidently shortlist options and take next steps without burning out.

---

### **In Scope (MVP)**

* Preference capture and refinement  
* Best‑effort aggregation of rental listings  
* Normalization and deduplication  
* Contextual enrichment (cost, transit, neighborhood signals)  
* Saving and revisiting listings (favourites)  
* Side‑by‑side comparison  
* Drafting outreach messages

---

### **Out of Scope (MVP)**

* Roommate matching  
* Guaranteed full market coverage  
* Automated tour scheduling  
* Application submission  
* Legal or financial advice

---

## **3\. Goals & Success Criteria**

### **User Goals**

* Reduce time spent searching  
* Increase confidence in comparisons  
* Understand trade‑offs clearly  
* Move from browsing to action more easily

---

### **Product Goals (MVP)**

* Validate trust in an AI decision assistant  
* Demonstrate engagement across search → save → compare → act  
* Prove feasibility with free / public data sources

---

### **Success Metrics**

**Activation**

* % of users completing preference intake  
* Time to first saved listing

**Value**

* % of users saving ≥2 listings  
* Self‑reported confidence after comparison  
* % of saved listings that lead to outreach drafts

**Engagement**

* Return usage within 7 days  
* Preference refinement events

---

## **4\. Trade-offs & Constraints**

### **Key Constraints**

#### **Rental Listings**

* No free, official real‑time rental API for Toronto  
* MVP relies on publicly accessible sources (best‑effort)

Implications:

* Incomplete coverage  
* Variable freshness

Mitigation:

* Clear freshness indicators  
* Transparent positioning as decision support

---

#### **Data Accuracy & Freshness**

* Listings may become unavailable  
* Neighborhood datasets update at different cadences

Trade‑off:

* Speed and cost vs. perfect accuracy

---

#### **Walkability & Scoring**

* Paid scoring APIs are out of scope  
* Use explainable proxies (transit proximity, amenities)

---

#### **Legal & Compliance**

* No legal or tenant‑rights advice  
* Lease insights are informational only

---

### **Explicit MVP Trade-offs**

| Area | Decision |
| ----- | ----- |
| Coverage | Best‑effort over completeness |
| Accuracy | Transparent uncertainty |
| Automation | Assistive, not autonomous |
| Scope | Decision support over execution |

---

### **Non‑Goals**

* Replacing agents  
* Auto‑applying or booking  
* Roommate matching  
* Guaranteeing availability

---

## **5\. Agent Role & Capabilities**

### **Role Definition**

The agent acts as a **rental decision assistant**, not an autonomous actor.

The user remains in control of:

* Searches  
* Saves  
* Messages  
* Final decisions

---

### **What the Agent Observes**

* User preferences (explicit)  
* ~~Saved and dismissed listings~~  
* Listing attributes and freshness  
* ~~Iterative preference changes~~

---

### **What the Agent Decides**

* Ranking based on blended score  
* Trade‑offs to surface  
* When to suggest constraint adjustments  
* How to personalize outreach drafts

The agent does **not** decide what the user should choose.

---

### **What the Agent Executes**

* Aggregate and normalize listings  
* Enrich listings with context  
* Maintain favourites state (session‑based) | likely behind authentication   
* Generate comparison summaries  
* Draft outreach messages on demand

---

## **6\. Decision Logic & Triggers**

### **Search Execution**

* Initial search runs only after explicit user confirmation (based on user chatbot input)  
* Preference changes require confirmation to re‑run (based on user chatbot interaction)   
* No passive refresh in MVP

---

### **Ranking Logic**

* Blended deterministic score  | handoff to model reasoning   
* Hard constraints first, soft signals second | prioritizing factors for reasoning model   
* Always surface trade‑offs with labels | agent 

---

### **Saved Listings**

* Manual save only  
* Persist information during session  
* ~~If unavailable, mark “possibly unavailable” (do not delete)~~  
* ~~Single global favourites list~~

---

### **Proactive Behavior**

* Agent may suggest relaxing constraints  
* Especially when no matches exist  
* Suggestions are optional and explicit

---

### **Outreach Message Generation**

* Triggered only when user clicks “Contact”  
* Messages may reference:  
  * User profile data  
  * Listing attributes  
* No fabricated details  
* User always edits/sends manually

---

### **Transparency**

* Always show:  
  * Why a listing matches  
  * Trade‑offs  
  * ~~Freshness indicators~~  
* ~~Use confidence labels (strong match / trade‑offs / verify)~~

---

## **7\. Data Model & System Boundaries**

### **User State**

* Session‑based by default (no auth required)  
* Persisted within session:  
  * Preferences  
  * Saved listings  
  * Dismissed listings

Future:

* Optional account‑based persistence post‑sign‑up

---

### **Core Entities**

**Listing**

* Source  
* Price  
* Location  
* Attributes  
* Freshness timestamp  
* Confidence status

**User Preferences**

* Hard constraints  
* Soft preferences  
* Iteration history

**Saved Listing**

* Listing snapshot  
* Save timestamp  
* Availability state

---

### **AI Boundaries**

* May infer trade‑offs  
* Must not assume personal details  
* Must explain reasoning  
* Must surface uncertainty

---

## **8\. Deferred Sections (Intentional)**

The following are **explicitly deferred**:

* UX & Interaction Model  
* Visual design  
* Notification strategy  
* Monetization  
* MLS / licensed data integrations

These will be revisited once:

* Team alignment is reached  
* Core system boundaries are validated

---

## **Positioning Summary**

This product is an **AI‑powered rental decision assistant** that helps renters reduce search fatigue, compare options clearly, and act with confidence — without pretending to own the market inventory.

