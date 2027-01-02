---
layout: page
comments: true
title: "DjVu"
---

#### Workflow

1) Scan Tailor Universal -- process images

```
cd /tmp
git clone https://aur.archlinux.org/scantailor-universal-git.git
cd scantailor-universal-git
nano PKGBUILD
libjpeg->libjpeg.so
makepkg -si

Scale fix:
sudo nano /usr/share/applications/scantailor-universal.desktop
Add: env QT_SCREEN_SCALE_FACTORS=2.0

Dark mode:
qt5ct
adwaita-qt5-git
```
<br>

2) sep.sh -- encode DjVu

```
#!/bin/bash

# configuration
OUT_NAME="final.djvu"
TEMP_DIR="tmp"

mkdir -p "$TEMP_DIR"

# loop through layer files
for text_layer in *.tif; do
    # skip .sep.tif files
    [[ "$text_layer" == *.sep.tif ]] && continue

    base=$(basename "$text_layer" .tif)
    illus_layer="${base}.sep.tif"

    echo "Processing Page: $base"

    # foreground
    # create bitonal mask chunk (Sjbz)
    cjb2 -dpi 600 "$text_layer" "$TEMP_DIR/$base.fg.djvu"

    # backgroud
    if [ -f "$illus_layer" ]; then
        # convert to PPM
        magick "$illus_layer" -resize 50% -density 300 -units PixelsPerInch "$TEMP_DIR/$base.bg.ppm"

        # create temporary photo DjVu
        c44 -dpi 300 "$TEMP_DIR/$base.bg.ppm" "$TEMP_DIR/$base.bg.djvu"

        # extract IW44 chunk
        djvuextract "$TEMP_DIR/$base.bg.djvu" BG44="$TEMP_DIR/$base.bg.chunk"

        # assemble masked page
        djvumake "$TEMP_DIR/$base.combined.djvu" \
            "INFO=,,600" \
            Sjbz="$TEMP_DIR/$base.fg.djvu" \
            BG44="$TEMP_DIR/$base.bg.chunk"
    else
        # no illustrations
        cp "$TEMP_DIR/$base.fg.djvu" "$TEMP_DIR/$base.combined.djvu"
    fi
done

# bind all pages
echo "Bundling into $OUT_NAME..."
djvm -c "$OUT_NAME" "$TEMP_DIR"/*.combined.djvu

# clean up
rm -rf "$TEMP_DIR"
echo "Done."
```

or

djvu-imager-qt

```
sudo pacman -S --needed base-devel git cmake qt5-base qt5-tools djvulibre
yay -S freeimage
```

```
git clone https://github.com/trufanov-nok/c44-freeimage
cd c44-freeimage
rm -rf djvulibre
git clone --depth 1 https://github.com/barak/djvulibre djvulibre
sed -i 's|\${libdjvu}JB2EncodeCodec.cpp||' CMakeLists.txt
cmake -B build
cmake --build build
sudo install -Dm755 build/c44-fi /usr/local/bin/c44-fi
cd ..
```

```
git clone https://github.com/trufanov-nok/djvu-imager-qt
cd djvu-imager-qt
sed -i 's|^    w\.show();|    QSettings s("djvu-imager-qt", "window");\n    w.resize(1000, 700);\n    w.restoreGeometry(s.value("geometry").toByteArray());\n    w.show();|; s|^    return a\.exec();|    const int code = a.exec();\n    s.setValue("geometry", w.saveGeometry());\n    return code;|' src/main.cpp
cmake -B build -DCMAKE_INSTALL_PREFIX=/usr
cmake --build build
sudo cmake --install build
```
<br>

3) FineReader 15 -- OCR

Wine
<br><br>

4) FR crutch -- insert OCR layer

Wine
<br><br>

5) Document Express Editor 6 -- insert cover

Wine
<br><br>

6) djvused -- insert contents

[PDF/Djvu bookmarks](/linux/pdf-djvu-bookmarks#djvu)
