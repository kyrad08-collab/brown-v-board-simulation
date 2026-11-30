# Add the Brown v. Board Simulation to a Free Omeka Website

## What this package does

`brown_v_board_omeka_simulation.html` is a self-contained, no-login, no-API-key interactive activity. It runs in a browser and can be embedded in an Omeka page with an iframe after the HTML file is hosted at a public HTTPS address.

The activity includes:

- a 1953–1954 historical scenario;
- evidence stations for *Brown*, *Plessy*, the Clark study, and plaintiffs/communities;
- documented/inference labels;
- a strategy memorandum and formative scoring;
- a reflection step;
- a button that copies a follow-up prompt for HokieAI.

## Recommended free hosting method

Free Omeka plans generally do not provide a place to upload and execute a custom HTML application. Host the HTML file separately with a free static host such as GitHub Pages, then embed that public page in Omeka.

### GitHub Pages

1. Create a public GitHub repository.
2. Upload `brown_v_board_omeka_simulation.html`.
3. Rename it to `index.html` if it will be the only page.
4. Open **Settings → Pages**.
5. Choose **Deploy from a branch**, select the main branch and root folder, then save.
6. Wait for GitHub to provide an HTTPS URL such as `https://yourname.github.io/brown-simulation/`.
7. Test the URL in a private browser window before embedding it.

## Embed in an Omeka page

If your Omeka theme or page editor allows raw HTML, add an HTML block containing:

```html
<iframe
  src="https://yourname.github.io/brown-simulation/"
  title="Brown v. Board of Education Historical Case Simulation"
  width="100%"
  height="1500"
  loading="lazy"
  style="border:1px solid #d9dee6;border-radius:12px;">
</iframe>
```

Replace the `src` URL with your published GitHub Pages URL. If the editor strips iframe code, place a normal hyperlink on the Omeka page instead:

```html
<a href="https://yourname.github.io/brown-simulation/" target="_blank" rel="noopener">Open the Brown v. Board Historical Case Simulation</a>
```

## If Omeka strips the iframe

This is a platform-permission issue, not a problem with the simulation. Use the external-link method, ask an Omeka administrator to allow iframes, or use an Omeka page type/plugin that supports embedded content. Do not paste an API key into the HTML file.

## Optional HokieAI follow-up

The simulation itself is deterministic so it remains free, portable, and safe to embed. At the final stage, visitors can click **Copy prompt for HokieAI follow-up**, then paste the prompt into HokieAI. This preserves the source and reconstruction guardrails while allowing a live AI discussion.

## Testing checklist

- Open the hosted page on a phone and desktop.
- Confirm that each stage advances and the four evidence stations display.
- Submit a short memorandum and confirm the formative result appears.
- Click the HokieAI follow-up button and verify that the prompt copies.
- Check that the Omeka iframe is readable at 100% browser zoom.
- Verify that no private API key or personal data is present.

## Important limitation

This is a browser-based learning simulation, not a live AI chatbot embedded directly inside Omeka. Direct AI responses require an approved external AI service or a separately hosted server that protects its API credentials. The included follow-up prompt provides the practical HokieAI connection without exposing credentials in a public webpage.
