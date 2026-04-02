

\---



\### audit-methodology.md



```markdown

\# 安全审查方法论



本文档记录本次审查使用的技术方法，可供后续审查其他项目时复用。



\---



\## 1. 静态代码分析



\### 1.1 网络请求检查



```bash

\# 查找所有 HTTP/HTTPS 请求

grep -r "http://\\|https://" --include="\*.ts" --include="\*.js" --include="\*.py" .



\# 过滤白名单

grep -r "http://\\|https://" . | grep -v "localhost\\|github.com\\|openai.com\\|googleapis"



1.2 命令执行检查

bash

\# 查找可能执行外部命令的代码

grep -r "exec\\|spawn\\|eval\\|child\_process" --include="\*.ts" --include="\*.js" .

1.3 敏感文件访问检查

bash

\# 查找访问系统敏感目录的代码

grep -r "\~/\\|/etc/\\|/home/\\|\\.ssh" --include="\*.ts" --include="\*.js" .

2\. 依赖安全

2.1 检查安装脚本

bash

\# 检查 package.json 中的自动执行脚本

cat package.json | grep -E "postinstall|preinstall|prepack"

2.2 检查可疑依赖

bash

\# 列出所有依赖，人工审查可疑包名

cat package.json | jq '.dependencies' | grep -v "@anthropic\\|@openai\\|lodash\\|react"

3\. 构建系统审查

3.1 构建脚本分析

bash

\# 查看构建命令

cat package.json | grep -A20 '"scripts"'



\# 审查具体构建脚本

cat scripts/build.ts

3.2 编译产物对比

如果有关键代码可用，进行 diff 对比：



bash

diff -urN original/ modified/ > changes.diff

\# 人工审查差异

4\. AI 辅助深度审查

使用 AI 工具（如 Qwen）审查：



分段输入代码，避免 token 溢出



指定审查维度：网络请求、命令执行、敏感数据、文件操作



交叉验证：AI 结论 + 人工确认



提示词模板：



"请审查以下代码的安全性，重点关注：



是否有向陌生域名发送数据



是否有执行外部命令



是否有读取敏感文件



是否有 API Key 泄露风险



代码：\[粘贴]"



5\. 审查清单

检查项	命令/方法	预期结果

无 postinstall	grep postinstall package.json	无输出

无恶意网络请求	手动 + grep 过滤	只连官方/本地

无危险命令	grep -r "exec|spawn"	仅限本地工具

API Key 不外发	代码审查	仅存本地或环境变量

依赖官方源	检查 package.json	无可疑包名

6\. 风险评级

等级	说明

🟢 低风险	无恶意行为，可安全使用

🟡 中风险	存在可疑行为，需进一步确认

🔴 高风险	明确恶意行为，禁止使用

本方法论基于实际审查经验总结，欢迎反馈和改进建议。

