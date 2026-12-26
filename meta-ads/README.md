# Meta ads page: how to push it

One hidden page for outreach. It lives at https://southofsomewhere.studio/meta-ads/

1. Unzip and put the whole `meta-ads` folder in the root of the SoS site repo, next to `index.html` and `brand/`.
2. Open the site's main `index.html` and find the `@font-face` block named "Louisville II" in the `<style>`. Copy that one block into `meta-ads/fonts.css`, where the comment says. Don't change anything in the main `index.html`.
3. Don't add the page to the menu, footer or sitemap. It is set to `noindex`.
4. Preview it, on a phone too: the logo shows top left, the headings use the brand font, the films play, tapping a film opens it with sound, and the email button opens a draft.
5. Send Vish the preview. Push live only after he says yes.
6. After pushing, open the live link in a private window and check all eight films play.

To swap a film, replace three files with the same name: `vid/NAME-loop.mp4` (silent preview), `vid/NAME.mp4` (full film) and `img/NAME.webp` (cover).

Keep the line "Concept films for fictional brands, made with AI."
Don't add Dulcara yet, and don't add prices or real brand names.
