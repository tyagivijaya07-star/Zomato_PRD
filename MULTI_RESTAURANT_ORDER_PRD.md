# Product Requirements Document (PRD)
## Multi-Restaurant Single Order Feature

**Document Version:** 1.0  
**Last Updated:** April 5, 2026  
**Product Manager:** [Your Name]  
**Status:** Draft  

---

## Executive Summary

### Overview
This document outlines the requirements for introducing a **Multi-Restaurant Single Order** (MRSO) feature to the Zomato platform. This feature enables users to order food from multiple restaurants in a single transaction, consolidating delivery, checkout, and order tracking into one seamless experience.

### Business Opportunity
- **Primary Goal:** Increase average order value (AOV) and user engagement by reducing friction in multi-stop purchases
- **Target Impact:** 15-25% increase in AOV for users utilizing the feature within 6 months
- **Success Metric:** 20%+ adoption rate among active users within first quarter of launch

### Problem Statement
Currently, users who want food from multiple restaurants must:
1. Place separate orders with each restaurant
2. Pay multiple delivery fees
3. Track multiple deliveries
4. Wait for staggered dispatch and delivery times

This friction creates a poor user experience and leaves money on the table for both Zomato and its restaurant partners.

---

## Product Vision

### Vision Statement
Empower users to discover and order from multiple restaurants effortlessly in one transaction, while optimizing delivery logistics and creating incremental value for restaurant partners.

### Key Principles
- **Simplicity First:** Multi-restaurant ordering should be as intuitive as single-restaurant ordering
- **Economic Fairness:** Transparent pricing with no hidden costs for users or restaurants
- **Efficiency:** Consolidated deliveries where possible to reduce delivery times and costs
- **Inclusivity:** Available across all restaurant categories and price points

---

## User Personas

### Persona 1: The Group Organizer (Office Lunch Coordinator)
- **Name:** Priya, 28
- **Behavior:** Orders lunch for team meetings; wants vegetarian, non-vegetarian, and dessert options
- **Pain Point:** Currently places 3 separate orders; wants one simplified checkout
- **Expected Benefit:** Save time, consolidate bills, simplified expense management

### Persona 2: The Picky Eater (Family Meal Planner)
- **Name:** Rajesh, 35
- **Behavior:** Orders for family with different dietary preferences (spouse wants Italian, kids want Indo-Chinese)
- **Pain Point:** Multiple deliveries at different times causing food temperature/freshness issues
- **Expected Benefit:** Single delivery window, all food arrives simultaneously

### Persona 3: The Party Host (Event Organizer)
- **Name:** Neha, 26
- **Behavior:** Hosts dinner parties, wants variety from specialty restaurants
- **Pain Point:** Juggling multiple orders, uncertain delivery timing, higher delivery costs
- **Expected Benefit:** Optimize delivery logistics, single point of coordination, cost savings

### Persona 4: The Convenience Seeker (Busy Professional)
- **Name:** Amit, 32
- **Behavior:** Wants multiple food options for late-night work sessions
- **Pain Point:** Hassle of switching between apps/multiple orders
- **Expected Benefit:** One-click solution, discovery of complementary restaurants

---

## User Stories & Use Cases

### User Stories

#### Epic 1: Multi-Restaurant Discovery & Selection

**US-1.1:** As a user, I want to search for multiple cuisines simultaneously so that I can discover restaurants serving different cuisines in one view.
- **Acceptance Criteria:**
  - Display cuisine filter with checkboxes for multiple selections
  - Show relevant restaurants matching selected cuisines
  - Display estimated consolidation details (delivery time, total fee)

**US-1.2:** As a user, I want to see which restaurants can be consolidated in a single delivery so that I know which combinations are viable.
- **Acceptance Criteria:**
  - Real-time display of "Can be delivered together" status
  - Clear visual indicators of restaurant compatibility
  - Delivery fee savings when consolidating

**US-1.3:** As a user, I want to add items from multiple restaurants to my cart without checking out after each one.
- **Acceptance Criteria:**
  - Shopping cart displays items grouped by restaurant
  - Easy navigation between restaurant menus
  - Ability to remove/modify items from any restaurant

#### Epic 2: Checkout & Payment

**US-2.1:** As a user, I want a consolidated checkout experience for multiple restaurants.
- **Acceptance Criteria:**
  - Single payment method for all restaurants
  - Clear itemization by restaurant
  - Applied discounts/promo codes displayed clearly
  - Offer consolidated delivery discount

**US-2.2:** As a user, I want transparency on delivery fees charged when ordering from multiple restaurants.
- **Acceptance Criteria:**
  - Display individual delivery fee per restaurant (if applicable)
  - Show consolidated delivery fee if available
  - Clear explanation of fee logic
  - Highlight savings vs. separate orders

#### Epic 3: Order Management & Tracking

**US-3.1:** As a user, I want to track all orders from multiple restaurants in a unified order screen.
- **Acceptance Criteria:**
  - Single order ID for the entire multi-restaurant purchase
  - Sub-order IDs for each restaurant visible but grouped
  - Real-time status updates for each restaurant's preparation
  - Single estimated delivery time based on the slowest restaurant

**US-3.2:** As a user, I want notifications for each restaurant's status changes during fulfillment.
- **Acceptance Criteria:**
  - Separate notifications for order confirmation per restaurant
  - Consolidated notification for out-for-delivery
  - Single delivery completion notification
  - Option to customize notification preferences

**US-3.3:** As a user, I want to contact restaurants individually if needed.
- **Acceptance Criteria:**
  - Per-restaurant contact option in multi-order tracking
  - Chat history maintained separately by restaurant
  - Customer support escalation path for multi-order issues

---

## Detailed Feature Requirements

### 1. Discovery & Cart Management

#### Multi-Restaurant Search View
- **Multi-Cuisine Filter:** Users can select 2-10 cuisines simultaneously (MVP: 5 cuisines max)
- **Smart Kitchen Compatibility:** Real-time backend calculation of which restaurants can be bundled
- **Dynamic Delivery Fee Display:** Show individual + consolidated options side-by-side
- **Collection Sort Options:**
  - By delivery time (fastest)
  - By savings (cost comparison)
  - By rating/popularity

#### Enhanced Cart UI
- **Restaurant Grouping:** Items organized in collapsible sections per restaurant
- **Per-Restaurant Controls:** Modify quantity, remove items, apply restaurant-specific promos
- **Cross-Cart Management:** Quick view of what's in cart from each restaurant
- **Progress Indicator:** Show number of items per restaurant
- **Minimum Order Value (MOV) Handling:** Clearly indicate if multi-restaurant order meets MOV requirements; offer to add items if needed

### 2. Checkout Experience

#### Multi-Restaurant Checkout Flow
**Step 1: Order Review**
- Display consolidated order summary by restaurant
- Show subtotal, taxes, and fees broken down by restaurant and consolidated

**Step 2: Delivery Address & Time**
- Single delivery address for all restaurants (or allow different buildings/addresses for premium users)
- Estimated delivery window (e.g., "45-60 minutes from order")
- Option to schedule orders (24-48 hour window)

**Step 3: Promotions & Discounts**
- Apply global Zomato promos (e.g., "Free delivery on orders above ₹500")
- Restaurant-specific promos applied automatically
- Bundle discount: "Save ₹50 when ordering from 2+ restaurants" (business logic TBD)

**Step 4: Payment**
- Standard payment gateway (existing)
- Wallet integration
- Option to split bill (future feature)

**Step 5: Order Confirmation**
- Final summary with one primary order ID (MR-[timestamp]-[random]) and sub-order IDs
- Breakdown of items, pricing, and delivery details
- Individual restaurant confirmations triggered via backend

#### Pricing Model

**Delivery Fee Strategy:**
- **Option A (Recommended MVP):** Charge standard delivery fee for primary restaurant + 30% of standard fee for additional restaurants (capped)
  - Example: Primary restaurant ₹50 + Secondary ₹15 + Tertiary ₹15 = ₹80 vs. ₹150 separate
  
- **Option B (Future):** Dynamic consolidated fee based on delivery zone optimization
  
- **Option C (Acquisition):** Free consolidated delivery on orders above ₹1,000 (limited time)

### 3. Order Tracking & Fulfillment

#### Unified Order Status Dashboard
- **Primary Order Card:** Shows consolidated progress with estimated delivery time
- **Sub-Order Cards (Expandable):** Individual restaurant status
  - Order placed
  - Accepted by restaurant
  - Being prepared
  - Ready for pickup
  - Out for delivery
  
- **Timeline View:** Chronological view of all status updates across restaurants
- **Delivery Partner Info:** Show delivery partner details once assigned (single delivery partner when consolidated)

#### Restaurant Workflow Integration
- **For Already Integrated Restaurants:** Existing POS systems receive orders as individual items
- **For KM Restaurants:** New "Multi-Order" flag in Zomato dashboard indicating order is part of a larger delivery
- **Preparation Coordination:** System optimizes pickup sequence based on prep times

### 4. Technical Architecture (High-Level)

#### Backend Requirements
- **Order Service Redesign:** 
  - New `MultiRestaurantOrder` entity with UUIDs for:
    - Parent order ID (MR-[timestamp])
    - Individual restaurant order IDs
  - Transactional consistency across multiple restaurant orders

- **Delivery Service Integration:**
  - Route optimization algorithm to consolidate pickup points
  - Single delivery partner assignment where geographically feasible
  - Fallback to separate deliveries if consolidation not possible

- **Kitchen Display System (KDS) Updates:**
  - Flag for multi-restaurant orders
  - Coordination with other orders in same batch

#### Frontend Requirements
- **iOS/Android Apps:**
  - Multi-select filters in search
  - Enhanced cart UI with restaurant sections
  - Real-time cart syncing
  - Unified order tracking screen

- **Web Platform:**
  - Full feature parity with mobile
  - Responsive design for multi-restaurant views

### 5. Restaurant Partner Impact

#### Positive Impacts
- Increased order frequency (more visibility in bundles)
- Potential for higher order values
- Reduced delivery partner wait times

#### Concerns & Mitigation
| Concern | Impact | Mitigation |
|---------|--------|-----------|
| Longer prep times if order delayed | Customer dissatisfaction | KDS shows individual order status; incentivize faster prep via gamification |
| Reduced flexibility in declining orders | Revenue impact | Allow restaurants to opt-in; exclude from consolidation if high rejection rate |
| Integration complexity | Operational burden | Provide integration support; bundle with existing POS systems |

---

## Success Metrics & KPIs

### Primary Metrics
| Metric | Target (6 months) | Tracking |
|--------|------------------|----------|
| Feature Adoption Rate | 20% of active users | Daily active feature users / Total daily active users |
| Multi-Restaurant Order Volume | 15% of total orders | Orders with 2+ restaurants / Total orders |
| Average Order Value Lift | +18% | Compare AOV of feature users vs. non-users |
| Customer Satisfaction (NPS) | +5 points | Post-delivery survey NPS score on multi-restaurant orders |
| Delivery Cost Reduction | -25% avg | Delivery fee collected vs. equivalent single orders |

### Secondary Metrics
| Metric | Target | Tracking |
|--------|--------|----------|
| Cart Abandonment Rate | <15% | Abandoned multi-restaurant carts / Total initiated |
| Time to Consolidate | <200ms | Backend calculation latency |
| Feature Awareness | 40% | In-app surveys |
| Repeat Feature Usage | 8+ per month avg users | Frequency of repeat MRSO users |
| Restaurant Participation | 70% | Restaurants visible in multi-order searches |

### Monitoring & Escalation
- **Daily Dashboard:** Feature adoption, abandonment rates, critical errors
- **Weekly Review:** AOV lift, user feedback, restaurant feedback
- **Monthly Analysis:** Detailed cohort analysis, competitive benchmarking

---

## Phased Rollout Plan

### Phase 1: Closed Beta (Weeks 1-4)
- **Scope:** 5,000 selected users in Top 5 metros
- **Restaurants:** 500+ high-performing restaurants pre-vetted
- **Focus:** Stability testing, UX refinement, restaurant integration validation
- **Success Criteria:** 
  - Zero critical bugs
  - >10% adoption among beta cohort
  - Restaurant satisfaction >4.0/5.0

### Phase 2: Soft Launch (Weeks 5-8)
- **Scope:** Expand to 100,000 users; all metros
- **Restaurants:** Expand to all restaurants open to P2P logistics
- **Focus:** Feature stabilization, A/B testing on pricing
- **Success Criteria:**
  - >12% adoption rate
  - <10% cart abandonment
  - AOV lift >10%

### Phase 3: General Availability (Week 9+)
- **Scope:** 100% of users via server-side feature flag
- **Restaurants:** All integrated restaurants eligible
- **Focus:** Scaling, optimization, expansion features
- **Success Criteria:** All primary metrics met

### Phase 4: Advanced Features (3+ months post-GA)
- Split billing between friends
- Scheduled orders
- Restaurant bundles/collections
- Subscription discounts for frequent MRSO users

---

## Technical & Operational Considerations

### Infrastructure & Scalability
- **Database:** Partition multi-restaurant orders by date; ensure <500ms query response
- **Microservices:** Potential new `order-orchestration` service to coordinate across restaurant, delivery, and payment services
- **Caching:** Redis caching for restaurant compatibility matrix (refreshed hourly)
- **Queue Systems:** Message queues for asynchronous restaurant confirmations

### Data & Privacy
- **PII Handling:** Each restaurant sees their own order data only; delivery address shown to assigned delivery partner
- **Payment:** Tokenized storage; PCI-DSS compliance maintained
- **Audit Trail:** Complete logging of multi-order state transitions

### Quality Assurance
- **Testing Strategy:**
  - Unit tests for order consolidation logic
  - End-to-end tests across 5+ restaurant combinations
  - Load testing: 10,000 concurrent multi-restaurant orders
  - Regional testing in all major metros

### Customer Support Impact
- **New Support Flows:**
  - Multi-order cancellation policy (clear refund logic)
  - Escalation procedures for delivery delays
  - Per-restaurant communication channels
- **Training:** 40-hour support team certification program

---

## Go-To-Market & Communication Strategy

### User Communication
1. **In-App Notifications:** Teaser campaign 2 weeks pre-launch
2. **Email Campaigns:** Targeted to high-value users and frequent reorderers
3. **Social Media:** Contest "Order from 3 restaurants in one delivery" with prizes
4. **Blog/Help Center:** Detailed guides on feature usage

### Restaurant Partner Communication
1. **Dedicated Webinars:** Feature walkthrough, integration support
2. **Email Onboarding:** Opt-in requirement with clear benefits communication
3. **KPI Reporting:** Custom dashboard showing multi-order performance
4. **Feedback Loop:** Monthly sync calls with top 50 restaurants

### Competitive Positioning
- **vs. DoorDash:** "Order from multiple restaurants without the chaos"
- **vs. Internal Workarounds:** "No more juggling multiple orders"
- **vs. Aggregators:** "Better restaurant selection with Zomato's curation"

---

## Risks & Mitigation

### Risk Register

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| **Technical Integration Complexity** | High | High | Early restaurant API testing; dedicated technical support team |
| **Delivery Logistics Failure** | Medium | Critical | Partner with experienced logistics team; extensive beta testing; fallback to separate deliveries |
| **Restaurant Rejection (Opting Out)** | Medium | Medium | Bundle with promotional incentives; highlight AOV lift data; phased rollout |
| **Poor Customer Experience (Longer Wait Times)** | Medium | High | Smart bundling algorithm; transparent time estimates; proactive communication |
| **Regulatory Issues (Multi-vendor compliance)** | Low | Critical | Legal review of terms; tax handling for multi-restaurant orders; early compliance audit |
| **Cannibalization of Higher-Margin Single Orders** | Low | Medium | Monitor AOV; price bundled orders strategically; value-add focus |
| **Support Overload** | Medium | Medium | Comprehensive FAQ; proactive communication; support training; automation for common issues |

---

## Dependencies & Stakeholders

### Internal Dependencies
- **Engineering:** Backend, Mobile, Web, QA teams
- **Logistics:** Delivery ops, route optimization team
- **Finance:** Pricing strategy, revenue modeling
- **Legal:** Terms of service updates, multi-vendor compliance
- **Customer Support:** Scaling for new support patterns

### External Dependencies
- **Restaurant Partners:** Willingness to participate; integration capabilities
- **Delivery Partners:** Route optimization capabilities
- **Third-Party Vendors:** Payment gateway stability

### Critical Path
1. Finalize pricing model & legal review (Week 0-1)
2. Backend order consolidation logic (Week 1-3)
3. Frontend UI implementation (Week 2-4)
4. Restaurant integration & testing (Week 3-5)
5. QA & load testing (Week 4-6)
6. Production deployment (Week 6)

---

## Success Stories & Use Cases (Expected Outcomes)

### Use Case 1: Office Lunch Order
- **Scenario:** Manager orders for 12-person team meeting
- **Before:** 3 separate orders, 3 delivery fees (₹150), arrives over 90 minutes
- **After:** 1 order from 3 restaurants, 1 delivery fee (₹80), arrives in 45 minutes
- **Impact:** 47% cost savings, 50% time savings, improved employee satisfaction

### Use Case 2: Family Dinner
- **Scenario:** Family wants Italian from Restaurant A, Indian from Restaurant B
- **Before:** 2 separate orders → food arrives at different times, some gets cold
- **After:** 1 consolidated order → all food arrives simultaneously at optimal temperature
- **Impact:** Better dining experience, higher customer satisfaction

### Use Case 3: Party Planning
- **Scenario:** Host ordering appetizers, main course, desserts from specialty restaurants
- **Before:** Staggered deliveries complicate party setup; high delivery fees
- **After:** Consolidated delivery 30 minutes before event; bundled discount saves ₹100
- **Impact:** Higher average order value (+₹350), increased feature usage frequency

---

## Future Roadmap (Post-GA)

### Quarter 1 (Post-Launch)
- [ ] Split billing/seat-sharing feature
- [ ] "Favorites Collections" (pre-saved multi-restaurant combinations)
- [ ] Scheduled multi-restaurant orders

### Quarter 2
- [ ] Loyalty program integration (earn points across multiple restaurants)
- [ ] Bulk ordering for corporate clients
- [ ] API for B2B integrations (corporate cafeterias, event management)

### Quarter 3
- [ ] AI-powered recommendations ("You usually like X + Y, try Z with them")
- [ ] Subscription plans for frequent MRSO users
- [ ] Regional customizations (locale-specific bundling rules)

---

## Appendices

### Appendix A: Glossary
- **MRSO:** Multi-Restaurant Single Order
- **KDS:** Kitchen Display System
- **MOV:** Minimum Order Value
- **AOV:** Average Order Value
- **GMV:** Gross Merchandise Value
- **NPS:** Net Promoter Score

### Appendix B: Assumptions
1. At least 70% of restaurants will opt-in within 3 months
2. Delivery infrastructure can handle 30% increase in consolidated deliveries
3. Customers will tolerate slightly longer delivery times for cost savings
4. Multi-restaurant orders will have similar return rates to single orders
5. Regulatory environment remains stable for multi-vendor orders

### Appendix C: Out of Scope (MVP)
- International restaurants (different address required)
- Scheduled deliveries beyond 48 hours
- Split billing between users
- Custom bundling/meal deals
- Franchisee-level customizations

### Appendix D: Related Documents
- [Restaurant Integration Guide] (To be created)
- [API Documentation] (To be created)
- [Customer Support Playbook] (To be created)
- [Analytics & Reporting Dashboard Specs] (To be created)

---

## Sign-Off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Manager | [Your Name] | __________ | __________ |
| Engineering Lead | [Name] | __________ | __________ |
| Business Lead | [Name] | __________ | __________ |
| Design Lead | [Name] | __________ | __________ |

---

**Document Control:**
- **Version 1.0:** Initial draft (April 5, 2026)
- **Next Review:** Post-beta feedback integration (May 1, 2026)
- **Change Log:** [Tracked separately]
