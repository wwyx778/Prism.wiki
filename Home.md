`token` 用于 GitHub API 请求验证

在 [这里](https://github.com/settings/tokens/new) 获取你的 token

### 配置 token 权限

请注意这个 token 只需要只读权限，只需要勾选以下

- read: user   Read all user profile data
- user: email  Access user email addresses (read-only)

如果你的项目是属于一个组织的，还需要勾选一个权限

- read: org   Read org and team membership

像这样:

![screen-shot-2017-07-09-at-09 18 58](https://user-images.githubusercontent.com/2193211/27990449-089ea9a0-648a-11e7-931f-07b9bb21291f.jpg)

添加 token 说明，然后点击 `Generate token`，就可以获得你的 token

Mirror 内部做了一层 GitHub API token 的字符转换，解决不小心把 token 上传到 GitHub 后被删的问题

### 获取 `hash`

1. 获取 [token](https://github.com/LoeiFy/Mirror/wiki/Token-%E8%AE%BE%E7%BD%AE)
2. 获取你的主域名 `hostname`，例如 `https://mirror.am0200.com` 的主域名为 `mirror.am0200.com`
3. 打开 [Mirror](https://mirror.am0200.com/) 网站，并打开 `开发者工具` 界面
4. 在开发者工具的 `console` tab 页面，输入 js 代码 `window.encrypt('你的token', '你的主域名')`

![example](https://user-images.githubusercontent.com/2193211/54478294-7689cc00-484b-11e9-9f45-8157cf92d180.png)

得到的字符就是 `hash` 串