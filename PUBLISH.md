# 上传 GitHub

仅把 `github_repo` 目录作为 Git 仓库根目录，不要把外层材料目录或 `local_reference_DO_NOT_UPLOAD` 上传。

发布前补充 LICENSE，并完成 LICENSES.md 中的许可确认；从当前工程导出生产资料和验证报告。GitHub 仓库描述可使用：

“FCS961K-L SDIO Wi-Fi 扩展板（AX7Z100/J33），含嘉立创工程与 AIC8800 Linux 驱动移植材料；硬件验证进行中。”

建好 GitHub 仓库后，在本目录执行以下命令，把占位地址换成你自己的仓库：

```sh
git init
git add .
git commit -m "Add FCS961K-L carrier design and Linux driver materials"
git branch -M main
git remote add origin https://github.com/YOUR_ACCOUNT/YOUR_REPOSITORY.git
git push -u origin main
```

本次仅整理本地文件，没有创建 GitHub 仓库、推送、发布 Release 或更改分享权限。
