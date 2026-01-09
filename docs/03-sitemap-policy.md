# 03. Sitemap Policy


**Document type:** Technical SEO Policy  
**Version:** v1.0  
**Date:** 2026-01-07  
**Author:** Sung Yun Park(Ian)  
**Applies to:** B2C used-car sales platform (CSR-based)


## 01. Background & Purpose

This project involved a **CSR-based B2C used-car sales platform**
where vehicle detail pages are SEO-critical
but not always easily discovered by search engines.

Because CSR delays content availability during crawling,
the sitemap was designed to serve as a **primary crawl guidance mechanism**
rather than a passive SEO artifact.

The goal of this sitemap policy is to ensure:
- predictable discovery of on-sale inventory
- accurate reflection of vehicle lifecycle changes
- minimal crawl waste on low-value or invalid pages

---

## 02. Scope of Sitemap

The sitemap is intentionally **limited in scope**.

It includes only:
- vehicle listing pages
- vehicle detail pages that are currently **On Sale**

It does NOT aim to:
- represent all site URLs
- optimize crawl frequency
- influence ranking signals

The sitemap is treated as a **discovery and lifecycle control tool**.

---

## 03. URL Inclusion Policy

A vehicle detail page is included in `sitemap.xml` only if all conditions below are met:
- vehicle status = **On Sale**
- page is **publicly accessible**
- page is not hidden, private, or internal

This ensures that the sitemap represents
only **index-worthy, revenue-relevant inventory**.

---

## 04. URL Exclusion Policy

The following pages are explicitly excluded:
- **Sold** vehicles
- temporary, hidden, or private vehicles
- admin or internal-only pages

When a vehicle transitions from **On Sale → Sold**:
- its URL is **removed** from the sitemap
- no `lastmod` update is performed for the sold state

This prevents search engines from:
- re-crawling expired inventory
- wasting crawl budget on non-relevant pages

---

## 05. `lastmod` Policy

### 5.1 Source of `lastmod`

`lastmod` is derived from the vehicle’s **actual last-updated timestamp**
in the database.

The value represents **meaningful content change**,
not sitemap regeneration time.

### 5.2 When `lastmod` is updated

`lastmod` is updated only when:
- a new vehicle becomes **On Sale**
- important data of an on-sale vehicle changes  
  (e.g., price, mileage, core specifications)

### 5.3 When `lastmod` is NOT updated

- when a vehicle becomes **Sold**
- when the sitemap is regenerated without content change

This avoids misleading freshness signals.

---

## 06. Update & Generation Strategy

The sitemap is generated automatically from the **current database state**.
- It is **fully auto-generated**
- URLs are not manually added or removed
- data source is always the **current database state**

**Inclusion Logic**:
- On Sale → included
- Sold → excluded

This approach keeps sitemap behavior **deterministic**, **testable** and aligned with the business lifecycle

---

## 07. Design Decisions & Trade-offs

### 7.1 Why only on-sale vehicles?

Including sold vehicles was considered but rejected because:
- they provide low SEO value
- they increase crawl noise
- they complicate lifecycle signaling

### 7.2 Why exclude `changefreq` and `priority`?

These fields were intentionally omitted because:
- search engines do not reliably use them  
  (ref: https://developers.google.com/search/blog/2023/06/sitemaps-lastmod-ping)
- they introduce subjective assumptions
- they reduce policy clarity

---

## 08. QA & Validation

These checks ensure sitemap behavior remains consistent with the defined policy.

After implementation, the following must be verified:
- `/sitemap.xml` is publicly accessible
- XML structure is valid
- only **On Sale** vehicles are listed
- **Sold** vehicles are removed promptly
- `lastmod` changes only on meaningful content updates
