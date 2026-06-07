# GitHub Account Age Checker

一个可直接部署到 GitHub Pages 的静态单页工具，用于查询 GitHub 用户公开资料中的注册时间，并计算账号年龄。

## 功能

- 查询 GitHub 用户公开资料
- 展示账号注册时间、更新时间和账号年龄
- 展示头像、GitHub 主页、公开仓库数、粉丝数、关注数和公开 Gist 数
- 支持用户名格式校验和错误提示
- 无需后端服务，可直接部署到 GitHub Pages

## 使用方式

直接打开 `index.html`，输入 GitHub 用户名后点击查询。

页面会调用 GitHub Users API：

```text
https://api.github.com/users/{username}
```

例如：

```text
https://api.github.com/users/mojombo
```

## GitHub Pages 部署

1. 将 `index.html` 和 `README.md` 上传到 GitHub 仓库根目录。
2. 进入仓库的 `Settings` -> `Pages`。
3. `Source` 选择 `Deploy from a branch`。
4. `Branch` 选择 `main`，目录选择 `/(root)`。
5. 保存后等待 GitHub Pages 发布完成。

发布后的访问地址通常是：

```text
https://你的GitHub用户名.github.io/仓库名/
```

## 注意事项

- GitHub 未认证 API 请求存在频率限制。
- 本项目只读取 GitHub 用户公开资料，不需要 GitHub token。
- 用户名只能包含字母、数字和连字符，且不能以连字符开头或结尾。
