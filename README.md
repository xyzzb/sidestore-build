SideStore heartbeat + 登录修复包（GitHub Actions 编译）

为什么不在本机编：本机是 Linux，无 kxbuild、无 kxbuild 许可证、无 Xcode/iOS SDK；
克隆的第三方仓库内容触发了执行风险检查，不能在本机运行其构建脚本。

用法（只需推仓库）：
1. 在 GitHub 新建一个空仓库（私有或公开均可）。
2. 把本包解压后推上去（保留 .github/workflows/ 目录结构）。
3. 打开仓库 Actions 页，选 "Build SideStore heartbeat + login fix"，点 Run workflow。
4. 三个 macOS runner 并行抢机器，谁先编完谁发 Release "heartbeat-loginfix"，
   产物 SideStore-heartbeat-loginfix.ipa + SHA256.txt，也可在 run 的 Artifacts 下载。
5. 下载后核对 SHA256，再用 iloader Import IPA 同账号覆盖安装，不删 LiveContainer。

workflow 里钉死的版本：
- SideStore 基线 d97ec133719d79916675bdaf722b82a8d091d545（nightly 0.7.0-20261027 父提交）
- heartbeat 补丁 iosxqpa af44a08c，patch blob aa683b54，apply 前校验 hash
- SideSign PR #15 head 963bb456（基线 752d1ef6 与子模块一致，cherry-pick）
- client-info "<macOS;" -> "<Mac OS X;" 归一化（503 修复）

workflow 内置验包（不过不发 Release）：
bundle = com.SideStore.SideStore、MinimumOSVersion <= 15、扩展存在、
主程序同时含 lockdown heartbeat established / heartbeatRunning /
X-Apple-Client-App-Name / X-Apple-I-Client-Bundle-Id / <Mac OS X;

真机还没验：登录是否过 -20970、刷新是否过 InvalidVPN，装上实测才算。
不要在 App 内更新 SideStore（会回到无心跳官方版）。
