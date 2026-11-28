# Wedding Expo Quiz

An interactive iPad kiosk quiz for our wedding photography & videography stand at wedding expos. Couples pick between photos in four quick rounds, and the quiz emails them a personalised offer built from their choices — while giving us privacy-friendly statistics on every expo we attend.

**Live demo:** https://digitalynflo.github.io/Eskuvoi-kviz/ (best viewed in landscape, tablet-sized window)

> The interface is in Hungarian, since our clients are Hungarian couples. The screenshots below are annotated in English.
> The demo is fully working: if you enter your own email address, you will receive the same offer email that couples get at the expo.

![Start screen](docs/screenshots/1-intro.png)

## Background

PintyiPhotography is a wedding photography and videography business that my partner and I run together. At wedding expos, dozens of couples walk past the stand, and a printed price list rarely starts a real conversation.

We wanted something that:

- invites couples to stop and play for a minute,
- shows our photos instead of describing them,
- sends them a personalised follow-up they will actually open,
- tells us afterwards **how many couples we reached, what they were interested in, and which expos are worth the cost.**

## How it works

| Step | What the couple sees (translated) | What happens |
|---|---|---|
| 1. Start | "Show us what kind of wedding you dream of!" | The quiz starts on tap. |
| 2–5. Four rounds | "Tap the photo you like more!" | Each round shows two photos representing two styles: details vs. candid moments, couple vs. group shots, getting ready vs. party, emotional vs. composed. One of four photo pairs is picked at random and the sides are shuffled, so position does not bias the choice. |
| 6. Offer form | Email address, wedding year and month, service (Photo / Video / Photo & Video), privacy consent | The **Send** button only activates when everything is valid. Past months are greyed out. |
| 7. Result | The four chosen photos as a small polaroid "album" | The offer email is sent and an anonymous statistics row is logged. The kiosk returns to the start screen after 15 seconds. |

The **offer email** is assembled from the answers: a paragraph for each chosen style, the price for the selected service, and a gift that depends on how far away the wedding is (e.g. an engagement shoot or a save-the-date video if there is still time for invitations).

| Photo round | Offer form | Result |
|---|---|---|
| ![Photo round](docs/screenshots/2-round.png) | ![Offer form](docs/screenshots/3-email.png) | ![Result album](docs/screenshots/4-result.png) |

## Results so far

| Expo | Couples reached | Notes |
|---|---|---|
| Dél-Alföldi Esküvő Kiállítás, Mórahalom, October 2026 | 25% of visiting couples | Low overall attendance; 20% of the couples we reached have already signed a contract with us |
| Őszi Menyegző Kiállítás, Szeged, November 2026 | 24 couples | First expo with automatic statistics; attendance figures and bookings still pending |

## Technical highlights

**Built for a shared kiosk, not a desktop**
- Landscape iPad layout where the photo rounds never scroll (`100dvh`-based frame); only the form page may scroll.
- Touch targets of at least 44 px, Hungarian copy that says "tap" rather than "click".
- Automatic reset to the start screen after 90 seconds of inactivity, so the next couple never sees someone else's answers. The reset is postponed while an email is being sent or the screen is off.
- The email field has autocomplete, autocorrect and autocapitalisation turned off, so the shared iPad never suggests a previous couple's address. It opens the email keyboard and validates the format, showing a friendly error message if the address looks wrong.
- Double-tap protection: a tap locks the round until the next one appears, and the result screen ignores taps for 1.5 s.

**No backend**
- Plain HTML, CSS and JavaScript — no framework, no build step, deployed with GitHub Pages.
- Emails are sent with [EmailJS](https://www.emailjs.com/) directly from the browser. Service-dependent content (prices, gifts, extra sentences) is built in `script.js`; the email layout lives in the EmailJS template.

**Privacy-first statistics**
- After each successful email, the quiz posts one anonymous row to a Google Sheet through a small Google Apps Script web app: timestamp, expo name, wedding year and month, chosen service and the four style choices.
- **No email address or other personal data is stored.**
- Logging is fire-and-forget: if it fails, the couple's experience is not affected.
- In the sheet, `QUERY` formulas summarise each expo automatically (couples, services, style preferences, daily sends, wedding dates). A manual ROI sheet combines them with costs, attendance and bookings to calculate reach, conversion, cost per couple and profit per expo.

**Maintenance-free date logic**
- The year buttons always show the current year and the next two.
- Past months of the current year are disabled. A month chosen earlier is cleared if it becomes invalid.
- The gift rule ("more than four months away") is calculated from today's date, so nothing has to be edited between expos except the expo name.

**Accessibility basics**
- Semantic `fieldset`/`legend` groups, labelled inputs, `role="alert"` for the email error, visible focus styles and an `aria-label` on the icon-only exit button.

## Project structure

```
index.html          all screens (start, 4 rounds, form, result)
script.js           quiz flow, form validation, EmailJS, statistics logging
style.css           layout and kiosk styling
adatkezeles.html    privacy notice (Hungarian)
img/                quiz photos (4 pairs per round) and logo
fonts/              self-hosted fonts
```

## Running locally

Open `index.html` in a browser — no installation needed. Add `?debug` to the URL to see the current viewport size, which helps when checking the no-scroll layout at tablet sizes.

The only setting that changes between expos is the expo name in `script.js` (`KIALLITAS`). It is used both in the email subject and in the statistics. Between expos it is set to `Demo`, so test runs of the live demo never mix with real expo statistics.

## How it was built

I built this project with an AI coding assistant (Claude Code). I defined the requirements and constraints, made the design and product decisions, reviewed every proposed change as a diff before approving it, and tested the quiz on the iPad and live at expos. Commits co-authored with Claude are marked in the history.

## Next steps

- Link a detailed price list and portfolio folder in the offer email.
- Charts in the statistics sheet once there is data from several expos.

---

Built by Flora Jakab ([DigitalynFlo](https://github.com/DigitalynFlo)). Photos © PintyiPhotography.
