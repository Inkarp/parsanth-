# A gift for Prasanth

A Secret Santa page for G.L.K. Prasanth. It opens like a present, shows his photo, counts up his 11 years at Inkarp and ends in confetti. Plain static files, no build step.

| File | What it is |
|---|---|
| `index.html` | The gift page Prasanth sees when he scans the tag |
| `prasanth.jpg` | His photo, used by the page and the tag |
| `tag.html` | The printable gift tag: his photo and a QR code that opens this site |
| `qrcode.js` | QR code library used by the tag ([qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4, MIT) |

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import `Inkarp/parsanth-`.
2. Framework preset: **Other**. Leave the build command and output directory empty.
3. Deploy. The site's address is listed under **Domains** in the project, for example `https://<project>.vercel.app`.

## Print the gift tag

1. Open `https://<your-domain>/tag.html` on the production domain from step 3. Don't use a preview or deployment link (the ones with a random code in them): Vercel can ask for a login on those.
2. Check the address shown above the tag. That is what the QR code opens.
3. Click **Download PNG**, or **Print**, which prints the tag at 8 × 12 cm on A4.
4. Scan the tag with a phone that is not signed in to Vercel. The gift page should open straight away.

To make the QR code open a different address, such as a custom domain, add `?url=` to the tag page: `tag.html?url=https://example.com/`.
