# 代码片段

放：能独立跑的小脚本、常用命令、配置片段。
**不放**项目业务代码——那在 `E:\AILibrary`。

## 规则

- 一个文件一件事，文件名 = 用途，例如 `pg-查-vector版本.py`
- 文件顶部三行注释：**用途 / 怎么跑 / 依赖**
- 跑通过了再放；没跑通的去 `方案/` 写记录，不要放这里
- 路径一律写绝对路径（`/e/AILibrary/...`），别写「当前目录」

## 清单

| 文件 | 用途 | 什么时候用 |
| --- | --- | --- |
|  |  |  |

## 常用一行命令

```bash
# 三服务状态
curl -s http://127.0.0.1:8080/api/health; curl -s http://127.0.0.1:8000/health

# 谁占了端口
netstat -ano | grep ':8080' | grep LISTENING

# 看容器日志最后 30 行
cd /e/AILibrary/infra && docker compose logs postgres | tail -30
```
