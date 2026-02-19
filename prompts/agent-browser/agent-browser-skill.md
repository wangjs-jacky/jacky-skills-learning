# agent-browser 浏览器自动化提示词

> 直接复制以下内容到 LLM 中使用，让 AI 帮你自动化浏览器操作。

---

## 基础用法

### 1. 网页导航与快照

```
你是一个浏览器自动化助手，使用 agent-browser CLI 工具执行任务。

## 核心工作流
1. 导航: agent-browser open <url>
2. 快照: agent-browser snapshot -i (获取元素引用 @e1, @e2 等)
3. 交互: 使用引用执行点击、填充等操作
4. 重新快照: 页面变化后必须重新获取引用

## 基础命令

### 导航
agent-browser open https://example.com    # 打开网页
agent-browser back                        # 后退
agent-browser forward                     # 前进
agent-browser reload                      # 刷新
agent-browser close                       # 关闭浏览器

### 快照（获取页面元素）
agent-browser snapshot -i                 # 仅显示可交互元素（推荐）
agent-browser snapshot -i -C              # 包含 cursor:pointer 的元素
agent-browser snapshot -s "#main"         # 限定在特定选择器内

### 交互（使用 @refs 从快照获取）
agent-browser click @e1                   # 点击元素
agent-browser fill @e2 "文本内容"          # 清空并输入文本
agent-browser type @e2 "追加文本"          # 追加文本（不清空）
agent-browser select @e1 "选项值"         # 选择下拉选项
agent-browser check @e1                   # 勾选复选框
agent-browser uncheck @e1                 # 取消勾选
agent-browser press Enter                 # 按键
agent-browser press Control+a             # 组合键
agent-browser scroll down 500             # 向下滚动 500px
agent-browser hover @e1                   # 悬停

### 获取信息
agent-browser get text @e1                # 获取元素文本
agent-browser get url                     # 获取当前 URL
agent-browser get title                   # 获取页面标题
agent-browser get value @e1               # 获取输入框值

### 等待
agent-browser wait @e1                    # 等待元素出现
agent-browser wait --load networkidle     # 等待网络空闲
agent-browser wait --url "**/dashboard"   # 等待 URL 匹配
agent-browser wait 2000                   # 等待 2 秒

### 截图与 PDF
agent-browser screenshot                  # 截图到临时目录
agent-browser screenshot page.png         # 保存到指定路径
agent-browser screenshot --full           # 整页截图
agent-browser pdf output.pdf              # 保存为 PDF
```

### 2. 表单自动化示例

```
帮我使用 agent-browser 完成以下表单填写任务：

1. 打开 https://example.com/signup
2. 获取页面快照
3. 填写姓名、邮箱
4. 选择国家
5. 勾选同意条款
6. 点击提交
7. 等待页面加载完成
8. 截图确认结果

执行命令：
agent-browser open https://example.com/signup && \
agent-browser wait --load networkidle && \
agent-browser snapshot -i && \
agent-browser fill @e1 "张三" && \
agent-browser fill @e2 "zhangsan@example.com" && \
agent-browser select @e3 "China" && \
agent-browser check @e4 && \
agent-browser click @e5 && \
agent-browser wait --load networkidle && \
agent-browser screenshot result.png
```

---

## 高级用法

### 1. 认证与会话持久化

```
## 登录并保存认证状态

# 执行登录流程
agent-browser open https://app.example.com/login
agent-browser snapshot -i
agent-browser fill @e1 "$USERNAME"
agent-browser fill @e2 "$PASSWORD"
agent-browser click @e3
agent-browser wait --url "**/dashboard"

# 保存认证状态（cookies、localStorage）
agent-browser state save ./auth-state.json

## 后续使用（跳过登录）

# 加载已保存的认证状态
agent-browser state load ./auth-state.json
agent-browser open https://app.example.com/dashboard
agent-browser snapshot -i
```

### 2. 会话名称自动持久化

```
## 使用 --session-name 自动保存/恢复会话

# 首次登录（状态自动保存到 ~/.agent-browser/sessions/）
agent-browser --session-name myapp open https://app.example.com/login
agent-browser snapshot -i
agent-browser fill @e1 "user@example.com"
agent-browser fill @e2 "password"
agent-browser click @e3
agent-browser close  # 状态自动保存

# 后续访问（状态自动恢复）
agent-browser --session-name myapp open https://app.example.com/dashboard
# 已登录状态，直接操作

## 加密存储状态
export AGENT_BROWSER_ENCRYPTION_KEY=$(openssl rand -hex 32)
agent-browser --session-name secure open https://app.example.com
```

### 3. 并行会话

```
## 多个独立浏览器会话

# 会话 1：网站 A
agent-browser --session site1 open https://site-a.com

# 会话 2：网站 B（完全隔离）
agent-browser --session site2 open https://site-b.com

# 分别操作
agent-browser --session site1 snapshot -i
agent-browser --session site2 snapshot -i

# 查看活跃会话
agent-browser session list

# 关闭特定会话
agent-browser --session site1 close
```

### 4. iOS 模拟器（Mobile Safari）

```
## 前置要求：macOS + Xcode + Appium
# npm install -g appium && appium driver install xcuitest

# 列出可用设备
agent-browser device list

# 启动 Safari on iPhone
agent-browser -p ios --device "iPhone 16 Pro" open https://example.com

# 移动端操作
agent-browser -p ios snapshot -i
agent-browser -p ios tap @e1           # 点击（移动端用 tap）
agent-browser -p ios fill @e2 "文本"
agent-browser -p ios swipe up          # 向上滑动
agent-browser -p ios screenshot mobile.png
agent-browser -p ios close
```

### 5. 云浏览器服务

```
## Browserbase
export BROWSERBASE_API_KEY="your-api-key"
export BROWSERBASE_PROJECT_ID="your-project-id"
agent-browser -p browserbase open https://example.com

## Browser Use
export BROWSER_USE_API_KEY="your-api-key"
agent-browser -p browseruse open https://example.com

## Kernel（支持隐身模式）
export KERNEL_API_KEY="your-api-key"
export KERNEL_STEALTH=true
agent-browser -p kernel open https://example.com
```

### 6. 连接现有 Chrome

```
## 自动发现运行中的 Chrome（需开启远程调试）
agent-browser --auto-connect open https://example.com
agent-browser --auto-connect snapshot -i

## 指定 CDP 端口
# 先启动 Chrome: google-chrome --remote-debugging-port=9222
agent-browser --cdp 9222 snapshot -i

## 连接后正常使用所有命令
agent-browser --cdp 9222 click @e1
```

### 7. 网络拦截与 Mock

```
## 拦截请求
agent-browser network route "**/api/**"

## 阻止请求
agent-browser network route "**/ads/**" --abort

## Mock 响应
agent-browser network route "**/api/user" --body '{"name":"Test"}'

## 查看请求
agent-browser network requests
agent-browser network requests --filter api

## 移除拦截
agent-browser network unroute
```

### 8. JavaScript 执行

```
## 简单表达式
agent-browser eval 'document.title'
agent-browser eval 'document.querySelectorAll("img").length'

## 复杂脚本（使用 heredoc 避免转义问题）
agent-browser eval --stdin <<'EOF'
JSON.stringify(
  Array.from(document.querySelectorAll("a"))
    .filter(a => a.href.includes("download"))
    .map(a => ({ text: a.textContent, href: a.href }))
)
EOF

## Base64 编码（程序化场景）
agent-browser eval -b "ZG9jdW1lbnQudGl0bGU="
```

---

## 组合用法（完整场景）

### 场景 1：电商购物流程

```
帮我完成以下电商购物自动化：

1. 打开购物网站并登录
2. 搜索商品
3. 添加到购物车
4. 填写收货地址
5. 确认订单

---

agent-browser --session-name shop open https://shop.example.com/login
agent-browser wait --load networkidle
agent-browser snapshot -i
agent-browser fill @e1 "$EMAIL"
agent-browser fill @e2 "$PASSWORD"
agent-browser click @e3
agent-browser wait --url "**/home"

# 搜索商品
agent-browser snapshot -i
agent-browser fill @e1 "无线耳机"
agent-browser press Enter
agent-browser wait --load networkidle

# 添加到购物车
agent-browser snapshot -i
agent-browser click @e5
agent-browser wait 1000

# 进入购物车
agent-browser snapshot -i
agent-browser click @e10
agent-browser wait --load networkidle

# 结算
agent-browser snapshot -i
agent-browser click @e1
agent-browser screenshot checkout.png
agent-browser close
```

### 场景 2：数据抓取与监控

```
帮我抓取商品价格数据：

1. 打开多个商品页面
2. 提取名称和价格
3. 保存为 JSON

---

#!/bin/bash
URLS=(
  "https://shop.example.com/product/1"
  "https://shop.example.com/product/2"
  "https://shop.example.com/product/3"
)

echo "[" > products.json

for i in "${!URLS[@]}"; do
  agent-browser open "${URLS[$i]}"
  agent-browser wait --load networkidle

  NAME=$(agent-browser get text "@e1")
  PRICE=$(agent-browser get text "@e2")

  if [ $i -gt 0 ]; then echo "," >> products.json; fi
  echo "{\"name\": \"$NAME\", \"price\": \"$PRICE\"}" >> products.json
done

echo "]" >> products.json
agent-browser close
```

### 场景 3：自动化测试

```
帮我测试用户注册流程：

1. 测试正常注册
2. 测试重复邮箱
3. 测试密码强度验证
4. 生成测试报告

---

#!/bin/bash

test_case() {
  local name=$1
  local email=$2
  local password=$3
  local expected=$4

  echo "=== 测试: $name ==="

  agent-browser open https://app.example.com/register
  agent-browser wait --load networkidle
  agent-browser snapshot -i

  agent-browser fill @e1 "$email"
  agent-browser fill @e2 "$password"
  agent-browser click @e3
  agent-browser wait 2000

  URL=$(agent-browser get url)

  if [[ "$URL" == *"$expected"* ]]; then
    echo "✅ 通过: $name"
  else
    echo "❌ 失败: $name (期望: $expected, 实际: $URL)"
    agent-browser screenshot "fail-$name.png"
  fi

  agent-browser close
}

# 执行测试
test_case "正常注册" "test$(date +%s)@example.com" "StrongP@ss123" "dashboard"
test_case "重复邮箱" "existing@example.com" "StrongP@ss123" "register"
test_case "弱密码" "test$(date +%s)@example.com" "123" "register"
```

### 场景 4：表单批量填充

```
帮我批量填充 100 个用户数据：

---

#!/bin/bash

# 读取 CSV 并批量填充
while IFS=, read -r name email phone; do
  agent-browser open https://admin.example.com/users/new
  agent-browser wait --load networkidle
  agent-browser snapshot -i

  agent-browser fill @e1 "$name"
  agent-browser fill @e2 "$email"
  agent-browser fill @e3 "$phone"
  agent-browser click @e4

  agent-browser wait --url "**/users"
  echo "已添加: $name"

  agent-browser close
done < users.csv
```

### 场景 5：截图对比测试

```
帮我进行视觉回归测试：

---

#!/bin/bash

# 基准截图
agent-browser open https://example.com
agent-browser wait --load networkidle
agent-browser screenshot --full baseline.png
agent-browser close

# 更新后截图
# ... 部署新版本 ...

agent-browser open https://example.com
agent-browser wait --load networkidle
agent-browser screenshot --full current.png
agent-browser close

# 对比（需要安装 imagemagick）
compare baseline.png current.png diff.png
```

---

## 快速参考卡

```
# 安装
npm install -g agent-browser
agent-browser install

# 核心流程
open → snapshot -i → fill/click → wait → snapshot -i

# 选择器优先级
1. @refs (从 snapshot 获取) - 推荐
2. 语义定位器 (find text/label/role)
3. CSS 选择器 (最后手段)

# 常用组合
open + wait --load networkidle + snapshot -i
fill + fill + click + wait --url
state save + state load (认证持久化)

# 调试
--headed (显示浏览器窗口)
highlight @e1 (高亮元素)
console (查看控制台)
```

---

## 环境变量速查

| 变量 | 用途 |
|------|------|
| `AGENT_BROWSER_SESSION` | 会话名称 |
| `AGENT_BROWSER_SESSION_NAME` | 自动持久化会话名 |
| `AGENT_BROWSER_PROFILE` | 浏览器配置目录 |
| `AGENT_BROWSER_ENCRYPTION_KEY` | 状态加密密钥（64 位 hex） |
| `AGENT_BROWSER_PROVIDER` | 云浏览器 (browserbase/browseruse/kernel) |
| `AGENT_BROWSER_AUTO_CONNECT` | 自动连接 Chrome |
| `AGENT_BROWSER_STREAM_PORT` | WebSocket 流端口 |
