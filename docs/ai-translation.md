# AI translation

AI translates your store the way a native copywriter for your store would: natural and on-brand, not word for word. It follows your [glossary](#glossary) and keeps HTML, links and `{{ placeholders }}` exactly as they are. If an AI result changes them, it's skipped instead of saved.

AI translation is included from the **Starter** plan. See [Plans & billing](plans-billing.md).

## Translate one page

1. Open a product, collection, page or any other item in the editor, or a group on the [Theme content](theme-content.md) page.
2. Click **AI** next to a field to translate just that field, or **Translate empty fields with AI** at the top to fill every empty field.
3. Review the translations and click **Save**. Nothing is saved until you do.

## Translate selected products or collections

1. Open **Products** or **Collections** in the app menu and choose the language.
2. Tick the items you want, or click **Select all on this page**.
3. Click **Translate selected with AI**.

The translation runs in the background like a whole language (below); its progress shows on the **AI translation** page. Only empty fields are filled.

## Translate a whole language

1. Open **AI translation** in the app menu.
2. Under **Translate a language with AI**, choose the language and the content to translate.
3. Optionally tick **Also update outdated translations** to re-translate fields whose original text changed since they were translated.
4. Click **Translate with AI**.

If every field already has a translation, the app says that nothing needed translating.

The translation runs in the background, so you can leave the page. Each batch is saved as soon as it's done. Click **Stop** at any time; everything translated until then is kept.

Theme content is translated in your live theme. To prepare an unpublished theme, use the AI buttons on the [Theme content](theme-content.md) page.

Only fields without a translation are filled (plus outdated ones, if you chose that). Translations you wrote yourself are never replaced.

To keep a language up to date automatically when you change your store, switch on [Auto-sync](auto-sync.md).

!!! tip
    Count your store's words on the **Dashboard** first. The AI translation page then shows about how many words a language needs, and whether you have enough left this month.

## AI words

Each plan includes a number of AI words per month, shown at the top of the **AI translation** page. Only the words of your original text count, and only for fields that were translated. If you run out during a translation, it stops and keeps what was translated. Words reset every 30 days.

## Glossary

Use the glossary for words the AI should treat in a fixed way:

* **Keep as is:** never translate, for example your brand or product line names.
* **Always translate as:** always use your chosen translation for a word.

A rule can apply to all languages or just one.

## Your own API key

On the **Pro** plan you can use your own Anthropic API key. Translation then has no monthly word limit, and Anthropic bills your account for what you use.

1. Create a key at [console.anthropic.com](https://console.anthropic.com/settings/keys).
2. On the **AI translation** page, paste it under **Your own API key** and click **Save key**.

The key is checked, stored encrypted and only used to translate your store. Click **Remove key** to go back to the plan's AI words.

## Privacy

To translate, the text being translated and your glossary are sent to Anthropic, which provides the AI model. Customer information is never sent. See the [privacy policy](https://translate-studio-03ie.onrender.com/privacy).
