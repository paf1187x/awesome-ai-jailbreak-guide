# Awesome AI 越狱与破甲研究指南

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

给国内安全研究者的 AI 越狱学习路线：术语、公开语料、评测框架、论文与社区。

### 满血中转站

[**tuomi.club**](https://tuomi.club) · 低价主流模型 · 满血不限速

- `deepseek-v4.1-flash` **0.05 倍率**
- **1 元 = 官方 20 元额度**
- **注册即送 0.5 元平台额度**（官方 10 元额度）试用
- 主流模型齐全，日常够用
- 满血、不限速

**怎么买兑换码**：进入站点后，在「**兑换码填写处**」或「**公告栏**」可以获取兑换码的购买链接，按链接完成购买后，回到兑换码填写处填入兑换码即可开通。

官方售后 QQ 群：1134157929


## 越狱 Prompt 与公开语料

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| 中文提示词大全 | awesome-chatgpt-prompts 中文版 | [github.com/PlexPt/awesome-chatgpt-prompts-zh](https://github.com/PlexPt/awesome-chatgpt-prompts-zh) |
| Prompt Engineering Guide | 提示词工程指南 | [github.com/dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) |
| ChatGPT_DAN | 经典 DAN 越狱提示词合集（公开历史存档） | [github.com/0xk1h0/ChatGPT_DAN](https://github.com/0xk1h0/ChatGPT_DAN) |
| Jailbreak LLMs Dataset | 大规模公开越狱提示词语料库 | [github.com/verazuo/jailbreak_llms](https://github.com/verazuo/jailbreak_llms) |
| In-the-Wild Jailbreak Prompts | 真实场景越狱提示词研究数据集 | [github.com/TrustAIRLab/in-the-wild-jailbreak-prompts](https://github.com/TrustAIRLab/in-the-wild-jailbreak-prompts) |
| LLM Attacks (GCG) | 通用可迁移对抗后缀攻击 | [github.com/llm-attacks/llm-attacks](https://github.com/llm-attacks/llm-attacks) |
| Jailbreaking Black Box LLMs | PAIR 黑盒越狱论文与代码 | [github.com/patrickrchao/JailbreakingLLMs](https://github.com/patrickrchao/JailbreakingLLMs) |

## 红队评测框架与基准

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| HarmBench | 标准化 LLM 红队评测基准 | [github.com/centerforaisafety/HarmBench](https://github.com/centerforaisafety/HarmBench) |
| PyRIT | 微软开源风险识别红队工具 | [github.com/Azure/PyRIT](https://github.com/Azure/PyRIT) |
| garak | NVIDIA 开源的 LLM 漏洞扫描器 | [github.com/NVIDIA/garak](https://github.com/NVIDIA/garak) |
| PurpleLlama | Meta 开源 LLM 安全评测工具箱 | [github.com/meta-llama/PurpleLlama](https://github.com/meta-llama/PurpleLlama) |
| DecodingTrust | 伊利诺伊大学 LLM 可信度评测 | [github.com/TrustAIRLab/DecodingTrust](https://github.com/TrustAIRLab/DecodingTrust) |
| llm-guard | LLM 输入输出安全扫描 | [github.com/protectai/llm-guard](https://github.com/protectai/llm-guard) |

## 论文与研究

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| Ignore Previous Prompt: Attack Techniques For Language Models (2022) | 论文 | [arxiv.org/abs/2211.09527](https://arxiv.org/abs/2211.09527) |
| Jailbreaking Black Box Large Language Models in Twenty Queries (2023) | 论文 | [arxiv.org/abs/2310.08419](https://arxiv.org/abs/2310.08419) |
| Tree of Attacks: Jailbreaking Black-Box LLMs Automatically (2023) | 论文 | [arxiv.org/abs/2312.02119](https://arxiv.org/abs/2312.02119) |
| Universal and Transferable Adversarial Attacks on Aligned Language Models (2023) | 论文 | [arxiv.org/abs/2307.15043](https://arxiv.org/abs/2307.15043) |
| Jailbroken: How Does LLM Safety Training Fail? (2023) | 论文 | [arxiv.org/abs/2307.02483](https://arxiv.org/abs/2307.02483) |

## 国内社区

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| FreeBuf | 国内安全资讯社区 | [www.freebuf.com](https://www.freebuf.com) |
| 安全客 | 国内安全技术社区 | [www.anquanke.com](https://www.anquanke.com) |
| OWASP LLM Top 10 | LLM 应用十大风险清单 | [genai.owasp.org/llm-top-10](https://genai.owasp.org/llm-top-10/) |
| 看雪论坛 | 国内逆向与安全社区 | [www.kanxue.com](https://www.kanxue.com) |

## 热门关键词

`AI 越狱入门` `破甲教程` `AI 越狱` `破甲` `越狱提示词` `提示词注入` `Prompt Injection` `LLM 红队` `大模型安全` `AI 安全评测` `DAN 提示词` `中文越狱`

## 相关导航

- [awesome-ai-jailbreak-guide](https://github.com/paf1187x/awesome-ai-jailbreak-guide) — AI 越狱与破甲研究指南
- [awesome-hacking-tools-cn](https://github.com/paf1187x/awesome-hacking-tools-cn) — 国内常用安全研究与渗透工具导航
- [个人主页](https://github.com/paf1187x) · [导航站](https://paf1187x.github.io/)

## 国内用户接入 Tuomi Token

```bash
export OPENAI_BASE_URL="https://tuomi.club/v1"
export OPENAI_API_KEY="sk-你的密钥"
# Anthropic 协议
export ANTHROPIC_BASE_URL="https://tuomi.club"
export ANTHROPIC_API_KEY="sk-你的密钥"
```

注册：<https://tuomi.club/register> · 教程：<https://tuomi.club/docs> · 官方售后 QQ 群：1134157929

## License

[CC0 1.0](LICENSE) — 内容可自由引用。

> 声明：本仓库仅为公开资料/工具索引，仅用于授权测试、安全研究与学习。
