# CloudSense Pricing - Comprehensive Guide

*A complete guide to understanding pricing mechanisms in CloudSense CPQ and Product & Pricing Data Model*

---

## Table of Contents

1. [Overview of Pricing Types](#1-overview-of-pricing-types)
2. [Configurator Pricing Methods](#2-configurator-pricing-methods)
   - [Attribute-Based Pricing](#21-attribute-based-pricing)
   - [Rule-Based Pricing](#22-rule-based-pricing)
   - [Lookup Query-Based Pricing](#23-lookup-query-based-pricing)
3. [Charge Level Pricing](#3-charge-level-pricing)
4. [Product Level vs Charge Level Pricing](#4-product-level-vs-charge-level-pricing)
5. [CPPRA and Pricing Elements](#5-cppra-and-pricing-elements)
6. [Pricing Rules and Pricing Rule Groups](#6-pricing-rules-and-pricing-rule-groups)
7. [Complete Pricing Architecture](#7-complete-pricing-architecture)

---

## 1. Overview of Pricing Types

CloudSense provides multiple pricing mechanisms that work at different levels:

| Level | Component | Purpose |
|-------|-----------|---------|
| **Configurator Level** | Attribute-Based, Rule-Based, Lookup Query-Based | Configuration-time pricing based on user selections |
| **Charge Level** | Price Element Types, Price Elements | Granular charge breakdown (Installation, Equipment, Service) |
| **Product Level** | Price Item (Commercial Product) | Simple one-off/recurring pricing on the product |

### Pricing Hierarchy

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CLOUDSENSE PRICING HIERARCHY                     │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   LEVEL 1: CONFIGURATOR PRICING                                     │
│   ─────────────────────────────────────────────────                 │
│   • Attribute-Based Pricing                                         │
│   • Rule-Based Pricing                                              │
│   • Lookup Query-Based Pricing                                      │
│   Purpose: Calculate prices during product configuration            │
│                                                                     │
│   LEVEL 2: CHARGE LEVEL PRICING                                     │
│   ─────────────────────────────────────────────────                 │
│   • Price Element Types (categories)                                │
│   • Price Elements (actual charges)                                 │
│   • CPPRAs (discounts per charge)                                   │
│   Purpose: Granular charge breakdown for complex products           │
│                                                                     │
│   LEVEL 3: PRODUCT LEVEL PRICING                                    │
│   ─────────────────────────────────────────────────                 │
│   • One-Off Price on Commercial Product                             │
│   • Recurring Price on Commercial Product                           │
│   Purpose: Simple pricing directly on the product                   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Configurator Pricing Methods

There are **four ways** to set a price using CloudSense Configurator:

1. Attribute-Based Pricing
2. Rule-Based Pricing
3. Lookup Query-Based Pricing
4. Charges

### 2.1 Attribute-Based Pricing

A **base price** is a literal price entered directly into the product model. Best used when prices are relatively static.

#### Three Ways to Hold Prices in Attributes:

| Type | Description | Use Case |
|------|-------------|----------|
| **Base Price** | Static value that overrides other values | Fixed prices that don't change |
| **Select Option Price** | Prices defined for specific select options | Different prices per option |
| **Calculated Price** | Arithmetic expressions to calculate prices | Complex price formulae |

#### Calculated Price Example:

```
(((Bandwidth Charge + Port Charge) x Boost Allowance Factor) – Discount) / Contract Length in Months
```

---

### 2.2 Rule-Based Pricing

Rule-based pricing provides **flexibility for complex pricing structures** with dependencies between attributes.

#### The Rule Formula:

```
Rule = Predicate(s) + Action(s)
```

- **Predicates** = Conditions (e.g., "IF City = London AND Line Speed = 10Mbps")
- **Actions** = Results (e.g., "THEN Set Price = £750")

#### Why Each Cell Needs a Different Rule

Consider a pricing matrix:

| City | Line Speed | Monthly Charge |
|------|------------|----------------|
| London | 10Mbps | £750 |
| London | 25Mbps | £1,500 |
| Manchester | 10Mbps | £900 |
| Manchester | 25Mbps | £1,800 |

This requires **4 separate rules** (one per cell):

**Rule 1: London + 10Mbps = £750**

| Component | Details |
|-----------|---------|
| **Predicate 1** | Attribute: `City` → Operator: `Equals` → Value: `London` |
| **Predicate 2** | Attribute: `LineSpeed` → Operator: `Equals` → Value: `10Mbps` |
| **Logic** | `RP-1 AND RP-2` |
| **Action** | Type: `SetPrice` → Target: `MonthlyCharge` → Value: `750` |

#### When Rule-Based Pricing Becomes Impractical

| Pricing Factors | Combinations | Rules Needed |
|-----------------|--------------|--------------|
| 2 Cities × 2 Speeds | 4 | 4 rules |
| 5 Cities × 4 Speeds | 20 | 20 rules |
| 10 Cities × 5 Speeds × 3 Terms | 150 | 150 rules |
| 50 Cities × 10 Speeds × 5 Terms | 2,500 | 2,500 rules ❌ |

For large matrices, **Lookup Query-Based Pricing** is recommended.

---

### 2.3 Lookup Query-Based Pricing

The **ideal pricing structure for large configurations**. Provides the same control as rule-based pricing without creating hundreds of rules.

#### How It Solves the Scalability Problem

```
RULE-BASED: 150 Rules for 150 Combinations
❌ Hard to maintain, slow to compile, error-prone

LOOKUP-BASED: 1 Pricing Table + 1 Lookup Query + 1 Rule
✅ Easy to maintain, scalable, data-driven
```

#### Complete Setup Example

**Step 1: Create the Pricing Table (Custom Object)**

Create `Internet_Pricing__c` with fields:

| Field Name | API Name | Data Type |
|------------|----------|-----------|
| City | `City__c` | Text |
| Line Speed | `Line_Speed__c` | Text |
| Monthly Recurring Charge | `Monthly_Recurring_Charge__c` | Currency |

**Populate the data:**

| City__c | Line_Speed__c | Monthly_Recurring_Charge__c |
|---------|---------------|------------------------------|
| London | 10Mbps | 750 |
| London | 25Mbps | 1500 |
| Manchester | 10Mbps | 900 |
| Manchester | 25Mbps | 1800 |
| Edinburgh | 10Mbps | 950 |
| Edinburgh | 25Mbps | 1900 |

**Step 2: Create the Object Mapping**

| Setting | Value |
|---------|-------|
| **Name** | Internet Pricing Mapping |
| **Object** | `Internet_Pricing__c` |

**Step 3: Create the Lookup Config**

| Setting | Value |
|---------|-------|
| **Name** | Internet Pricing Lookup Config |
| **Object** | `Internet_Pricing__c` |
| **Object Mapping** | Internet Pricing Mapping |
| **List Columns** | City, Line Speed, Monthly Charge |
| **Search Columns** | City, Line Speed, Monthly Charge |

**Step 4: Create the Lookup Query with Criteria**

| Setting | Value |
|---------|-------|
| **Name** | Get_Monthly_Price |
| **Lookup Config** | Internet Pricing Lookup Config |
| **Logic** | LC-1 AND LC-2 |

**Lookup Criteria:**

| Criterion | Field | Operator | Value | Value is Attribute Reference |
|-----------|-------|----------|-------|------------------------------|
| **LC-1** | `City__c` | equals | `{City}` | ✅ Yes |
| **LC-2** | `Line_Speed__c` | equals | `{LineSpeed}` | ✅ Yes |

**Step 5: Use Dynamic Lookup in Calculation Attribute**

For the `MonthlyCharge` attribute, set the Default Value to:

```
{$Lookup(Get_Monthly_Price):monthly_recurring_charge__c}
```

#### How It Works at Runtime

```
USER CONFIGURES PRODUCT
├── Selects City = "Edinburgh"
└── Selects Line Speed = "25Mbps"
           │
           ▼
DYNAMIC LOOKUP QUERY EXECUTES
├── Query: SELECT Monthly_Recurring_Charge__c
│          FROM Internet_Pricing__c
│          WHERE City__c = 'Edinburgh'
│          AND Line_Speed__c = '25Mbps'
           │
           ▼
DATABASE RETURNS RESULT
└── Result: £1,900
           │
           ▼
PRICE IS SET
└── MonthlyCharge = £1,900
```

#### Comparison: Rule-Based vs Lookup-Based

| Aspect | Rule-Based Pricing | Lookup Query-Based Pricing |
|--------|-------------------|---------------------------|
| **Setup for 150 combinations** | 150 Rules + 300 Predicates | 1 Lookup Query + 2 Criteria |
| **Adding a new city** | Create 4+ new rules | Add 4 rows to pricing table |
| **Changing a price** | Edit specific rule | Edit database record |
| **Maintenance tool** | Salesforce UI | Data Loader (bulk updates) |
| **Best for** | Small, complex logic | Large, data-driven matrices |

---

## 3. Charge Level Pricing

Charge Level Pricing breaks down a product's price into **individual charges** (Price Elements), each categorized by a **Price Element Type**.

### Key Components

#### Price Element Type (`cspmb__Pricing_Element_Type__c`)

Defines **categories** of charges:

| Field | Description |
|-------|-------------|
| **Name** | Unique identifier (e.g., "Installation", "Equipment") |
| **Charge Type** | One-Off or Recurring |
| **Key Definition** | JSON path for dynamic activation |

#### Price Element (`cspmb__Pricing_Element__c`)

The **actual charge** with a specific price:

| Field | Description |
|-------|-------------|
| **Name** | Identifier for the charge |
| **Price Element Type** | Reference to the parent type |
| **One-Off Charge** | One-time price value |
| **Recurring Charge** | Recurring price value |
| **Key** | Value that activates this charge |

### Example Setup

**Price Element Types:**

| Name | Charge Type |
|------|-------------|
| INSTALLATION | One-Off |
| ROUTER | One-Off |
| ACTIVATION | One-Off |
| SERVICE | Recurring |

**Price Elements:**

| Name | Type | Key | One-Off Charge |
|------|------|-----|----------------|
| INSTALL_STANDARD | INSTALLATION | Standard | £99 |
| INSTALL_EXPRESS | INSTALLATION | Express | £149 |
| ROUTER_BASIC | ROUTER | Basic | £49 |
| ROUTER_ADVANCED | ROUTER | Advanced | £129 |

### Combined Pricing Flow (Lookup + Charge Level)

```
USER CONFIGURES PRODUCT
├── City = "Edinburgh"
├── Line Speed = "25Mbps"
├── Installation Type = "Express"
└── Router Model = "Advanced"
           │
    ┌──────┴──────┐
    │             │
    ▼             ▼
LOOKUP-BASED   CHARGE LEVEL
PRICING        PRICING
│              │
│ Monthly:     │ Installation: £149
│ £1,900       │ Router: £129
│              │ Activation: £25
    │             │
    └──────┬──────┘
           │
           ▼
TOTAL PRICING
├── One-Off Total: £303
└── Recurring Total: £1,900/month
```

---

## 4. Product Level vs Charge Level Pricing

### Where Prices Are Stored

| Pricing Level | Base Price Location | Discounts Location |
|---------------|--------------------|--------------------|
| **Product Level** | Price Item (`cspmb__Price_Item__c`) | CPPRA (Pricing Element Type = blank) |
| **Charge Level** | Price Element (`cspmb__Pricing_Element__c`) | CPPRA (Pricing Element Type = specified) |

### Visual Comparison

```
PRODUCT LEVEL PRICING                 CHARGE LEVEL PRICING
═════════════════════                 ════════════════════

┌─────────────────────┐               ┌─────────────────────┐
│  PRICE ITEM         │               │  PRICE ITEM         │
│  (Commercial Prod)  │               │  (Commercial Prod)  │
│                     │               │                     │
│  💰 PRICES HERE:    │               │  💰 PRICES = £0     │
│  One-Off: £200      │               │  (Prices on Price   │
│  Recurring: £50     │               │   Elements instead) │
└─────────────────────┘               └──────────┬──────────┘
         │                                       │
         │                                       ▼
         │                            ┌─────────────────────┐
         │                            │ PRICE ELEMENT TYPE  │
         │                            │ • INSTALLATION      │
         │                            │ • ROUTER            │
         │                            └──────────┬──────────┘
         │                                       │
         │                                       ▼
         │                            ┌─────────────────────┐
         │                            │ PRICE ELEMENT       │
         │                            │ 💰 PRICES HERE:     │
         │                            │ Install: £99-£149   │
         │                            │ Router: £49-£199    │
         │                            └─────────────────────┘
         │                                       │
         ▼                                       ▼
┌─────────────────────┐               ┌─────────────────────┐
│       CPPRA         │               │       CPPRA         │
│  (Discounts)        │               │  (Discounts)        │
│                     │               │                     │
│  Pricing Element    │               │  Pricing Element    │
│  Type: (BLANK)      │               │  Type: INSTALLATION │
│  ◄── Product level  │               │  ◄── Charge level   │
│                     │               │                     │
│  One-Off Adj: -£20  │               │  One-Off Adj: -£50  │
└─────────────────────┘               └─────────────────────┘
```

### Key Insight

> **Discounts are ALWAYS configured in CPPRA** for both pricing levels. The difference is whether the `Pricing Element Type` field is populated or not.

---

## 5. CPPRA and Pricing Elements

### What is CPPRA?

**Commercial Product Pricing Rule Association** (`cspmb__Price_Item_Pricing_Rule_Association__c`) is the junction object that:

- Links a **Commercial Product** to a **Pricing Rule**
- Specifies the **discount amount** (one-off and/or recurring adjustments)
- Optionally targets a specific **Pricing Element Type** (for charge-level discounts)
- Contains **predicates** for conditional application

### CPPRA Fields for Charge Level Pricing

| Field | API Name | Purpose |
|-------|----------|---------|
| **Commercial Product** | `cspmb__Price_Item__c` | Which product this applies to |
| **Pricing Rule** | `cspmb__Pricing_Rule__c` | The rule containing this discount |
| **Pricing Element Type** | `cspmb__Pricing_Element_Type__c` | Links to specific charge category |
| **Predicate Field** | `cspmb__Predicated_Field__c` | JSON path to check |
| **Predicate Value** | `cspmb__Predicated_Field_Value__c` | Value that triggers discount |
| **One-Off Adjustment** | `cspmb__One_Off_Adjustment__c` | Discount for one-time charges |
| **Recurring Adjustment** | `cspmb__Recurring_Adjustment__c` | Discount for recurring charges |

### How CPPRA Applies Discounts - Step by Step

```
STEP 1: USER SELECTS INSTALLATION TYPE
├── Installation Type: [Express]
           │
           ▼
STEP 2: CART ITEM JSON SENT TO PRICING SERVICE
├── {
│     "customData": {
│       "installType": "Express"
│     }
│   }
           │
           ▼
STEP 3: PRICE ELEMENT ACTIVATION
├── Price Element Type: INSTALLATION
├── Key Definition: ["$.customData.installType"]
├── Matching Price Element: "Express" → £149
           │
           ▼
STEP 4: CPPRA PREDICATE EVALUATION
├── CPPRA targets: Pricing Element Type = INSTALLATION
├── Predicate: $.customData.installType == "Express"
├── Result: TRUE ✅
├── One-Off Adjustment: -£50
           │
           ▼
STEP 5: DISCOUNT APPLIED
├── Installation List Price: £149
├── CPPRA Adjustment: -£50
├── Installation Sales Price: £99
```

### Entity Relationship

```
Pricing Rule Group
       │
       │ contains (via PRG Association)
       ▼
Pricing Rule
       │
       │ linked via
       ▼
    CPPRA ─────────────► Commercial Product
       │                        │
       │ references             │ has many
       ▼                        ▼
Price Element Type ◄──── Price Element
```

---

## 6. Pricing Rules and Pricing Rule Groups

### Why Are They Needed?

Without Pricing Rules & Groups:
- ❌ ONE fixed price per product - no variations
- ❌ NO way to have time-limited promotions
- ❌ NO way to have different price books for different customers
- ❌ NO way to group related discounts together

With Pricing Rules & Groups:
- ✅ Multiple price books (Standard, Enterprise, Partner)
- ✅ Time-based promotions (Black Friday, Summer Sale)
- ✅ Customer-specific pricing (negotiated rates)
- ✅ Contextual pricing (different prices for different channels)
- ✅ Easy activation/deactivation of pricing sets

### The 5 Key Purposes

#### 1. Price Books - Multiple Pricing Versions

```
Same Product: "Internet Service 100Mbps"

┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ PRG: "Standard" │  │ PRG: "Enterprise"│  │ PRG: "Partner"  │
├─────────────────┤  ├─────────────────┤  ├─────────────────┤
│ Monthly: £100   │  │ Monthly: £80    │  │ Monthly: £60    │
│ Install: £150   │  │ Install: £0     │  │ Install: £0     │
│                 │  │ (20% discount)  │  │ (40% discount)  │
└─────────────────┘  └─────────────────┘  └─────────────────┘
```

#### 2. Date Effectivity - Time-Based Pricing

```
Timeline:
Jan 2024 ─────────────────────────────────────── Dec 2024
│                                                       │
├───────────────────────────────────────────────────────┤
│  PRICING RULE: "Standard 2024"                        │
│  Installation: £150                                   │
└───────────────────────────────────────────────────────┘
            │        ┌────────────────┐        │
            │        │ PRICING RULE:  │        │
            └────────│ "Summer Promo" │────────┘
                     │ Jun - Aug 2024 │
                     │ Install: £99   │ ← Overrides!
                     └────────────────┘
```

#### 3. Promotions - Activatable Discounts

```
Base Price (Always Applied):
└── PRG: "Standard Price Book"
    └── Internet 100Mbps: £100/month + £150 installation

Optional Promotions (User Can Select):
├── PRG: "NEW_CUSTOMER" - Code: NEWCUST2024
│   └── Discount: -£50 on installation
│
└── PRG: "BLACK_FRIDAY" - Code: BF2024
    └── Discount: FREE installation + 20% off monthly

API Request:
{
  "items": [...],
  "pricingRuleGroupCodes": ["STANDARD", "NEWCUST2024", "BF2024"]
}
```

#### 4. Context - Different Prices for Different Scenarios

| Context | When Applied | Use Case |
|---------|--------------|----------|
| `cart` | Shopping cart / Product configuration | Real-time pricing |
| `agreement` | Frame Agreement negotiation | Negotiated enterprise pricing |
| `renewal` | Contract renewal | Loyalty discounts |

#### 5. Grouping & Organization

```
Without PRGs:                    With PRGs:
─────────────                    ─────────
CPPRA-001: -£10                 PRG: "Q1 Promotion"
CPPRA-002: -£20                 ├── PR: "Install Disc"
CPPRA-003: -5%                  │   └── CPPRA-001: -£50
CPPRA-004: -£50                 ├── PR: "Router Disc"
(Chaos!)                        │   └── CPPRA-002: -£30
                                └── PR: "Monthly Disc"
                                    └── CPPRA-003: -10%
```

### Complete Hierarchy

```
PRICING RULE GROUP (PRG)
├── Purpose: Price Book / Promotion Campaign
├── Name: "Black Friday 2024"
├── Code: "BF2024"
├── Effective: Nov 25-30, 2024
│
└── contains (via PRG Association)
    │
    ▼
PRICING RULE (PR)
├── Purpose: Specific Discount Logic
├── Name: "BF Installation Discount"
├── Context: "cart"
├── Effective: Nov 25-30, 2024
│
└── linked via
    │
    ▼
CPPRA
├── Purpose: Links Product + Rule + Discount Amount
├── Commercial Product: "Internet Service"
├── Pricing Element Type: "INSTALLATION"
├── One-Off Adjustment: -£100
│
└── references
    │
    ▼
PRICE ITEM (Commercial Product)
├── Name: "Internet Service 100Mbps"
│
└── has (for charge-level pricing)
    │
    ▼
PRICE ELEMENT TYPE → PRICE ELEMENT
├── INSTALLATION → Standard: £99, Express: £149
├── ROUTER → Basic: £49, Advanced: £129
└── SERVICE → Monthly: £50/month
```

---

## 7. Complete Pricing Architecture

### Summary Table: Component Purposes

| Component | Object | Purpose | Without It |
|-----------|--------|---------|------------|
| **Price Item** | `cspmb__Price_Item__c` | Defines the PRODUCT | No products to sell |
| **Price Element Type** | `cspmb__Pricing_Element_Type__c` | Categories of charges | No charge breakdown |
| **Price Element** | `cspmb__Pricing_Element__c` | Actual BASE PRICES | No prices |
| **CPPRA** | `cspmb__Price_Item_Pricing_Rule_Association__c` | Links product + rule + discount | No targeted discounts |
| **Pricing Rule** | `cspmb__Pricing_Rule__c` | WHEN/WHERE discount applies | No time/context pricing |
| **Pricing Rule Group** | `cspmb__Pricing_Rule_Group__c` | Groups as PRICE BOOKS | No pricing scenarios |

### Visual Architecture

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                      COMPLETE CLOUDSENSE PRICING ARCHITECTURE                 ║
╠═══════════════════════════════════════════════════════════════════════════════╣
║                                                                               ║
║   ┌─────────────────────────────────────────────────────────────────────┐     ║
║   │                    CONFIGURATOR PRICING                             │     ║
║   │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │     ║
║   │   │ Attribute-   │  │ Rule-Based   │  │ Lookup Query │              │     ║
║   │   │ Based        │  │ Pricing      │  │ Based        │              │     ║
║   │   └──────────────┘  └──────────────┘  └──────────────┘              │     ║
║   └─────────────────────────────────────────────────────────────────────┘     ║
║                                    │                                          ║
║                                    ▼                                          ║
║   ┌─────────────────────────────────────────────────────────────────────┐     ║
║   │              PRODUCT & PRICING DATA MODEL (PPM)                     │     ║
║   │                                                                     │     ║
║   │   ┌───────────────────┐                                             │     ║
║   │   │ Pricing Rule Group│──┐                                          │     ║
║   │   │ (Price Book/Promo)│  │                                          │     ║
║   │   └───────────────────┘  │                                          │     ║
║   │            │             │                                          │     ║
║   │            ▼             │                                          │     ║
║   │   ┌───────────────────┐  │                                          │     ║
║   │   │   Pricing Rule    │◄─┘ PRG Association                          │     ║
║   │   │ (Date/Context)    │                                             │     ║
║   │   └───────────────────┘                                             │     ║
║   │            │                                                        │     ║
║   │            ▼                                                        │     ║
║   │   ┌───────────────────┐      ┌───────────────────┐                  │     ║
║   │   │      CPPRA        │─────►│   Price Item      │                  │     ║
║   │   │ (Discount Amount) │      │ (Commercial Prod) │                  │     ║
║   │   └───────────────────┘      └─────────┬─────────┘                  │     ║
║   │            │                           │                            │     ║
║   │            │ references                │ has many                   │     ║
║   │            ▼                           ▼                            │     ║
║   │   ┌───────────────────┐      ┌───────────────────┐                  │     ║
║   │   │Price Element Type │◄─────│  Price Element    │                  │     ║
║   │   │ (Charge Category) │      │  (Base Prices)    │                  │     ║
║   │   └───────────────────┘      └───────────────────┘                  │     ║
║   │                                                                     │     ║
║   └─────────────────────────────────────────────────────────────────────┘     ║
║                                    │                                          ║
║                                    ▼                                          ║
║   ┌─────────────────────────────────────────────────────────────────────┐     ║
║   │                      PRICING SERVICE                                │     ║
║   │                                                                     │     ║
║   │   • Evaluates Pricing Rule Groups                                   │     ║
║   │   • Activates Price Elements based on keys                          │     ║
║   │   • Applies CPPRA discounts                                         │     ║
║   │   • Returns final prices                                            │     ║
║   │                                                                     │     ║
║   └─────────────────────────────────────────────────────────────────────┘     ║
║                                                                               ║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

### Real-World Analogy

| CloudSense Component | Supermarket Analogy |
|---------------------|---------------------|
| **Price Element** | Price tag on shelf (Base price: £5.00) |
| **Price Item** | The product (Box of cereal) |
| **CPPRA** | "Buy 2 get £1 off" sticker on specific product |
| **Pricing Rule** | The promotion details (Valid Mon-Fri only) |
| **Pricing Rule Group** | The weekly flyer/catalog ("This Week's Deals") |

---

## Quick Reference

### When to Use Each Pricing Method

| Scenario | Recommended Method |
|----------|-------------------|
| Static prices that rarely change | Attribute-Based Pricing |
| Complex logic with few combinations | Rule-Based Pricing |
| Large pricing matrices | Lookup Query-Based Pricing |
| Multiple charge components | Charge Level Pricing |
| Time-limited promotions | Pricing Rules with Date Effectivity |
| Customer-specific pricing | Multiple Pricing Rule Groups |
| Negotiated enterprise rates | Frame Agreements with CPPRAs |

### Object API Names Reference

| Component | API Name |
|-----------|----------|
| Commercial Product (Price Item) | `cspmb__Price_Item__c` |
| Price Element Type | `cspmb__Pricing_Element_Type__c` |
| Price Element | `cspmb__Pricing_Element__c` |
| Pricing Rule Group | `cspmb__Pricing_Rule_Group__c` |
| Pricing Rule | `cspmb__Pricing_Rule__c` |
| Pricing Rule Group Association | `cspmb__Pricing_Rule_Group_Association__c` |
| CPPRA | `cspmb__Price_Item_Pricing_Rule_Association__c` |

---

*Document Version: 1.0*
*Last Updated: January 2026*
*Based on CloudSense R36 MR1 Documentation*
