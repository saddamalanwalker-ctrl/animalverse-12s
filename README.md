# ANIMALVERSE STUDIO

A static, text-only cinematic animal story and text-to-video prompt production workspace. Every generated scene is permanently fixed at exactly 12 seconds.

## Testing policy

See [TESTING.md](TESTING.md) for the project rules on targeted checks, full Smoke Tests, failure diagnosis, reruns, and confirming GitHub Pages deployment.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. The included workflow `.github/workflows/pages.yml` deploys the site automatically after pushes to `main`.
4. Open the Actions tab and wait for **Deploy ANIMALVERSE STUDIO to GitHub Pages** to finish successfully.

Expected URL: https://saddamalanwalker-ctrl.github.io/animalverse-12s/

## Included

- Long Video and Short Video modes.
- Story command builder and scene-by-scene text-to-video prompt builder, with a single fixed 12-second duration across story generation, dialogue timing, breakdown, commands, prompts and validation.
- Viral Shorts use either 2 scenes (24 seconds) or 3 scenes (36 seconds), with every scene fixed at 12 seconds.
- Text-only Character, Voice, and Location libraries with stable IDs.
- Master identity, outfit, voice, location, prop, camera, continuity, realism and output locks.
- Previous-scene continuity notes and final-frame handoff fields.
- Copy prompt, TXT download, JSON project export, and browser-local autosave.
- Responsive two-column workspace; story/scenes on the left and libraries/locks on the right.

## Important

This studio does not generate images or request image uploads. Character identity and continuity are described through text profiles and prompt rules. Exact character or voice consistency still depends on the external video/TTS model and its reference-conditioning capabilities.

Project autosave is local to the current browser. Export JSON backups regularly.

Deployment note: If the first deployment reports that Pages is not configured, open **Settings → Pages**, select **GitHub Actions**, then rerun the Pages workflow from the **Actions** tab.

## Character Library change control

- The Character Manager and Master Log are read-only; users do not need to manually add, edit, or delete profiles.
- ChatGPT is the change-control assistant. It must identify the exact profile and proposed changes, explain continuity impact, and obtain explicit approval before modifying permanent canon.
- Approved permanent Character, Voice, and Location changes are made in the source-controlled Master Library and reach the live page only after the GitHub Pages deployment succeeds.
- Permanent IDs are never silently changed or reused. Destructive deletion requires explicit confirmation; retiring a profile is preferred when existing stories may reference it.
- This GitHub Pages app has no live ChatGPT write API. Changes are committed and deployed through the connected repository, not written directly into an open browser session.
