# 适用于YOURLS的多语言管理插件

[![Listed in Awesome YOURLS!](https://img.shields.io/badge/Awesome-YOURLS-C5A3BE)](https://github.com/YOURLS/awesome-yourls/)
![Build With Love](https://img.shields.io/badge/Build%20With-❤-FF0000)
![GitHub License](https://img.shields.io/github/license/8Mi-Tech/yourls-i18n-manager?label=开源许可)
![GitHub tag (with filter)](https://img.shields.io/github/v/release/8Mi-Tech/yourls-i18n-manager?label=正式版)
![GitHub commit activity (branch)](https://img.shields.io/github/commit-activity/m/8Mi-Tech/yourls-i18n-manager/main?label=更新频率)
![GitHub last commit (branch)](https://img.shields.io/github/last-commit/8Mi-Tech/yourls-i18n-manager/main?label=最后提交)

- 需要安装 [YOURLS](https://yourls.org) `>= 1.10` 版本
- 选择语言切换页面: [:cn:](./zh_CN) / [:us:](./en_US)
- 当前页面语言为： :cn: [中文(简体)](./zh_CN)
- 如果喜欢这个插件，可以考虑为这个插件点一个`star`

---
## 插件描述
- 一个允许根据用户浏览器使用的语言来判断所输出的语言
- 允许启用与禁用某个语言（未加载的语言则以英语为主）`因为YOURLS主要就是英语`

---
## 插件截图
![截图_选择区域_20231128182813](https://github.com/8Mi-Tech/yourls-i18n-manager/assets/25455400/5957f26f-b8cb-456e-af32-ac4d7c813089)


---
## 安装教程
### PHP功能组件
#### 需要开启如下功能
- `curl`
#### 需解禁指令（指使用宝塔，1Panel的站长）
- `symlink`
### 初始化（可选）：
1. 先修改`<yourls-path>/user/config.php`
2. 搜索关键词 `YOURLS_LANG`
3. 并整行替换成如下内容
```php
define( 'YOURLS_LANG', str_replace('-', '_', current(explode(',', isset($_SERVER['HTTP_ACCEPT_LANGUAGE']) ? $_SERVER['HTTP_ACCEPT_LANGUAGE'] : ''))) );
```
### 安装插件
#### Linux直接安装
```bash
cd <yourls路径>/user/plugins #进入插件文件夹
mkdir yourls-i18n-manager ; cd yourls-i18n-manager
wget -O plugin.php https://github.com/8Mi-Tech/yourls-i18n-manager/raw/main/plugin.php
#中文还需要额外输入如下指令
mkdir languages
wget -O languages/i18n_manager-zh_CN.mo https://github.com/8Mi-Tech/yourls-i18n-manager/raw/main/languages/i18n_manager-zh_CN.mo
```
#### 宝塔环境下
- 接上面的`Linux直接安装` 继续执行如下内容
```bash
cd <yourls路径>/user/plugins
sudo chown -R www:www yourls-i18n-manager
sudo chmod -R 755 yourls-i18n-manager
```
### 启动插件
- 到这一步了，还不知道怎么启动插件吗
- 只要是下载成功，我相信你们是能加载成功插件的