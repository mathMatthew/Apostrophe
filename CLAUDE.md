# Apostrophe Development Guidelines

## Project Overview

Apostrophe is a GTK4 markdown editor written in Python. This is a local fork for customization.

- **Language**: Python 3
- **GUI Framework**: GTK4 + libadwaita
- **Build System**: Meson + Ninja
- **Preview Engine**: WebKit (via PyGObject)

## Key Directories

- `apostrophe/` - Python source code
- `data/` - UI files, icons, CSS, resources
- `data/ui/` - GTK UI definition files (.ui)
- `data/media/css/` - Stylesheets (gtk/ for app, web/ for preview)
- `builddir/` - Build output (generated)

## Important Files

- `apostrophe/main_window.py` - Main application window
- `apostrophe/text_view.py` - Editor text view
- `apostrophe/preview_handler.py` - Markdown preview logic
- `apostrophe/preview_web_view.py` - WebKit preview widget
- `apostrophe/application.py` - Application entry point
- `apostrophe/settings.py` - GSettings wrapper
- `data/org.gnome.gitlab.somas.Apostrophe.gschema.xml` - Settings schema

## Ubuntu 24.04 WebKit Fix

Ubuntu 24.04 ships WebKit 6.0, not WebKit2 5.0. These files were patched:

```python
# Changed from:
gi.require_version('WebKit2', '5.0')
from gi.repository import WebKit2

# Changed to:
gi.require_version('WebKit', '6.0')
from gi.repository import WebKit as WebKit2
```

If pulling upstream changes, this fix may need to be reapplied.

## Development Workflow

After editing Python files:
```bash
sudo ninja -C builddir install
apostrophe
```

No compile step needed - Python files are copied directly.

## Testing Changes Quickly

For quick iteration without system install:
```bash
./builddir/local-apostrophe
```

Note: Some features may behave differently in local mode.

## Rebuild From Scratch

If build gets corrupted:
```bash
rm -rf builddir
meson setup builddir --prefix=/usr
ninja -C builddir
sudo ninja -C builddir install
```

## Upstream Sync

To pull upstream updates:
```bash
git fetch upstream
git merge upstream/main
```

Then check if WebKit fix needs reapplying.
