[The MelonWiki is still accurate, please use that for reference.](https://melonwiki.xyz/#/android/mod_development)

One addition, to check if the user is running Lemon you can use either
  - `MelonUtils.CurrentPlatform == (MelonPlatformAttribute.CompatiblePlatforms)3` if you're using base MelonLoader assemblies
  - `MelonUtils.CurrentPlatform == MelonPlatformAttribute.CompatiblePlatforms.ANDROID` if you're using LemonLoader assemblies