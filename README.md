# hookvip-upstream

**NewHookVip 官方上游资源索引仓库**：只记录版本、官方直链、校验值、使用前提与边界说明。
本仓库**不存放、不修改、不重打包、不二次分发**上游 APK。

> 上游：`https://github.com/Xposed-Modules-Repo/top.hookvip.pro`（NewHookVip，4.4k+ stars）
> 支持框架：LSPosed / LSPatch
> 上游 README 明确：「禁止售卖、倒卖或二次打包分发本模块」，且**未声明开源许可证**。
> 因此这里只做索引，APK 一律从上游官方 Releases 页面获取。

## 最新正式版

| 项 | 值 |
|---|---|
| 版本 | v4.1.7 |
| Release tag | `26101521-4.1.7` |
| 发布时间 | 2026-10-15 |
| 资产 | `HookVip-v4.1.7-release.Apk` |
| 大小 | 7,654,714 字节 |
| SHA-256 | 见 `SHA256SUMS.txt`（由 CI 从官方资产实测写入） |
| 官方直链 | `https://github.com/Xposed-Modules-Repo/top.hookvip.pro/releases/download/26101521-4.1.7/HookVip-v4.1.7-release.Apk` |

校验命令：

```bash
sha256sum -c SHA256SUMS.txt
```

## 使用前提（原样转述上游）

1. 设备需有 **LSPosed**（推荐，可用全部功能）或 **LSPatch**（仅破解功能、仅本地模式）
2. 安装官方原版 APK，在框架里启用模块并**精确勾选目标应用**，不要全选
3. 重启目标应用后生效；拓展功能需在模块主页/侧滑栏内单独开启
4. 仅接受上游 GitHub Issues 反馈，不通过群消息处理

## 边界声明

- 本仓库是**第三方索引**，不是上游镜像、不是分支、不代表上游作者
- 不含任何自研 Hook 代码、注入逻辑、提权代码、开机自启或联网 SDK
- 上游模块用途为「解锁部分 App 会员功能 / 解除部分功能限制」，请仅用于**学习与研究**，
  遵守目标应用的服务条款与所在地法律；原作者免责声明要求「禁止售卖、倒卖或二次打包分发」
- 上游无 LICENSE，任何对源码/APK 的再分发都需先取得原作者授权
- 索引里的 SHA-256 只能证明「文件与上游官方资产一致」，**不等于安全审计结论**

## 仓库内容

- `README.md`：本说明
- `SHA256SUMS.txt`：CI 实测的官方资产校验值
- `UPSTREAM.md`：版本沿革、上游入口、相关同名项目辨析
- `VERSION.md`：CI 自动写入的上游最新版本元数据
- `.github/workflows/verify-upstream.yml`：定期核对官方最新版本与校验值，只写文本结果
