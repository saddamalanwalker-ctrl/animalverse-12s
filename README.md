# ANIMALVERSE STUDIO

A static, text-only cinematic animal story and text-to-video prompt production workspace.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. The included workflow `.github/workflows/pages.yml` deploys the site automatically after pushes to `main`.
4. Open the Actions tab and wait for **Deploy ANIMALVERSE STUDIO to GitHub Pages** to finish successfully.

Expected URL: https://saddamhosen7k.github.io/animalverse-studio/

## Included

- Long Video and Short Video modes.
- Story command builder and scene-by-scene text-to-video prompt builder.
- Text-only Character, Voice, and Location libraries with stable IDs.
- Master identity, outfit, voice, location, prop, camera, continuity, realism and output locks.
- Previous-scene continuity notes and final-frame handoff fields.
- Copy prompt, TXT download, JSON project export, and browser-local autosave.
- Responsive two-column workspace; story/scenes on the left and libraries/locks on the right.

## Important

This studio does not generate images or request image uploads. Character identity and continuity are described through text profiles and prompt rules. Exact character or voice consistency still depends on the external video/TTS model and its reference-conditioning capabilities.

Project autosave is local to the current browser. Export JSON backups regularly.

Deployment note: If the first deployment reports that Pages is not configured, open **Settings → Pages**, select **GitHub Actions**, then rerun the Pages workflow from the **Actions** tab.
