# Auto-sync

Auto-sync keeps your translations up to date when you change your store. When you add a product or edit a description, the change is translated with AI into the languages you switched on, without you starting a translation.

Auto-sync is included from the **Starter** plan and uses your plan's [AI words](ai-translation.md#ai-words).

## How often it syncs

| Plan | Auto-sync |
| --- | --- |
| Free | Not included |
| Starter | Once a week |
| Growth | Once a day |
| Pro | About 5 minutes after you change a product or collection; everything else once a day |

"Everything else" includes pages, blog posts, menus, metafields, metaobjects, theme text and the rest of your store's content.

## Turn it on

1. Open **AI translation** in the app menu.
2. Under **Auto-sync**, switch on each language you want to keep up to date.

Auto-sync is off for every language until you switch it on. The first sync runs within a minute or two; after that it follows your plan's schedule. The section shows when the last and next full sync run.

!!! tip
    The first sync of a language also translates anything in it that isn't translated yet, so it can use a lot of AI words at once. To see how many, count your store's words on the **Dashboard** and check the estimate under **Translate a language with AI** on the same page.

## What it translates

* **Empty fields:** new products, new pages and any other text without a translation yet.
* **Outdated translations made by AI:** fields whose original text changed after the AI translated them.

Translations you wrote or edited yourself are **never replaced**, whether you made them in Bayanly, by [CSV import](import-export.md) or in another app. When their original text changes, they stay marked as **outdated** so you can update them in the editor.

Notifications and packing slips aren't synced, because they're long and rarely change. Translate them under **Translate a language with AI** on the same page.

## How AI words are counted

* A changed field is translated in full: changing one word in a 300-word description uses 300 words.
* Each language counts separately: with Arabic and French switched on, that change uses 600 words.
* A field changed several times between syncs is translated only once.
* With [your own API key](ai-translation.md#your-own-api-key) on the Pro plan, there's no word limit.

## When AI words run out

Auto-sync pauses and the **AI translation** page shows **Auto-sync is paused**. Changes stay marked as outdated until your words reset, or until you [upgrade your plan](plans-billing.md) for more words. Auto-sync then continues on its own.

## Recently auto-translated

The **Auto-sync** section lists the latest syncs that translated something: when, which language, how many fields and how many AI words. While a sync is running, its progress shows under **Translate a language with AI**, with a **Stop** button. Stopping it keeps everything translated so far; the next sync carries on.

## Turn it off

Switch the language off under **Auto-sync**. Translations already made stay in your store.
