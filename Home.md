# Dev Doc

Welcome to the **DEV DOC** for moonraker-home-assistant wiki!

This is mostly documentation for us as dev. For any user documentation, please refer to https://moonraker-home-assistant.readthedocs.io/en/latest/index.html

# Create Release

1. Open branch and set the new version
1. upgrade using `bumpversion` by using: `bumpversion patch`, `bumpversion minor` or `bumpversion major` 
1. Push for PR
1. Once Merged, open a GitHub Release
1. Make Github create a new tag (based on new Version number)
1. Title the release with same version number
1. Add release notes

# Generate doc locally 

1. In VS code
1. Start web server (Launch `live preview: Start Server`) *You only need to do this once (every time you start VS code)*
1. Compile doc (`task/Generate Documentation`) *Re-run this command every time you modify the docs source code*
1. Click link `http://127.0.0.1:3000/docs/_build/index.html` in the terminal

# [module 'urllib3.util' has no attribute 'PROTOCOL_TLS'](https://github.com/home-assistant/core/issues/95192#top)

If you get this error `[module 'urllib3.util' has no attribute 'PROTOCOL_TLS'](https://github.com/home-assistant/core/issues/95192#top)` 
simply manually update the urllib3 package `pip install --upgrade urllib3`

# Run a specific version 
Can you test if this patch works.

Go in your Home Assistant local directory (you should see a folder called custom_components and run

`COMMIT_SHA=615163bfc3872b9bbf41f1e5c49aa4be473ebd47 && rm -rf custom_components/moonraker/* custom_components/moonraker/.??* && curl -sL  https://github.com/marcolivierarsenault/moonraker-home-assistant/archive/$COMMIT_SHA.tar.gz | tar xz && cp -r moonraker-home-assistant-$COMMIT_SHA/custom_components/moonraker/* custom_components/moonraker/ && rm -rf moonraker-home-assistant-*
`