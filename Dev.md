## Create Release

1. Open branch and set the new version
  * `custom_components/moonraker/manifest.json` -> `"version": "0.3.1"`
  * `custom_components/moonraker/const.py` -> `VERSION = "0.3.1"`
2. Push for PR
3. Once Merged, open a GitHub Release
4. Make Github create a new tag (based on new Version number)
5. Title the release with same version number
6. Add release notes