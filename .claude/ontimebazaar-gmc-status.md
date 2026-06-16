# Ontimebazaar — Google Merchant Center Status
# Store: www.ontimebazaar.com | GMC Account: 5779178535 | Shopify: Basic plan | USD

## ✅ COMPLETED — DO NOT REPEAT

### 2026-06-16 — Shopify + GMC Fix Session

1. **2 DRAFT products → ACTIVE**
   - 2-Pack Stainless Steel Sink Strainers (ID: 9335212900660)
   - Plush Hoodie Blanket (ID: 9335215292724)

2. **All 50 products: google_product_category set**
   - Every product now has a Google product category metafield (namespace: google, key: google_product_category)
   - Also set condition: "new" on all 50 products

3. **All products: custom_product + identifier_exists confirmed**
   - google.custom_product = true (no GTIN — private label)
   - google.identifier_exists = false

4. **Removed promotional discount codes from 3 product descriptions**
   - "GLOW20" removed from: Foldable Dust-Proof Storage Bag (9331638436148)
   - "DESK15" removed from: Magnetic Under-Desk Cable Organizer (9331638599988)
   - "DESK15" removed from: 3-in-1 Foldable MagSafe Charging Station (9331638763828)

## ⏳ PENDING — USER MUST DO MANUALLY

1. **Fix Privacy Policy** (broken Liquid variables: {{ shop_name }}, {{ email }}, etc.)
   - Shopify Admin → Settings → Policies → Privacy Policy
   - Delete content → click "Create from template" → replace {{ shop_name }} with Ontimebazaar, {{ email }} with info@ontimebazaar.com → Save
   - STATUS: NOT done yet (Shopify API blocked write_legal_policies scope)

2. **Request GMC Review for Misrepresentation**
   - merchants.google.com → Account issues → Misrepresentation → Request review
   - May need government ID upload
   - STATUS: Not done yet — user needs Google login

## KNOWN ISSUES AT START OF SESSION
- GMC account suspended for "Misrepresentation" (email received 2026-06-15)
- Root causes: broken Privacy Policy template + promo codes in descriptions (promo codes now fixed)
- All 50 products were missing google_product_category (now fixed)
