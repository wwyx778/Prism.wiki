Mirror 内部做了一层 GitHub API token 的字符转换，解决不小心把 token 上传到 GitHub 后被删的问题

下面是获取 `hash` 的步骤

1. 获取 [token](https://github.com/LoeiFy/Mirror/wiki/Token-%E8%AE%BE%E7%BD%AE)
2. 获取你的主域名 `hostname`，例如 `https://mirror.am0200.com` 的主域名为 `mirror.am0200.com`
3. 打开 [Mirror](https://mirror.am0200.com/) 网站，并打开 `开发者工具` 界面
4. 在开发者工具的 `console` tab 页面，输入 js 代码 `window.encrypt('你的token', '你的主域名')`

![example](https://user-images.githubusercontent.com/2193211/54478294-7689cc00-484b-11e9-9f45-8157cf92d180.png)

得到的字符就是 `hash` 串