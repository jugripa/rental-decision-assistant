# AI Renter Agent for Toronto — MVP Summary

## 1. Idea Overview

The product is an **AI-powered multi-agent system** designed to help **renters in Toronto** find suitable rental housing.  
It adapts a real-estate *agent team* concept (originally focused on buyers/investors) into a **renter-first workflow** optimized for:

- Rental discovery
- Affordability and lease clarity
- Neighborhood and transit context
- Tour requests and next-step assistance

The system is intended to be built using:
- **Lovable** → conversational logic, agent orchestration, renter-facing UX
- **n8n** → automation, data ingestion, scraping, API calls, scheduling, notifications

---

## 2. Target User

**Primary user:**  
- A renter searching for long-term or mid-term housing in Toronto

**Typical needs:**
- Stay within budget
- Understand real monthly costs (rent + fees)
- Compare neighborhoods (safety, transit, amenities)
- Quickly request tours or apply
- Receive alerts for new matching listings

---

## 3. Core Agent Architecture

### 3.1 Rental Search Agent
**Purpose:** Find rental listings that match user preferences.

**Inputs:**
- Location(s)
- Budget range
- Bedrooms/bathrooms
- Move-in date
- Pets, parking, amenities

**Outputs:**
- Structured list of rental listings (price, address, features, links)

**Data source reality:**
- No free official API for Toronto rental listings
- MVP relies on **scraping publicly visible rental sites**

---

### 3.2 Neighborhood Insights Agent
**Purpose:** Provide renter-relevant context for each listing.

**Insights include:**
- Transit access
- Walkability proxies
- Nearby amenities
- Crime and safety indicators
- Rent averages by area (contextual)

**Data sources:**
- City of Toronto Open Data (fully free)
- TTC / GTFS transit feeds (free)
- Statistics Canada / CMHC rent stats (free)

---

### 3.3 Lease & Cost Analysis Agent
**Purpose:** Show true monthly cost and highlight lease risks.

**Calculates:**
- Rent
- Estimated utilities
- Parking / pet fees
- Deposits or move-in costs

**Outputs:**
- Monthly cost breakdown
- Simple “watch-outs” for renters

---

### 3.4 Tour & Application Assistant Agent
**Purpose:** Help renters act on listings.

**Capabilities:**
- Draft tour request messages
- Suggest smart questions for landlords
- Assist with scheduling (calendar integration)
- Prepare application outreach text

---

### 3.5 Notification / Alert Agent (Optional)
**Purpose:** Ongoing value after first search.

**Triggers:**
- New matching listings
- Price drops
- Upcoming tours

---

## 4. End-to-End Workflow

1. User inputs rental preferences
2. Rental Search Agent queries listings (via scraping)
3. Listings are normalized and deduplicated
4. Neighborhood Insights Agent enriches listings
5. Lease & Cost Analysis Agent computes true costs
6. Results are ranked and summarized
7. User reviews top matches
8. User requests tours / messages landlords
9. Alerts continue monitoring new listings

---

## 5. Data & API Landscape (Toronto)

### 5.1 What Is Freely Available

✅ **Fully Open & Free**
- City of Toronto Open Data (crime, transit, neighborhoods, amenities)
- TTC / GTFS transit feeds
- Statistics Canada & CMHC rent statistics
- Public geospatial datasets

✅ **Limited Free Tiers**
- Google Places API (amenities, POIs)
- Mapping/geocoding services

---

### 5.2 What Is NOT Freely Available

❌ **No free, official, real-time rental listings API**
- REALTOR.ca / MLS APIs require licensing or partnerships
- Most Canadian listing APIs are paywalled or restricted

---

### 5.3 MVP Workaround for Listings
 
 ✅ **Apify Kijiji Scraper** (Selected for MVP)
 - URL: `https://apify.com/fayoussef/kijiji-scraper`
 - Provides structured JSON data for Toronto rentals
 - Solves the "no official API" problem without custom code maintenance
 - Easy integration into n8n via HTTP Request node
 
 ---
 
 ## 6. MVP Feasibility Assessment
 
 ### Feasibility Score: **~90%** (Upgraded from 60%)
 
 **Why it's highly feasible now:**
 - **Rental Discovery:** Solved by Apify (no brittle custom scraper to build)
 - **Orchestration:** n8n handles the Apify API call + Open Data enrichment easily
 - **Neighborhood insights:** Toronto Open Data is static and clean
 - **UX:** Lovable handles the chat interface
 
 **Remaining Risks:**
 - Apify costs (minimal for MVP demo scale)
 - Data latency (Kijiji data is as fresh as the last scrape)

---

## 7. Recommended MVP Scope

**Include in MVP:**
- Scraped rental listings
- Strong neighborhood context
- Cost breakdowns
- Tour request assistance
- Alerts (best-effort)

**Defer for later:**
- Official MLS integrations
- Advanced scoring (Walk Score equivalents)
- Full lease document parsing
- Guaranteed real-time inventory

---

## 8. Strategic Takeaway

This idea is **very viable as an MVP** if positioned as:
> “A smart renter assistant that helps you compare rentals with context — not a perfect source of inventory.”

The real differentiation comes from:
- Decision support
- Contextual insights
- Workflow automation
- UX, not raw listing access

---
