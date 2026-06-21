# Product Requirements Document (PRD): AI Renter Agent (Toronto)

**Version:** 1.0  
**Date:** January 13, 2026  
**Status:** MVP Definition (Buildathon)  

---

## 1. Executive Summary

The **AI Renter Agent** is a multi-agent system designed to act as a comprehensive "leasing assistant" for Toronto renters. Unlike traditional search engines that act as simple filters, this agent reveals the "invisible data" behind a listing—calculating true monthly costs, analyzing neighborhood safety and transit context, and guiding the user on how to best approach the landlord.

**Core Value Proposition:** Transitioning the user from "scrolling through raw listings" to "making decisions based on deep, verified insights."

---

## 2. Market Opportunity

**The Problem:** in Toronto's high-stakes rental market, listings are fragmented, opaque, and often misleading. Renters spend hours cross-referencing transit maps, safety data, and budget spreadsheets to guess if a unit is "good."
**The Opportunity:** By automating this cross-referencing, we save renters hours of stress and prevent costly bad decisions (scams, hidden costs, bad locations).
**Target Audience:** Renters in Toronto (students, professionals, newcomers) who feel overwhelmed by the complexity of the market.

---

## 3. Strategic Alignment (The "Why")

This project aligns with the Buildathon's goal of **"Delegation under Uncertainty"** by asking the user to trust the agent with critical analysis:
1.  **Trust to Reveal Risks:** The agent identifies potential scams or safety issues the user might miss.
2.  **Trust to Estimate Reality:** The agent calculates the "True Cost of Living" beyond just the rent price (utilities + commute + laundry + commuting).

---

## 4. Customer & User Needs

| User Need | Current Pain Point | Agent Solution |
| :--- | :--- | :--- |
| **Clarity on Cost** | "Is this \$2400 really \$2400?" | Calculates estimate utilities, parking, and transit fares for a "True Monthly Cost." |
| **Contextual Safety** | "Is this area safe at night?" | Pulls Toronto Open Data for neighborhood safety scores relative to the city average. |
| **Actionable Advice** | "What do I say to get a reply?" | Drafts a personalized inquiry based on the listing's specific details. |

---

## 5. Value Proposition & Messaging

**Primary Message:** "Don't just find a place. Understand it."
**Key Benefit:** Seeing the invisible layers of a rental listing (True Cost, True Commute, True Safety) instantly.
**Differentiation:**
*   **Competitors (Zumper, PadMapper):** Breadth of search (Filters).
*   **Us (AI Renter Agent):** Depth of analysis (Reasoning).

---

## 6. Product Scope & User Flows

### Flow A: The "Discovery" Flow
1.  **Trigger:** User says, "Find me a 1-bed in Liberty Village under \$2500."
2.  **Action:** Agent (Search) queries inventory (Via Apify).
3.  **Enrichment:** Agent (Context) appends transit/safety/neighborhood data.
4.  **Output:** "I found 3 matches. Unit A is \$2400 but has high utility costs. Unit B is \$2450 but right next to the GO Station."

### Flow B: The "Validation" Flow
1.  **Trigger:** User pastes a URL (Kijiji/Zumper).
2.  **Action:** Agent parses the listing details.
3.  **Analysis:** Runs the full "True Cost" and "Safety Check" algorithm.
4.  **Output:** A detailed Report Card for that specific unit.

---

## 7. Functional Requirements (The Agents)

### 🤖 Agent 1: The Scout (Inventory)
*   **Role:** Search & Retrieval.
*   **Tool:** Apify Kijiji Scraper.
*   **Function:** Fetch listings matching criteria; normalize data (Price, Address, Bed/Bath).

### 🤖 Agent 2: The Analyst (Context & Cost)
*   **Role:** Enrichment & Calculation.
*   **Tools:** Toronto Open Data (CSV), Math logic.
*   **Function:**
    *   Calculate commute time to user's work.
    *   Estimate utility costs based on building age/type.
    *   Retrieve neighborhood safety score.

### 🤖 Agent 3: The Assistant (Action)
*   **Role:** Communication Helper.
*   **Tools:** LLM Text Generation.
*   **Function:**
    *   Draft "Tour Request" emails.
    *   Generate a list of "Red Flag questions" to ask the landlord.

---

## 8. Non-Functional Requirements
*   **Performance:** Listing analysis must complete within <15 seconds to maintain chat fluidity.
*   **Accuracy:** "True Cost" estimates must be clearly labeled as *estimates* to manage trust.
*   **Privacy:** User's specific "Work Address" for commute calculation should not be stored permanently.

---

## 9. Go-to-Market & Success Metrics (MVP)

**Success Metrics (Buildathon Demo):**
1.  **End-to-End Success:** Can a user go from "Query" to "Drafted Email" without errors? (Target: 100% in demo).
2.  **User Delight:** "Thumbs Up" rating on the agents' analysis during testing.
3.  **Depth Perception:** Does the audience acknowledge the "Invisible Data" revealed?

**Future Roadmap (Post-Buildathon):**
*   Direct integration with Landlord booking calendars.
*   "Renter Resume" auto-attachment to applications.

---

## 10. Technical Architecture (Constraints)
*   **Orchestration:** n8n (handling API calls and logic flow).
*   **Interface:** Lovable (Web Chat widget).
*   **Data Source:** Apify Kijiji Scraper + Static Open Data CSVs.
*   **Development Time:** 8 Hours.
