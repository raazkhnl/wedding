# Nepali Wedding Invitation

A customizable, responsive wedding invitation built as a single HTML page. The current page is personalized for Chiranjivi Panthi and Nirmala Poudel; use it as a starting point for another celebration.

## Preview

Open [index.html](./index.html) in a browser. There is no build step or package installation.

## Customize the invitation

Edit `index.html` in a text editor. Search for the existing names and values, then update every matching section so the page, share message, and calendar event stay consistent.

| What to change                                       | Where to look                                                                                                                               |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Couple's names, invitation title, and social preview | `<title>`, description/Open Graph metadata, opening curtain, hero, couple cards, footer, and the `copy-invite-btn` handler                  |
| Parents, addresses, and family members               | Invitation text and the `FAMILY_DATA` array                                                                                                 |
| Dates and event times                                | Event cards, the `TARGETS` object, RSVP event options, and the `downloadIcs` function                                                       |
| Venue and directions                                 | Venue section, map link, and the invitation text copied for WhatsApp                                                                        |
| Phone numbers                                        | Contact section and the WhatsApp invitation text                                                                                            |
| Nepali, English, and bilingual wording               | The `I18N` dictionary (`ne`, `en`, and `dual`) plus any visible text not controlled by `data-i18n`                                          |
| Photos                                               | Replace the relevant embedded `data:image/...` image `src` values with paths to your own image files, and add those files to the repository |

Check the page after editing each group of details. In particular, verify the Bikram Sambat and Gregorian dates, time zone, map and phone links, and the copied invitation text. Keep the document's UTF-8 encoding and `lang="ne"` attribute so Nepali text displays correctly.

### Nepali font and external resources

The page uses **Noto Serif Devanagari** for Nepali text and Cormorant Garamond/Inter for Latin text. Fonts are loaded from Google Fonts; Tailwind CSS, Lucide icons, and confetti are loaded from public CDNs. An internet connection is needed for those resources. Nepali characters use a system serif fallback if the web font cannot load.

### RSVP behavior

RSVP entries are saved in the visitor's browser using `localStorage`; they are **not sent to the couple or stored in a shared database**. Responses are only visible in the same browser that submitted them. Connect a backend or a form service if you need to collect responses centrally, and review its privacy implications before publishing.

## Publish with GitHub Pages

1. Push this repository to GitHub.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/(root)` folder, then save.
4. Once GitHub Pages finishes deploying, open the URL shown in the Pages settings and add `/index.html` to its end.

For a shorter site URL that opens the invitation at the repository root, rename the HTML file to `index.html` before pushing. If you publish the personalized example publicly, first decide whether the displayed contact details and family information should be public.
