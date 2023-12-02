## Customizing

### Modify API URLs

If you want to modify the mod to use your own API, you can do so by modifying the `ModConfig.java` class where they are stored in variables like so:
```java
private static String APIDownloadUrl = "https://api.cocobut.net/download/";  
  
private static String APIListUrl = "https://api.cocobut.net/modpack-checker?action=listfiles";  
  
private static String APINewsUrl = "https://api.cocobut.net/modpack-checker?action=getnews";
```

You will also need to change the default values in `ModConfigScreen.java`:
```java
StringListEntry apiDownloadURL = builder.entryBuilder()  
        .startStrField(new TranslatableText("config.apiDownloadURL"), ModConfig.getAPIDownloadUrl())  
        .setDefaultValue("https://api.cocobut.net/download/")  
        .setSaveConsumer(ModConfig::setAPIDownloadUrl)  
        .setTooltip(  
                new TranslatableText("tooltip.config.apiDownloadURL.line1"),  
                new TranslatableText("tooltip.config.warning")  
        )  
        .build();  
  
StringListEntry apiListURL = builder.entryBuilder()  
        .startStrField(new TranslatableText("config.apiListURL"), ModConfig.getAPIDownloadUrl())  
        .setDefaultValue("https://api.cocobut.net/modpack-checker?action=listfiles")  
        .setSaveConsumer(ModConfig::setAPIDownloadUrl)  
        .setTooltip(  
                new TranslatableText("tooltip.config.apiListURL.line1"),  
                new TranslatableText("tooltip.config.warning")  
        )  
        .build();  
  
StringListEntry apiNewsURL = builder.entryBuilder()  
        .startStrField(new TranslatableText("config.apiNewsURL"), ModConfig.getAPIDownloadUrl())  
        .setDefaultValue("https://api.cocobut.net/modpack-checker?action=getnews")  
        .setSaveConsumer(ModConfig::setAPIDownloadUrl)  
        .setTooltip(  
                new TranslatableText("tooltip.config.apiNewsURL.line1"),  
                new TranslatableText("tooltip.config.warning")  
        )  
        .build();
```

And lastly, you may want to change the "checkupdates" endpoint in `Main.java` since, if you download the latest version from the link it will provide, it will not have your modified code:
```java
private void checkForUpdates(ModManager modManager) {  
    try {  
       // Fetch the update message from the API  
       String updateMessage = modManager.fetchUpdate("https://api.cocobut.net/modpack-checker?action=checkupdates&client_version=0.3.2");  
  
       LOGGER.info("Update Message: " + updateMessage);
```

I will make these more easily accessible (on a single file) in a future update.

Note that you could change both the `/download` and `/modpack-checker?action=listfiles` endpoints in the config if its more convenient for you.