# MAGI-XHS

EVA/MAGI 灵感的非官方小红书三视角决策小工具。此仓库用于公开平台专用版的对应源码。

## 对应源码与构建

[下载 0.2.8 完整对应源码](./MAGI-XHS-0.2.8-source.zip)。解压后参照 README-SOURCE.md，使用 Node.js 24 LTS 与提交的 package-lock.json 构建：

```sh
npm ci
npm run test:minitool
npm run package:minitool:release
```

已从源码归档重新构建，确认正式产物的 HTML、JS、CSS 与本地候选包逐字节一致。源码归档只包含必要源码、构建配置、依赖锁文件和许可，不包含凭证、浏览器会话或用户议案。

## 当前状态

0.2.8 为发布候选版本，尚未完成正式包手机验收及平台审核。平台 AI 使用同一个模型的三次角色分析与一次综合，不是三个独立厂商模型。部分手机预览中最小 AI 请求返回正数 104003，平台含义和权限条件仍在核对；不保证发布即解决，不将创服模拟器成功等同手机真实调用成功。

## 来源与许可

- 工程基线：[SEELE0/EVA-Magi-AI](https://github.com/SEELE0/EVA-Magi-AI)。
- 终端视觉参考：[vanawaker/jev-magi](https://github.com/vanawaker/jev-magi)。
- 小红书体验参考：XyZ《帮你做决策的 MAGI System（小红书直接用）》。
- 世界观与视觉灵感：《新世纪福音战士》的 MAGI；非官方爱好者项目，与作品官方无关联。

代码采用 AGPL-3.0-or-later，保留原有版权声明和 [LICENSE](./LICENSE)。代码许可不自动授予第三方标识、角色或其他 IP 素材权利。
