## Customizing

### Modify API URLs

If you want to modify the mod to use your own API, you can do so by modifying the `default_config.json` file in `src/main/resources/default_config.json`:
```json
{
  "turnOn": false,
  "autoDownload": false,
  "notifyUpdate": true,
  "showNews": true,
  "APIDownloadUrl": "https://api.amalgam.cc/download/",
  "APIListUrl": "https://api.amalgam.cc/modpack-checker?action=listfiles",
  "APINewsUrl": "https://api.amalgam.cc/modpack-checker?action=getnews",
  "useCustomFolder": false,
  "customModFolder": ""
}
```

Note that you could change both the `/download` and `/modpack-checker?action=listfiles` endpoints in the user config and using mod menu if its more convenient for you.