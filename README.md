# Roxana Studio — free-tier image generation starter

A lightweight browser app plus a Cloudflare Worker backend. The browser never receives a Cloudflare API token. Image references are resized locally in the browser to meet the current FLUX.2 Klein multi-reference input constraints, then sent to your Worker.

## What is included

- Roxana face reference + garment reference uploads.
- Locked written Roxana identity prompt and garment-fidelity instructions.
- 9:16 default plus 1:1, 4:5, 3:4, 16:9, 2:3 and custom dimensions.
- Automatic output-size selection for the chosen ratio; the model is asked for the selected dimensions.
- Primary model `@cf/black-forest-labs/flux-2-klein-9b` and model-level fallback `@cf/black-forest-labs/flux-2-klein-4b`.
- Paid fallback is not configured. Quota/billing errors stop without retrying a paid service.

## Important free-tier clarification

Cloudflare Workers AI currently documents a 10,000-Neuron daily free allocation. When the free allocation is exceeded, requests fail on the Free plan; paid overages require a Workers Paid plan. This project does not enable paid overages. The 9B and 4B models are two models on the same provider, not two independent providers, and share the provider's overall free allowance. The backup model is used for model availability/errors, not to evade an exhausted quota.

A separate genuinely free backup provider with reliable multi-reference fashion editing and guaranteed free capacity has not been verified. Do not add a user-pays service (such as Puter) as an automatic fallback unless the user explicitly approves its billing model.

## Deploy the Worker

1. Create a Cloudflare account and enable Workers AI. Review the current free allocation and account terms first.
2. Install Wrangler on your computer: `npm install -g wrangler`.
3. From the `worker` folder, run `wrangler login`.
4. Edit `wrangler.toml`: set `ALLOWED_ORIGIN` to your exact GitHub Pages origin after you publish the frontend. For local testing, temporarily use `http://localhost:8000`.
5. Set a private access code as a Worker secret: `wrangler secret put ACCESS_CODE` (enter a long random phrase when prompted).
6. Run `wrangler deploy` from the `worker` folder. The command prints the Worker URL.
7. Open the app and enter the Worker URL in the Cloudflare Worker URL field, e.g. `https://roxana-studio-image-worker.<your-subdomain>.workers.dev`.

The Worker uses the Cloudflare AI binding; do not put Cloudflare API tokens in `app.js`, HTML, or GitHub. The access code is stored as a Worker secret; enter the same code in the app at generation time. It is held in session storage only for the current browser session. Set `ALLOWED_ORIGIN` to your exact deployed site origin before publishing; CORS alone is not authentication, which is why the access code is also required.

## Run the frontend locally

From the project root, run a static server, for example:

`python -m http.server 8000`

Open `http://localhost:8000`. Ensure the Worker `ALLOWED_ORIGIN` includes this origin while testing.

## Publish frontend with GitHub Pages

Upload the root files (`index.html`, `styles.css`, `app.js`) to a GitHub repository. Enable GitHub Pages from the repository's main branch/root. Update `ALLOWED_ORIGIN` to the exact published origin and redeploy the Worker.

## Limitations and quality notes

- FLUX.2 Klein multi-reference input images must be no larger than 512×512 pixels. The browser resizes copies for model input; original uploads remain in the page only and are not persisted by this app.
- Output width and height are limited to 256–1920 pixels by the model. Aspect ratios are approximated to supported dimensions; the model may not honor every requested pixel exactly.
- The model supports multiple references, but generated images cannot guarantee exact identity or perfect garment fidelity. Always inspect results before using them in a paid campaign.
- The UI says automatic best available settings; it selects the largest requested output dimensions within the model's supported range. It does not run a hidden quality benchmark or guarantee maximum photographic quality.
- No daily usage counter is stored in the browser because authoritative quota accounting belongs to Cloudflare. Monitor usage in the Cloudflare dashboard. The app stops on quota-related errors and never switches to a paid provider.
- No actual deployment, Cloudflare account connection, or live generation test has been performed by this source-only build.
