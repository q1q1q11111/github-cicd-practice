# github-cicd-practice

Web 课程 CI/CD 实验：静态网页自动校验并部署到 GitHub Pages。

- 站点入口：`dist/index.html`
- 工作流：`.github/workflows/deploy-pages.yml`（validate 校验入口文件 → upload artifact → deploy-pages 发布）
- 实验二：`.github/workflows/hello-world.yml`（Hello World CI）

流程：修改 `dist/index.html` → `git push origin main` → Actions 自动校验并发布 → 打开 Pages 网址核对变化。
