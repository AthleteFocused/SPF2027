# Scottish Performance Forum 2027 – conference page

The delegate web page for the Scottish Performance Forum 2027 (Athlete Focused), Glasgow Science Centre, Wednesday 20 January 2027.

## What's in this folder

```
index.html          the whole page
images/
  af-logo.png       A|F mark (white)
  af-wordmark.png   "ATHLETE FOCUSED" long logo (white)
README.md           these instructions
```

Speaker headshots go in `images/` with these exact names (square, at least 300 x 300 px):
mel-andreatta.jpg, alex-ross.jpg, paddy-robinson.jpg, martin-lanfear.jpg, julia-donnelly.jpg,
will-mcconn-palfreyman.jpg, steve-barrett.jpg, scottish-rugby-women.jpg.
Any missing photo shows the speaker's initials instead.

## Put it live on GitHub Pages

1. Sign up at github.com (free).
2. Click **+** (top right) > **New repository**. Name it `spf2027`, set it to **Public**, tick **Add a README file**, click **Create repository**.
3. Click **Add file > Upload files**. Drag in `index.html` and the whole `images` folder. Click **Commit changes**.
4. Go to **Settings > Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, branch **main**, folder **/(root)**. Click **Save**.
5. After a minute or two the live link appears at the top of the Pages screen, e.g. `https://YOUR-USERNAME.github.io/spf2027/`.

## Use your own web address (e.g. spf.athletefocused.com)

1. Where athletefocused.com's domain is managed (check with Andy), add a DNS record:
   - Type: **CNAME**
   - Host / name: **spf**
   - Value / points to: **YOUR-USERNAME.github.io**
2. In GitHub, go to **Settings > Pages > Custom domain**, type `spf.athletefocused.com`, click **Save**.
3. Wait for the DNS check to go green (can take from a few minutes up to a day), then tick **Enforce HTTPS**.
4. Make the QR code from the final address, not the github.io one.

## Things to fill in before the day

Edit `index.html` in GitHub (open the file > pencil icon > make the change > **Commit changes**). The live page updates in a minute or two.

| What | Find this in index.html | Change to |
|---|---|---|
| Wi-Fi network | `[network]` | the venue's network name |
| Wi-Fi password | `[password]` | the venue's password |
| Feedback form | `var FEEDBACK_URL = "";` | your form link between the quotes |
| English Cricket speaker | `English Cricket: speaker to be announced` | name and talk title |
| Scottish Rugby Women guests | `Guests to be announced` | guest names |

Slido links for questions and reflections are already set to the event:
https://app.sli.do/event/72cLYRhPavNDFwHrorzUcu

## On the day

- The programme highlights the session that is on now (UK time).
- The countdown in the header switches to "We're live" when doors open.
- The page is public: anyone with the link can see it, including the Wi-Fi password.
