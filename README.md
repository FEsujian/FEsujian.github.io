# Nuxt3-Blog

Nuxt3-Blog 是一个基于 Nuxt3 框架开发的个人博客平台，专为介绍 FEsujian 的个人信息和专业知识而设计。这个博客不仅涵盖了 FEsujian 的职业经历、项目经验和技术文章，还包含了他在前端开发领域的深刻见解和实践技巧。

## 在线预览

[https://festar.net/](https://festar.net/)

## GitHub Pages

静态部署由 `.github/workflows/deploy-pages.yml` 完成。项目页地址为：

[https://FEsujian.github.io/nuxt3-blog/](https://FEsujian.github.io/nuxt3-blog/)

构建时通过 `NUXT_APP_BASE_URL` 自动设置 `/nuxt3-blog/` 路径前缀。联系表单改为打开本机邮件客户端，避免在静态站点中暴露服务器凭据。

## 项目截图

[![pkQZ91A.png](https://s21.ax1x.com/2024/05/23/pkQZ91A.png)](https://imgse.com/i/pkQZ91A)

## 安装依赖

```bash
# npm
npm install

# pnpm
pnpm install

# yarn
yarn install
```

## 开发

```bash
# npm
npm run dev

# pnpm
pnpm run dev

# yarn
yarn dev

```
启动开发服务器 `http://localhost:3000`

## 编译

```bash
# npm
npm run build

# pnpm
pnpm run build

# yarn
yarn build
```

本地预览生产版本:

```bash
# npm
npm run preview

# pnpm
pnpm run preview

# yarn
yarn preview
```
