\# OpenClaude 安全审查完整报告



\*\*审查日期\*\*：2026-04-02  

\*\*审查者\*\*：Angela  

\*\*项目来源\*\*：gitlawb.com（已声明来源，不提供代码）



\---



\## 1. 审查背景



收到一个来自可疑域名 `gitlawb.com` 的 AI 项目，用户担心可能存在安全风险。本审查旨在验证代码安全性，不涉及代码传播。



\---



\## 2. 审查方法



\### 2.1 工具链

\- 手动 diff 对比（与 Claude Code 原版）

\- 静态代码分析（grep、正则匹配）

\- AI 辅助深度审查（Qwen）



\### 2.2 检查维度

| 维度 | 检查方法 |

|------|----------|

| 网络请求 | `grep -r "http://\\|https://"` 过滤白名单 |

| 命令执行 | `grep -r "exec\\|spawn\\|eval"` |

| 敏感文件读取 | `grep -r "\~/\\|/etc/\\|/home/"` |

| 依赖安全 | 检查 package.json 可疑包名 |

| 构建脚本 | 检查 postinstall/preinstall |



\---



\## 3. 发现摘要



\### 3.1 代码差异分析



与原版 Claude Code 对比，主要差异：



| 差异类型 | 说明 | 风险评估 |

|----------|------|----------|

| import 路径修改 | `react/compiler-runtime` → `react-compiler-runtime` | ✅ 正常依赖适配 |

| 移除 inline source map | 构建工具从 tsc 换成 Bun | ✅ 正常优化 |

| 品牌重命名 | "Claude Code" → "Open Claude" | ✅ 正常 |

| 增加 OpenAI 兼容层 | `createOpenAIShimClient` | ✅ 功能添加 |

| 移除遥测代码 | 删除 analytics 相关调用 | ✅ 正常清理 |

| 动态 import 包装 | `importRuntimeModule` 函数 | ✅ 懒加载优化 |



\*\*未发现\*\*：恶意后门、数据窃取、远程控制代码。



\---



\### 3.2 API Key 处理审查



`scripts/provider-launch.ts` 是核心配置脚本：



```typescript

// 审查发现：API Key 处理逻辑

function sanitizeApiKey(key: string | null): string | undefined {

&#x20; if (!key || key === 'SUA\_CHAVE') return undefined

&#x20; return key

}



// 保存到本地 .json 文件，无网络发送

writeFileSync(outputPath, JSON.stringify(profile, null, 2), 'utf8')

3.3 网络请求审查
所有检测到的网络请求：

目标	用途	评估
http://localhost:11434	本地 Ollama 检查	✅ 安全
https://api.openai.com/v1	OpenAI API	✅ 官方
https://generativelanguage.googleapis.com	Google Gemini	✅ 官方
结论：无陌生域名请求。

3.4 构建脚本审查
package.json scripts：

json
"scripts": {
  "build": "bun run scripts/build.ts",
  "dev": "bun run build && node dist/cli.mjs"
  // 无 postinstall/preinstall
}
结论：安装时不自动执行任何脚本。

3.5 孤立文件审查
发现两个 Python 文件未被 TypeScript 代码引用：

ollama_provider.py

smart_router.py

经 Qwen 深度审查：

功能已被 TypeScript 版本替代

未被任何 TS/JS 文件 import

无安全风险（未被调用）

建议：使用前可删除。

4. 最终结论
维度	结论
代码安全性	✅ 安全
是否有后门	❌ 无
是否窃取 API Key	❌ 无
是否破坏系统	❌ 无
是否可安全使用	✅ 是（需自行配置 API Key）
综合评级：🟢 低风险，可安全使用

5. 使用建议
如决定使用该项目：

删除孤立文件：

bash
rm ollama_provider.py smart_router.py
配置 API Key（不要提交到 Git）：

bash
# 方式1：环境变量
export OPENAI_API_KEY=sk-xxxxx

# 方式2：命令行参数
bun run dev:openai -- --api-key sk-xxxxx
本地模型（Ollama）：

bash
ollama pull llama3.2:3b
bun run dev:ollama -- --model llama3.2:3b
6. 致谢
感谢开源社区提供的审查工具和方法论。

本报告仅记录审查过程和结论，不构成对原项目的背书。使用者应自行验证。

报告结束

