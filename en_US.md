# I18N Manager for YOURLS [![Listed in Awesome YOURLS!](https://img.shields.io/badge/Awesome-YOURLS-C5A3BE)](https://github.com/YOURLS/awesome-yourls/)
- Requires [YOURLS](https://yourls.org) `1.91` and above.
- Select language: [:cn:](./zh_CN) / [:us:](./en_US)
- This Page's Language is：:us: [English(US)](./en_US)

---
## 插件描述
- A language that allows the output to be determined based on the language of the user's browser.
- Allow to enable and disable a language (unloaded languages are predominantly English) `because YOURLS is predominantly English`.

---
## 插件截图
![截图_选择区域_20231128182912](https://github.com/8Mi-Tech/yourls-i18n-manager/assets/25455400/4fbd5838-c8bd-42f1-a8bd-57049e6b323d)

---
## 安装教程
- Initialization: modify `<yourls-path>/user/config.php` first
- Search terms `YOURLS_LANG`
- and replace the entire line with the following
```php
define( 'YOURLS_LANG', str_replace('-', '_', current(explode(',', isset($_SERVER['HTTP_ACCEPT_LANGUAGE']) ? $_SERVER['HTTP_ACCEPT_LANGUAGE'] : ''))) );
```
- Once initialization is complete, install the plugin