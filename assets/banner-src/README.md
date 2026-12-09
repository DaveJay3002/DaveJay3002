# Banner source

`banner.html` is the source of `../banner.png` (2400×600, shown at 1200×300). It uses the site's fonts (Cormorant Garamond, Inter) and colours. GitHub's image proxy doesn't load web fonts, so the banner ships as a PNG.

Re-render after editing:

```bash
cd assets
google-chrome --headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=2 \
  --window-size=1200,300 --virtual-time-budget=8000 \
  --screenshot="$PWD/banner.png" "file://$PWD/banner-src/banner.html"
```
