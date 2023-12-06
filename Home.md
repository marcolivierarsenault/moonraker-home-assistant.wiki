# Dev Doc

Welcome to the **DEV DOC** for moonraker-home-assistant wiki!

This is mostly documentation for us as dev. For any user documentation, please refer to https://moonraker-home-assistant.readthedocs.io/en/latest/index.html

# Create Release

1. Open branch and set the new version
  * `custom_components/moonraker/manifest.json` -> `"version": "0.3.1"`
  * `custom_components/moonraker/const.py` -> `VERSION = "0.3.1"`
2. Push for PR
3. Once Merged, open a GitHub Release
4. Make Github create a new tag (based on new Version number)
5. Title the release with same version number
6. Add release notes

# Generate doc locally 

1. In VS code
1. Start web server (Launch `live preview: Start Server`) *You only need to do this once (every time you start VS code)*
1. Compile doc (`task/Generate Documentation`) *Re-run this command every time you modify the docs source code*
1. Click link `http://127.0.0.1:3000/docs/_build/index.html` in the terminal

# [module 'urllib3.util' has no attribute 'PROTOCOL_TLS'](https://github.com/home-assistant/core/issues/95192#top)

If you get this error `[module 'urllib3.util' has no attribute 'PROTOCOL_TLS'](https://github.com/home-assistant/core/issues/95192#top)` 
simply manually update the urllib3 package `pip install --upgrade urllib3`