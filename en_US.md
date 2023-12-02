# I18N Manager for YOURLS

[![Listed in Awesome YOURLS!](https://img.shields.io/badge/Awesome-YOURLS-C5A3BE)](https://github.com/YOURLS/awesome-yourls/)
![Build With Love](https://img.shields.io/badge/Build%20With-❤-FF0000)
![GitHub License](https://img.shields.io/github/license/8Mi-Tech/yourls-i18n-manager)
![GitHub tag (with filter)](https://img.shields.io/github/v/release/8Mi-Tech/yourls-i18n-manager)
![GitHub commit activity (branch)](https://img.shields.io/github/commit-activity/m/8Mi-Tech/yourls-i18n-manager/main)
![GitHub last commit (branch)](https://img.shields.io/github/last-commit/8Mi-Tech/yourls-i18n-manager/main)

- Requires [YOURLS](https://yourls.org) `1.91` and above.
- Select language: [:cn:](./zh_CN) / [:us:](./en_US)
- This Page's Language is：:us: [English(US)](./en_US)

---
## Plugin Description
- A language that allows the output to be determined based on the language of the user's browser.
- Allow to enable and disable a language (unloaded languages are predominantly English) `because YOURLS is predominantly English`.

---
## Plugin Screenshots
![截图_选择区域_20231128182912](https://github.com/8Mi-Tech/yourls-i18n-manager/assets/25455400/4fbd5838-c8bd-42f1-a8bd-57049e6b323d)

---
## Installation Tutorial
### PHP Functional Components
The following features need to be enabled
- `curl`
### Initialization
- modify `<yourls-path>/user/config.php` first
- Search terms `YOURLS_LANG`
- and replace the entire line with the following
```php
define( 'YOURLS_LANG', str_replace('-', '_', current(explode(',', isset($_SERVER['HTTP_ACCEPT_LANGUAGE']) ? $_SERVER['HTTP_ACCEPT_LANGUAGE'] : ''))) );
```
### Installation of plug-ins
#### Linux Direct Installation
```bash
cd <yourls-path>/user/plugins # Go to the plugin folder
mkdir yourls-i18n-manager ; cd yourls-i18n-manager
wget -Oplugin.php https://github.com/8Mi-Tech/yourls-i18n-manager/raw/main/plugin.php # Download plugin
```
### Startup Plugin
- At this point, still don't know how to start the plugin?
- As long as the download was successful, I'm sure you were able to load the plugin successfully