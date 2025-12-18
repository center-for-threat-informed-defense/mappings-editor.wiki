# Developer Information

## Add New Version of ATT&CK to Editor
As new versions of ATT&CK are released, follow these steps to add to most recent version to the Editor. 

1. Open `src/mappings_editor/attack/download_sources.js`
2. Add new version to all the appropriate domain lists (ex. `ENTERPRISE_SOURCES`, `ICS_SOURCES`, and `MOBILE_SOURCES`)
3. Run the Update Supported Frameworks script
    3a. `cd` into `/src/mappings_editor`
    3b. Run `node ./attack/update_supported_frameworks.js`
4. You should have changes to the following files:
    4a. New entries in `src/mappings_editor/attack/download_sources.js`
    4b. New files in `src/mappings_editor/public/frameworks/`, one for each domain (typically 3)
    4c. New entries in the site manifest `src/mappings_editor/src/assets/configuration/app.framework.manifest.json`
5. Commit those changes to main!