# jingtix-social

Public image hosting for JingTix social posts. Buffer attaches media by public URL, so every image or GIF used in a post lives here.

This repo holds marketing media only. No app code, customer data, keys or other secrets.

## Layout

```
posts/<YYYY-MM>-<slug>/   one folder per post or campaign
  <name>.png              Instagram feed image, 1080x1350 (4:5)
  <name>.gif              animated version for X and Facebook
brand/                    reusable logo and brand files
```

## Public links

Files are served from the main branch at:

```
https://raw.githubusercontent.com/swap-thailand/jingtix-social/main/<path>
```

Treat a published file as permanent. To change an image that's already attached to a post, add a new file with a new name instead of overwriting the old one.
