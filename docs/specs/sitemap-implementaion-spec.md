# Sitemap Implementation Specification

**Document type:** Technical Specification  
**Version:** v1.0  
**Date:** 2026-01-08  
**Author:** Sung Yun Park (Ian)  
**Status:** Implemented (Production)

---

## 01. Purpose

This document specifies the **technical implementation requirements** for the sitemap described in the *Sitemap Policy*.

The goal of this specification is to ensure that:
- sitemap generation follows the defined policy exactly
- implementation behavior is deterministic and testable
- engineering decisions are aligned with SEO intent

---

## 02. Endpoint Definition

- **Path:** `/sitemap.xml`
- **Method:** `GET`
- **Authentication:** Not required
- **Response format:** `application/xml`
- **Public access:** Required

The endpoint must be accessible by:
- search engine crawlers
- browser requests
- Search Console validation tools

---

## 03. Data Source

The sitemap must be generated from the **current production database**.

Required data fields:
- vehicle ID
- vehicle status
- last updated timestamp
- public visibility flag

The implementation must not rely on:
- cached URL lists
- static files
- manual inputs

---

## 04. URL Selection Logic

A vehicle URL is included in the sitemap only when all conditions below are met:
- vehicle status = **On Sale**
- vehicle is **publicly accessible**
- vehicle is not hidden or internal

If any condition fails, the URL must be excluded.

---

## 05. URL Format

Each sitemap entry must use the **canonical vehicle detail URL**.

Example:
https://www.example.com/buy/bmw-1437

Legacy or parameter-based URLs must not be included.

---

## 06. XML Structure

Each sitemap entry must follow this structure:

<url>
  <loc>https://www.example.com/buy/bmw-1437</loc>
  <lastmod>2026-01-05</lastmod>
</url>

Constraints:
- `<loc>` is mandatory
- `<lastmod>` is mandatory for on-sale vehicles
- `changefreq` and `priority` must not be included

---

## 07. lastmod Calculation Rules

### 7.1 Source

`lastmod` must be derived from the vehicle’s **last updated timestamp**
in the database.

It must represent:
- the date (year, month, and day) of the last meaningful update
- meaningful content changes
- not sitemap regeneration time

---

### 7.2 Update Conditions

`lastmod` must be updated when:
- a vehicle is newly created and becomes **On Sale**
- important vehicle attributes change  
  (e.g., price, mileage, core specifications)

---

### 7.3 Exclusion Conditions

`lastmod` must NOT be updated when:
- a vehicle transitions to **Sold**
- the sitemap is regenerated without content change

When a vehicle becomes **Sold**:
- the URL must be removed from the sitemap

---

## 08. Generation Strategy

- `sitemap.xml` must be generated **dynamically**
- URLs must not be hard-coded
- generation must reflect the **real-time database state**

Inclusion logic:
- On Sale → included
- Sold → excluded

---

## 09. robots.txt Integration

The following directive must be present in `robots.txt`:

Sitemap: https://www.example.com/sitemap.xml

This must be deployed together with the sitemap endpoint.

---

## 10. Error Handling & Edge Cases

- If no on-sale vehicles exist:
  - `sitemap.xml` must still return valid XML
- If a vehicle record is partially missing:
  - the URL must be excluded
- Sitemap generation errors must not:
  - expose internal errors
  - return non-200 HTTP responses

---

## 11. QA Checklist

The following conditions must be verified after deployment:
- `/sitemap.xml` returns HTTP 200
- XML is valid and parsable
- only on-sale vehicle URLs are included
- sold vehicle URLs are excluded
- `lastmod` reflects real content updates
- no legacy or parameter-based URLs appear

---

## 12. Relationship to Policy

This specification implements the rules defined in:
- `docs/03-sitemap-policy.md`

Any deviation from this specification must be reviewed and reflected in the policy document.
