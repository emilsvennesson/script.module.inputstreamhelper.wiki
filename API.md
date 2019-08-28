The different actions are found in the main plugin entry source code:
https://github.com/emilsvennesson/script.module.inputstreamhelper/blob/master/addon.py

*This API is included in v0.4.0*

Possible actions include:

|**Interface**              |**Action**                              |**Added since**
|:--------------------------|:---------------------------------------|:--------------
|Open settings              |`/`                                     |
|                           |`/settings`                             |
|Check installation         |`/check/<protocol>`                     |
|                           |`/check/<protocol>/<drm>`               |
|Remove Widevine CDM        |`/widevine/remove`                      |
|(Re)install Widevine CDM   |`/widevine/install`                     |
|                           |`/widevine/install/latest`              |