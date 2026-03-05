# Apostrophe - Local Build Notes

This is a local build of Apostrophe v2.6.3 for Ubuntu 24.04.

## Ubuntu 24.04 Compatibility

The upstream code uses WebKit2 5.0, but Ubuntu 24.04 ships WebKit 6.0. Two files were patched to fix this:

- `apostrophe/preview_handler.py`
- `apostrophe/preview_web_view.py`

The fix aliases `WebKit` as `WebKit2` so existing code works unchanged.

## Build Dependencies

```bash
sudo apt install \
    meson ninja-build pandoc \
    libgtk-4-dev libglib2.0-dev libadwaita-1-dev \
    gir1.2-gtk-4.0 gir1.2-adw-1 gir1.2-webkit-6.0 \
    gobject-introspection libgirepository1.0-dev \
    gir1.2-gspell-1 gettext \
    python3-regex python3-setuptools python3-levenshtein \
    python3-enchant python3-pypandoc appstream-util
```

## Build Commands

First time setup:
```bash
meson setup builddir --prefix=/usr
```

Compile:
```bash
ninja -C builddir
```

Install system-wide:
```bash
sudo ninja -C builddir install
```

Run installed version:
```bash
apostrophe
```

Run local (uninstalled) version:
```bash
./builddir/local-apostrophe
```

## After Editing Code

1. Edit files in `apostrophe/` directory
2. Reinstall: `sudo ninja -C builddir install`
3. Run: `apostrophe`

No need to run `ninja -C builddir` for Python changes - just reinstall.

## Git Branches

- `main` - tracks upstream active development (v2.6.x, GTK4)
- `master` - stale upstream branch (v2.4, GTK3) - don't use
