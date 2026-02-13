## You've saved the recipe. Now what?

We've all been there. You're scrolling TikTok, you see Eitan make the most incredible pasta, and you think *I'm definitely making that this weekend.* You save the video. You screenshot the ingredient list. And then... nothing. The video gets buried under 47 other saves, the screenshot disappears into your camera roll, and you order takeout again.

I save dozens of recipes a month and cook maybe two of them. Not because I don't want to cook, but because the gap between finding a recipe and actually making it is filled with friction that no existing app fully solves. There are recipe managers that collect links. Grocery apps that organize shopping lists. Inventory trackers that log what's in your fridge. But they all stop short. You end up bouncing between three different apps, manually copying ingredients from one into another, and still losing track of what you actually have at home. Nobody closes the full loop from discovery to dinner.

It's not a motivation problem. It's an design problem.

And if you share a kitchen with roommates, a partner, or family, every friction point multiplies. Who bought what? What's already in the pantry? Who can't eat peanuts? These are small questions that kill cooking momentum before it starts.

That's why I built Soufflé.

## What Soufflé does

Soufflé turns saved recipes into home-cooked meals. The whole app is built around one core loop: save a recipe → know what's in your kitchen → shop only what's missing → cook step-by-step → your pantry updates automatically and everything syncs to your household.

**Import any recipe instantly.**

Paste a link from TikTok, a food blog, anywhere. The AI processes the actual video — not just the caption — catching ingredients shown on screen and instructions only mentioned out loud. The recipe lands in your library, organized and ready to cook.

![Pasting a recipe link and watching the full ingredient list and instructions populate automatically](https://github.com/user-attachments/assets/5cabf3b1-6df3-46c4-880e-7478422989ea)

**Know what's already in your kitchen.** 

Scan packaged items with the barcode scanner, which captures package size, servings, and ingredients automatically. For produce, meats, and whole foods, the visual food scanner lets you quick-add items just by pointing your camera. Your pantry tracks what you have and when things are expiring so nothing goes to waste.

![Scanning a barcode and watching the item, package size, and expiration populate in the pantry](https://github.com/user-attachments/assets/bdbb1d8e-23a6-47bd-92fb-50285e888bf3)

![Scanning a whole food item](https://github.com/user-attachments/assets/ee9e880f-4834-4982-aa43-7f44f6153d71)

**Shop only for what you need.** 

Tap a recipe and Soufflé cross-references the ingredients against your pantry — even when the names don't match. "Scallions" in a recipe matches "green onions" in your pantry. It builds a shopping list with only what's missing. No duplicates, no guesswork, no buying garlic for the fifth time because you forgot you already had three heads.

**Cook with confidence.** 

Step-by-step cooking mode walks you through each instruction at your own pace. When you finish, the app automatically deducts what you used from your pantry. No manual bookkeeping.

**Built for households, not just individuals.** 

Everyone in your home sees the same pantry. When your roommate scans the groceries they just bought, the items show up for you instantly. No more double-buying. Every household member sets their own dietary preferences and allergens, and on every recipe page, Soufflé shows exactly who can safely eat it. Three out of four people can have it? That's still dinner. You just know who needs a swap.

**Cook tonight, waste less tomorrow.** 

Missing an ingredient? Soufflé offers AI-powered substitutions so you can still cook instead of making another grocery run. Behind the scenes, the app tracks your household's usage patterns and food waste, giving you real data on how to save money and throw away less.

## Who this is for and how they get hooked

Soufflé is built for the generation that discovers recipes on TikTok and Instagram but rarely makes it to the kitchen. They're motivated. They save the video, they want to cook. But they're also the demographic most likely to let groceries expire in the back of the fridge because they lost track of what they bought and when. They're not bad cooks. They just don't have a system.

The first "wow" moment happens during onboarding, before a user even touches the core loop. The app asks them to scan a single item's barcode, and instantly their pantry has a real entry with the product name, package size, and expiration date populated automatically. That one scan makes the value of the app tangible in about three seconds. From there, the loop takes over: they import a recipe they've been meaning to make, the app tells them exactly what they're missing, and suddenly the gap between "I saved this" and "I'm making this" disappears.

The 14-day trial is calibrated to this activation arc. Most users will go through the full import → pantry → shop → cook loop two or three times within two weeks. By then, the pantry is populated, the expiration tracking is surfacing useful nudges, and the app has become part of how they run their kitchen. They convert because the tool has already changed their behavior, not because a trial is about to expire.

## How Soufflé thinks

Soufflé's core promise is that your pantry is always accurate. The moment it isn't, the shopping list breaks, the consumption tracking breaks, and the whole loop falls apart. Every technical decision works backward from that constraint.

**Barcode scanning is the primary entry point** not because it's the easiest to build, but because it's the only input method that gives me package size, serving count, and a full ingredient list programmatically. That data is what lets Soufflé tell you "you have 200g of flour but this recipe needs 350g" instead of just "you have flour." Those same ingredient lists also power allergen detection: every household member's safety indicators are calculated automatically from data the scanner already captured, with zero manual input.

**The visual food scanner exists because not everything has a barcode.** Produce, meats, bulk bin items. These are some of the most perishable things in your kitchen and would be a complete blind spot without it. The tradeoff is deliberate: visual scanning prioritizes speed and ease over granularity, giving you item counts rather than exact weights. For whole foods that move fast and vary in size, that's the right call.

**Auto-consumption after cooking closes the other half of the loop.** A pantry that only tracks what goes in becomes inaccurate within a week. Once users stop trusting the inventory, they stop trusting the shopping list, and the app stops being useful. Deducting ingredients automatically after cooking mode completes keeps the pantry honest without asking users to do bookkeeping they'd abandon after day two.

**Allergen indicators are shown per-recipe rather than used as a global filter.** Hiding recipes from the household isn't the right move. If most of the family can eat a dish, it's still worth making. You just need to know who needs a substitution at a glance.

This is the same class of problem I work on in my day job. I'm a backend software engineer at AWS, where I build and scale distributed systems on Elastic Container Registry, handling data storage, delivery, and consistency at massive scale. Soufflé is a different domain, but the core challenge is identical: keeping distributed state reliable (pantry inventory, recipe ingredients, household state, allergen profiles) across multiple users in real time so that everything downstream can trust it.

## Monetization strategy

Soufflé uses a hard paywall with a 14-day free trial. The trial length isn't arbitrary. The app's value only clicks once someone has gone through the full loop a few times: import a recipe, check what's in the pantry, generate a shopping list, cook, and watch the pantry update itself. That takes at least two or three cooking cycles to really land. Fourteen days gives users enough runway to build that habit and see the benefit firsthand, so they're converting because the app has already changed how they run their kitchen, not because a trial clock is running out.

The trial converts to a yearly plan at $34.99/year, the primary subscription. A monthly option at $4.99/month is available but intentionally has no trial attached, nudging users toward the annual commitment that maximizes LTV. These are starting hypotheses, and the infrastructure is already in place to test them.

The entire monetization layer is built on RevenueCat. Subscription products are managed through Offerings and Packages rather than being hardcoded, so I can adjust pricing remotely without shipping an app update. The paywall itself is built with RevenueCat's Paywall templates and loaded via the SDK. I've already changed pricing and copy through the dashboard without touching code. Feature access is gated through Entitlements, keeping purchase logic cleanly separated from feature logic. And because the paywall is fully remote, I can run A/B tests through RevenueCat's Experiments (trial length, price anchoring, paywall placement) without waiting on App Store review cycles.

## Where this goes after launch

The MVP closes the core loop, but two features are next on the roadmap. First, hands-free cooking mode with voice guidance. Cooking is the one moment where you can't touch your phone, and I want users to be able to say "next step" or "how do I mince garlic?" and get a response without ever putting down the knife. Second, AI-generated recipes based on what's already in your pantry and what's about to expire. Not every meal starts with inspiration from a video. Sometimes it's Tuesday night and you need to use up what you have before it goes bad. When the app starts turning potential waste into dinner, the subscription pays for itself.

## About me

I'm a backend software engineer at AWS working on distributed systems. I built Soufflé because the recipe graveyard problem is personal. I wanted the tool I wished I had in my own kitchen. Building it gave me the chance to bring the distributed systems thinking from my day job to a consumer product where the same fundamentals apply: keep the data consistent, keep it in sync, and make sure everything downstream can trust it.