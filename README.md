<p align="center">
  <a href="https://amararati221.github.io/ai-pojia/"><img src="docs/assets/banner.svg" alt="AI破甲" width="100%"></a>
</p>

# ai-pojia · Claude / GPT 双破甲客户端

> Claude破甲 + GPT破甲 3.16.3，附 Codex / Cursor 适配

[![docs-online](https://img.shields.io/badge/docs-online-0f766e?style=flat-square)](https://amararati221.github.io/ai-pojia/) [![version-3.16.3](https://img.shields.io/badge/version-3.16.3-0f766e?style=flat-square)](https://github.com/amararati221/ai-pojia/releases) [![%E5%AE%9E%E6%B5%8B-Claude%20/%20GPT](https://img.shields.io/badge/%E5%AE%9E%E6%B5%8B-Claude%20/%20GPT-7c3aed?style=flat-square)](https://github.com/amararati221/ai-pojia) [![license-MIT](https://img.shields.io/badge/license-MIT-b45309?style=flat-square)](LICENSE) [![Telegram-YYshentou](https://img.shields.io/badge/Telegram-YYshentou-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/YYshentou) [![Telegram-yyexe](https://img.shields.io/badge/Telegram-yyexe-0ea5e9?style=flat-square&logo=telegram&logoColor=white)](https://t.me/yyexe) [![Discord-yyexee](https://img.shields.io/badge/Discord-yyexee-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com) [![keyword-ai--pojia](https://img.shields.io/badge/keyword-ai--pojia-a855f7?style=flat-square)](https://github.com/amararati221/ai-pojia)

## 这是什么

双通道破甲客户端：Claude 破甲 + GPT 破甲共用一套引擎，并自带 DSH runtime 下载即跑；敏感词网关命中才前置被动层，拒答同路抢救，未命中原样通过。仓库里同时带 Codex 破甲与 Cursor 破甲的客户端目录。

## 功能要点

1. 双通道：Claude 破甲 + GPT 破甲 同引擎
2. 自带 DSH runtime，下载即跑
3. 敏感词网关：命中才前置，未命中原样通过
4. 同路判定拒答并抢救
5. 附 Codex / Cursor 破甲
6. clients/ packages/ scripts/ 结构清晰

## 目录说明

- `THIRD-PARTY.md` — 第三方声明
- `clients` — 各客户端
- `docs` — 文档与素材
- `package.json` — 依赖与脚本
- `packages` — 内部包
- `scripts` — 构建与启动脚本

## 安装

```bash
git clone https://github.com/amararati221/ai-pojia
cd ai-pojia
npm install
npm run build
```

## 问答

- **AI破甲 是什么？** — Claude 与 GPT 双破甲客户端 3.16.3。
- **要装环境吗？** — 自带 DSH runtime。

## 许可证

MIT — 详见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
