# Bitcoin AI Analyst — PWA

## ඇයි hosting ඕන
Service Worker (offline/app-shell caching) සහ "Add to Home Screen" විදිහට හරියටම
install වෙන්න browser එකට **https:// domain එකක** serve වෙන file එකක් ඕන.
Phone එකේ file එකක් විදිහට open කළොත් ("file://") service worker එක register වෙන්නේ නෑ,
සමහර browser CORS restrictions නිසා API calls fail විය හැක. ඒ නිසා පහළ steps 3න් එකක් follow කරන්න.

## හොඳම, ලේසිම, නොමිලේ option — GitHub Pages
1. GitHub account එකක් හදාගන්න (නැත්නම්).
2. නව repository එකක් හදන්න (public), මේ ෆයිල් 5 upload කරන්න:
   `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
3. Repo → Settings → Pages → Branch: main → Save.
4. විනාඩි කිහිපයකින් `https://<username>.github.io/<repo-name>/` කියලා URL එකක් ලැබෙනවා.
5. ඒ URL එක phone browser එකේ open කරන්න → Chrome/Safari menu → **"Add to Home Screen"**.

## විකල්ප (ලේසි, drag & drop)
- **Netlify Drop** — https://app.netlify.com/drop වලට මේ folder එකම drag කරන්න, URL එකක් instant ලැබෙනවා.
- **Vercel** — vercel.com account එකක් හදලා `vercel deploy` කරන්න (folder එක upload කරන්නත් පුළුවන් dashboard එකෙන්).

## Install කරන විදිය (Android)
Chrome වලින් site එක open කරලා → ⋮ menu → **"Add to Home screen" / "Install app"**.

## Install කරන විදිය (iPhone)
Safari වලින් site එක open කරලා → Share icon → **"Add to Home Screen"**.

## සටහන
- මේ app එක standalone mode එකේ open වෙනවා (browser address bar නැතුව, native app එකක් වගේ).
- Live data (price, indicators, AI) ලබාගන්න internet connection එකක් ඕන.
- AI reasoning සහ chat feature Anthropic API එකට කෙලින්ම call කරනවා (server backend එකක් අවශ්‍ය නෑ).
