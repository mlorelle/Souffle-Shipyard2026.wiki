Soufflé is a seven-service backend written in Go with a native SwiftUI iOS client. The architecture is designed around one constraint: pantry state has to stay accurate and in sync across every user in a household in real time, because the moment it isn't, the shopping list, consumption tracking, and allergen detection all break.

---

## Tech Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| iOS Client | SwiftUI, Swift 5.9+ | iOS 17+, SPM for dependencies |
| Backend | Go 1.25, Gin | 7 microservices, REST + gRPC |
| Database | AWS DynamoDB | 17 tables, pay-per-request billing |
| Auth | Supabase + Twilio | Phone/email OTP, JWT tokens |
| Real-Time | Server-Sent Events | Household-scoped live updates |
| AI | Google Gemini 3 Flash | Vision + Text |
| Semantic Search | Pinecone | Vector-based ingredient matching |
| Infra | DigitalOcean, Docker, Traefik | Rate limiting, TLS via Let's Encrypt |
| Subscriptions | RevenueCat | iOS SDK v5.58 + RevenueCatUI paywalls |

---

## Backend Architecture

| Service | Responsibility |
|---------|----------------|
| user-service | Auth, profiles, preferences, Supabase webhooks |
| household-service | Households, members, invitations, appliances |
| inventory-service | Pantry ingredients, expiration tracking |
| consumption-service | Cost analytics, waste tracking, rollback support |
| grocery-list-service | Shopping lists, item management |
| recipe-service | Recipe CRUD, URL/image/video import, Gemini extraction |
| sse-gateway | Real-time event broadcasting (HTTP only) |

**Shared packages** (`pkg/`) provide auth middleware, DynamoDB client, RabbitMQ pub/sub, error types, structured logging (Zap), resilience (circuit breakers + retry), and 7 protobuf service definitions.

---

## iOS Architecture

The iOS app (`Souffle/`) follows a feature-based structure with shared design system tokens (colors, spacing, haptics).

**Networking** uses two channels: a REST `APIClient` singleton (with automatic 401 → token refresh → retry) for CRUD operations, and an `SSEClient` for real-time household events with exponential backoff reconnection (up to 5 attempts).

**Bootstrap sequence**: check auth → load user data → load households → connect SSE → ready. A lightweight path exists for onboarding to avoid loading everything before the user has signed up.

---

## Recipe Import and Extraction

This is one of Soufflé's key differentiators. Most recipe import tools read the text description or metadata of a video post, which only works if the creator actually wrote out the full recipe in the caption. Many don't.

Soufflé takes a different approach. When a user pastes a link, the recipe-service fetches the content and processes it through Gemini's multi-modal capabilities. For video content (TikTok, Instagram Reels), this means actually processing the video itself and its transcription, not just scraping the description. Gemini analyzes the visual content, spoken instructions, and on-screen text-captions to extract:

- Complete ingredient list with quantities and units, indexed to specific steps
- Step-by-step cooking instructions in order
- Cooking times, temperatures, and technique notes
- Serving size

This multi-modal extraction catches subtleties that text-only scraping misses entirely: ingredients that are shown but never mentioned in the caption, verbal instructions like "a generous pinch of salt" that don't appear in any written description, and technique details that are only demonstrated visually. The result is a significantly higher-quality recipe import compared to apps that depend on the creator having written everything out.

For blog and website links, Gemini processes the page content to extract structured recipe data regardless of how the site formats it, handling the wide variety of recipe page layouts without needing per-site parsers.

---

## Barcode Scanning and Product Lookup

Rather than relying on third-party barcode APIs (which typically wrap the same public data behind rate limits and expensive pricing tiers), Soufflé uses a self-made and host product lookup system built from Open Food Facts and USDA database dumps.

The raw Open Food Facts data was cleaned and sanitized to fit Soufflé's exact data model, stripping out irrelevant fields and normalizing inconsistencies across the dataset. This cleaned data powers a local lookup table that resolves barcodes in milliseconds with no external API calls, no rate limiting, and no per-request costs.

A barcode scan returns:

- Product name and brand
- Package size and serving count
- Full ingredient list (which also powers allergen detection downstream)
- Nutritional information

This approach gives Soufflé the granularity that makes the rest of the app work. Because the scanner captures package size and serving count programmatically, the pantry can track "200g of flour" instead of just "flour," which is what lets the shopping list tell you exactly how much more you need for a recipe.

---

## Visual Food Scanner

Not everything has a barcode. Produce, meats, and bulk bin items are some of the most perishable things in a kitchen and would be a complete blind spot without another input method.

The visual food scanner uses Gemini's vision capabilities with a specific prompt engineered to identify food items from a camera frame and return structured JSON matching Soufflé's ingredient model. The user points their camera, and Gemini classifies what it sees and returns item names and estimated counts.

The tradeoff here is deliberate: visual scanning prioritizes speed and ease over granularity, returning item counts rather than exact weights. For produce that varies in size and moves fast through a kitchen, that's the right balance. Getting an apple into the pantry in two seconds matters more than knowing whether it weighs 180g or 200g.

---

## Smart Shopping List

When a user taps a recipe to generate a shopping list, Soufflé needs to figure out which ingredients they already have and how much of each. This is harder than string matching because recipe ingredients and pantry items rarely use the same names. A recipe might call for "2 cloves of garlic" while the pantry has "garlic bulb" from a barcode scan.

Soufflé uses Pinecone for semantic ingredient matching. Recipe ingredients are embedded and compared against the user's pantry items using vector similarity, so "chicken breast" matches "boneless skinless chicken" and "scallions" matches "green onions" without needing a hand-built synonym table.

Once a semantic match is found, the system checks with the inventory-service to compare actual quantities. The unit conversion engine (described below in auto-consumption) handles cases where the recipe and pantry use different units. Only the delta (what's missing or insufficient) ends up on the shopping list.

---

## Auto-Consumption and Unit Conversion

When a recipe is marked as cooked, the system needs to deduct the right amounts from the pantry. This is the most technically involved part of the app because it has to handle unit mismatches, partial inventory, and edge cases gracefully.

The flow works as follows:

1. **Ingredient matching**: Pinecone matches recipe ingredients to pantry items using semantic understanding
2. **Serving scaling**: Quantities are scaled based on actual servings cooked vs. the recipe's base serving size
3. **Unit conversion**: A canonical conversion system handles translations between units (cups → ml → grams), flags invalid conversions (e.g., weight-to-volume without a density), and applies proper rounding
4. **Atomic deduction**: Matched quantities are deducted from inventory in a single operation

Partial success is by design. If an ingredient can't be matched or the pantry doesn't have enough, that ingredient is skipped and the recipe still completes. The system doesn't block a user from finishing a cook because of a data gap.

Every deduction is recorded with before/after quantity snapshots and is reversible for 7 days. A rollback restores the exact amounts without re-running the conversion logic, using the stored snapshots directly.

---

## Allergen Detection

Allergen detection is fully automated from data the barcode scanner already captures. When a packaged item is scanned, its full ingredient list is stored in the pantry. The system compares these ingredient lists against known triggers for each allergen category (nuts, dairy, gluten, shellfish, etc.) and flags matches.

On the recipe side, the same comparison runs against the recipe's extracted ingredient list. Each household member's allergen preferences are checked against the flagged allergens, and the recipe detail page shows per-member safety indicators: who can eat it safely and who needs a substitution.

This runs per-recipe rather than as a global filter. The design decision is intentional: if three out of four household members can safely eat a dish, it's still worth surfacing. Hiding it entirely would mean the household misses a meal that works for most of them.

---

## Real-Time Event System

Events flow end-to-end through five stages:

1. **Service publishes**: e.g., grocery-list-service publishes `shopping.item.checked` to RabbitMQ's `souffle.events` topic exchange
2. **RabbitMQ routes**: routing key matches subscriber patterns (e.g., `shopping.#`)
3. **SSE Gateway consumes**: subscribes to `shopping.#`, `inventory.#`, `recipe.#`, `household.#` and broadcasts to the in-memory Hub
4. **Hub delivers**: serializes the event once, sends to all SSE clients connected for that household (non-blocking channel send, drops if full)
5. **iOS client dispatches**: `SSEClient` receives the stream, `SyncManager` routes by event type, posts `NSNotification`s that views observe to refresh

Currently only the **grocery-list-service** publishes events, with 13 active event types covering list CRUD, item operations, and presence/viewing for collaborative list editing. Event types for the other domains (user, household, inventory, recipe, cooking session, scan session) are defined in `pkg/events/types.go` but not yet wired up with publishers. The SSE Gateway already subscribes to those routing patterns (`inventory.#`, `recipe.#`, `household.#`), so enabling them is a matter of adding publishers to each service. Each event carries a household scope, user ID, correlation ID for tracing, and an arbitrary data payload.

---

## RevenueCat Integration

### SDK Setup

`RevenueCatManager` is a singleton `ObservableObject` initialized in `RootView.onAppear`. It calls `Purchases.configure(withAPIKey:)` with the app's public API key, sets itself as the `PurchasesDelegate`, then immediately fetches customer info and offerings.

### Entitlement Model

A single entitlement, **"Souffle Pro"**, gates all premium features. Subscription status is tracked via a published `hasActiveSubscription` boolean, checked against `customerInfo.entitlements["Souffle Pro"]?.isActive`.

### Purchase and Restore

Purchases use `Purchases.shared.purchase(package:)` (async/await). The manager exposes convenience properties for `monthlyPackage`, `annualPackage`, and `availablePackages` from the current offering. Restore calls `Purchases.shared.restorePurchases()`. Both update `hasActiveSubscription` on completion.

### Paywall UI

The app uses **RevenueCatUI's `PaywallView`** with no custom paywall UI. It's presented as a full-screen cover with `onPurchaseCompleted` and `onRestoreCompleted` callbacks that update subscription state and dismiss. The same component is used in two contexts: the onboarding flow (without a close button, forcing interaction) and the profile/settings flow (with close button).

### Subscription Status Lifecycle

Status is refreshed at four points: (1) on SDK configure at app launch, (2) on app foreground via `scenePhase` change, (3) reactively via `PurchasesDelegate.purchases(_:receivedUpdated:)` when RevenueCat detects a change, and (4) on-demand via `verifyActiveSubscription()` which does a fresh server-side check.

### Onboarding Gate

After OTP verification, the app calls `verifyActiveSubscription()`. If the user already has an active subscription (returning user), onboarding skips the paywall and completes immediately. Otherwise, the paywall screen is shown.

### Client-Only Validation

Subscription enforcement is entirely client-side. The backend User model includes `subscription_tier` and `subscription_expires` fields (defaulting to `"free"`), but there are no RevenueCat webhooks or server-side receipt validation. Since the app uses a hard paywall where premium features are inaccessible without a subscription, client-side checking via the RevenueCat SDK is sufficient. The backend fields exist for potential future use (e.g., server-side feature gating or analytics) but are not actively synced.