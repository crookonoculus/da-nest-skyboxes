# Da Nest Skybox Catalog

This public repository feeds the standalone skybox changer in the Da Nest world. It is separate from the LSVR gallery repository.

## Add a skybox without an APK update

1. Upload an equirectangular panorama image to `skyboxes/` (JPG or PNG; 2:1 aspect ratio recommended, keep it Quest-friendly at 4096×2048 or smaller).
2. Edit `da-nest-skyboxes.json` on the `main` branch and add an entry in `entries`.
3. Use the image's raw GitHub URL for `panoramaUrl`. The console reads the catalog when refreshed.

Example entry:

```json
{
  "id": "sunset-palm",
  "name": "Palm Sunset",
  "panoramaUrl": "https://raw.githubusercontent.com/crookonoculus/da-nest-skyboxes/main/skyboxes/sunset-palm.jpg",
  "thumbnailUrl": ""
}
```

`thumbnailUrl` is optional; if provided, use a small preview image URL. Keep each `id` unique. The app uses its four bundled skyboxes when the remote catalog is empty or unavailable.

The catalog file is [`da-nest-skyboxes.json`](./da-nest-skyboxes.json).
