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