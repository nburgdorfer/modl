# MODL interactive results

The website at <https://nburgdorfer.github.io/modl/> presents **Watertight Mesh
Optimization of Textured Objects**, using the viewer from `mesh_rts/visuals`.
It compares AriaDTC and DTU reconstructions with linked cameras, geometry,
appearance, and wireframe views, plus optimization videos. Choose a scene and
select **Load scene** to download its models. Paper and Code links are pending.

GitHub Pages serves the viewer and scene manifest, approximately 1 MB.
[Hugging Face](https://huggingface.co/datasets/nburgdorfer/modl-assets) is
configured to serve 52 meshes and 15 videos for 15 scenes, totaling 2.64 GiB. Each selected
scene uses approximately 101–255 MiB. The site builds independently of the
asset upload; models become available as their files are uploaded.

## Asset hosting

`public/site-config.json` configures the public asset base:

```json
{
  "assetBaseUrl": "https://huggingface.co/datasets/nburgdorfer/modl-assets/resolve/main/"
}
```

The base is the directory **containing** `assets/`. `public/scenes.json`
already lists every model and video with relative paths such as
`assets/scan055/model-1/modl.modl`. The resulting download URL is:

```text
https://huggingface.co/datasets/nburgdorfer/modl-assets/resolve/main/assets/scan055/model-1/modl.modl
```

Use Hugging Face's `/resolve/main/` URLs for downloads. Keep the dataset public
and ungated so visitors can load files without authentication. Preserve the
prepared model formats and their embedded attribution and license metadata.

### Upload through the browser

The source folder is:

```text
/home/nate/dev/mesh_rts/visuals/exhibit/assets/
```

1. Sign in and open the dataset's [Files and versions](https://huggingface.co/datasets/nburgdorfer/modl-assets/tree/main) tab.
2. Choose **Add file → Upload files** and upload the prepared assets, preserving
   `assets/` as the top-level directory. Check the destination paths before
   committing; each scene must keep its `model-*` and `videos` subdirectories.
3. Commit the uploaded files to `main`. Uploading in batches is fine as long
   as the final paths match `public/scenes.json`.
4. Open a direct download URL, then preview the website and select **Load scene**.
   Confirm the meshes render and the optimization video plays and seeks.

For example, the dataset should contain:

```text
assets/
  scan055/
    model-1/modl.modl
    model-2/culled_mesh.ply
    model-3/culled_mesh_no_mask.ply
    model-4/meshsplatting.modl
    videos/video-1.webm
```

[Hugging Face's upload guide](https://huggingface.co/docs/hub/repositories-getting-started#adding-files-to-a-repository-web-ui)
describes the browser workflow. Cross-origin reads from the website and HTTP
byte ranges for video seeking must work on the final download URLs; verify
these in a browser after uploading.

## Local development

Use Node.js 22. From this repository:

```sh
npm ci
npm test
npm run build
npm run preview
```

Open <http://127.0.0.1:8080/modl/>. This uses the configured Hugging Face assets.
A browser with WebGL2 support is required; opening `index.html` through
`file://` will not work.

To preview existing local meshes before uploading, unset any `ASSET_BASE_URL`
environment variable and temporarily set `assetBaseUrl` to an empty string in
`public/site-config.json`, then run:

```sh
npm run build
npm run preview -- --assets /home/nate/dev/mesh_rts/visuals/exhibit
```

Restore the Hugging Face URL before publishing. The preview serves local
assets directly without copying them into this repository. Edit the viewer
in `src/` and the scene list in `public/scenes.json`; rebuild after changes.
Generated files go to `dist/`.

## Publish with GitHub Pages

1. In repository **Settings → Pages**, choose **GitHub Actions** as the source.
2. Build and preview the production output with `npm run build:pages`, then
   `npm run preview`.
3. Commit and push the changes to `main`, or run the **Build and deploy GitHub
   Pages** workflow manually on `main`.

The workflow installs dependencies, runs tests, builds, and deploys only
`dist/`. Pull requests build without deploying. The meshes remain on Hugging Face.

The `ASSET_BASE_URL` environment variable overrides `assetBaseUrl` at build
time. The deployment workflow reads it from the GitHub Actions repository
variable of the same name. Update or remove any old value under **Settings →
Secrets and variables → Actions → Variables** so it does not override the
Hugging Face URL. This setting is a public URL and must not contain credentials.

If neither location specifies an asset base, `npm run build:pages` creates
the viewer with models disabled and coming-soon messages. `npm run build`
keeps local asset loading enabled for development.
