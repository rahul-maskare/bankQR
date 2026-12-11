# bankQR — Personal UPI Payment Pass

A 3D, glassmorphic **Personal UPI Payment Pass** generator. Enter a name, bank account number and IFSC code, and it produces a printable card with a scannable UPI QR code (with the **Shiksha Online — डुंडासिवनी** logo in the centre) that works with GPay, PhonePe, Paytm, BHIM and other UPI apps.

**Live demo:** https://rahul-maskare.github.io/bankQR/

---

## Features

- **Standard UPI QR** — works offline with every UPI app; no server or backend needed.
- **Center-logo QR** — error correction level **H**, so the logo can sit in the middle and the code still scans.
- **3D interactive card** — mouse/touch tilt, moving glare, layered depth, and a **Lock flat view** toggle.
- **Choose what the card shows** — the landscape designs can show the account number and IFSC as **Hide / Masked / Full** (default: masked, e.g. `XXXXXX1234`). The Classic design shows only the name and QR.
- **8 card designs** — Classic (portrait) plus a landscape *Sketch Glass* layout (name, account, IFSC and QR, then payment-app strip and banner) and six more themes: Neon, Royal Gold, Tiranga, Emerald, Paper and Sunset. Emerald and Sunset put the QR on the left.
- **Print pass** — prints **only the card** (no page background, buttons or settings panel).
- **Customize colours** — change page background, page glow, card tint and strength, accent/glow, badge text, name text, and the banner's colours. One tap resets to the default design.
- **Input validation** — account number must be 9–18 digits, IFSC must match `AAAA0XXXXXX`, and the name is sanitised before it goes into the URI.
- **Privacy hygiene** — inputs are cleared right after generating, nothing is stored or sent anywhere, and the pass wipes itself after 3 minutes.
- **Light anti-copy measures** — text selection, right-click, dragging and common copy/save shortcuts are disabled on the card.

## How to use

1. Open the live link above.
2. Enter the **account holder name**, **account number** and **IFSC**.
3. Tap **Generate pass**.
4. Tilt the card, adjust colours under **Customize colours**, then tap **Print pass**.
5. In the print dialog, keep **Background graphics** turned on so the card's colours print.
6. Tap **Clear & start over** to wipe the pass.

## How the QR works

The QR encodes a standard UPI payment link:

```
upi://pay?pa=<account>@<IFSC>.ifsc.npci&pn=<Name>&cu=INR
```

UPI apps read this directly, so no gateway is needed. The payer enters the amount in their own app.

## Project structure

```
bankQR/
├── index.html   # Minimal shell: meta tags, QR library, script/style links
├── style.css    # Base styles only (colour variables, reset, body)
├── script.js    # Card markup, component styles, QR drawing, tilt, colours, print
└── README.md
```

Most of the UI (markup and component CSS) is built by `script.js`, so `index.html` and `style.css` stay very small.

**Library:** [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4, loaded from cdnjs.

## Run locally

No build step is needed.

```bash
git clone https://github.com/rahul-maskare/bankQR.git
cd bankQR
# open index.html in a browser, or serve it:
python3 -m http.server 8000
```

## Deploy on GitHub Pages

1. Push the files to the repository root.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. The site goes live at `https://<username>.github.io/bankQR/`.

## Customising

- **Logo:** replace the `LOGO` data-URI at the top of `script.js` with your own image (a square image around 200×200 px works well).
- **Banner text and payment strip:** edit the `HTML` template in `script.js`.
- **Default colours:** edit the variables in `:root` in `style.css`, and the matching `value` attributes of the colour inputs in `script.js`.

## Important notes

- A standard UPI QR **contains the account details in plain text**. Anyone who scans it with a generic QR scanner can read the account number and IFSC. The anti-copy measures only discourage casual copying of the card; they do not encrypt anything.
- Share the pass only with people you are happy to share your bank details with.
- Always check the payee name shown in the UPI app before confirming a payment.
- This is a personal peer-to-peer tool. It is not a merchant or POS system and is not affiliated with NPCI or any UPI app.

## Credits

Logo and branding: **Shiksha Online — डुंडासिवनी (CSC)**.
