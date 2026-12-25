# Architecture — AI Product Listing Generator

## Overview

Generates ready-to-publish product listings — SEO title, description and tags in English and Arabic — from basic product details.

## Flow

```text
Product details entered -> Listing generated (title, description, tags) -> Seller reviews and copies into Shopify
```

## Demo vs production

| Layer | This demo | Production build |
|---|---|---|
| Interface | Static page (`index.html`) | Same UI embedded in store/admin, or chat channel |
| Logic | Client-side JavaScript simulation | n8n workflow / API service |
| Data | Sample data in the browser | Shopify/WooCommerce, Google Sheets or CRM |
| Messaging | Simulated messages | WhatsApp Business API / email provider |
| Credentials | None | Client's own accounts, connected by the client |

## Design decisions

- **Human in the loop:** automation prepares and drafts; a person approves
  refunds, complaints and exceptions.
- **No stored secrets:** credentials are never committed; production uses
  placeholder credential slots ("connect yours").
- **Channel-first:** flows are designed around WhatsApp, where COD customers
  in Morocco and the Gulf already order.
