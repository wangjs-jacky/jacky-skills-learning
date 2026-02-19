# agent-browser 场景模板库

> 直接复制以下模板，修改参数后使用。

---

## 一、登录认证类

### 1.1 基础登录

```bash
# 替换：URL、@e1/@e2/@e3 为实际的 email/password/submit 引用
agent-browser open https://app.example.com/login && \
agent-browser wait --load networkidle && \
agent-browser snapshot -i && \
agent-browser fill @e1 "your-email@example.com" && \
agent-browser fill @e2 "your-password" && \
agent-browser click @e3 && \
agent-browser wait --url "**/dashboard"
```

### 1.2 登录 + 保存状态

```bash
# 登录后保存认证状态，下次无需重新登录
agent-browser --session-name myapp open https://app.example.com/login && \
agent-browser wait --load networkidle && \
agent-browser snapshot -i && \
agent-browser fill @e1 "your-email@example.com" && \
agent-browser fill @e2 "your-password" && \
agent-browser click @e3 && \
agent-browser wait --url "**/dashboard" && \
agent-browser close

# 后续使用（自动恢复登录状态）
agent-browser --session-name myapp open https://app.example.com/dashboard
```

### 1.3 OAuth 登录（Google/微信等）

```bash
# 处理第三方登录跳转
agent-browser open https://app.example.com/login && \
agent-browser snapshot -i && \
agent-browser click @google_login && \
agent-browser wait --url "**/accounts.google.com**" && \
agent-browser snapshot -i && \
agent-browser fill @email "your-email@gmail.com" && \
agent-browser click @next && \
agent-browser wait 2000 && \
agent-browser snapshot -i && \
agent-browser fill @password "your-password" && \
agent-browser click @submit && \
agent-browser wait --url "**/app.example.com**"
```

### 1.4 2FA 双因素认证

```bash
# 使用 --headed 显示浏览器，手动完成 2FA
agent-browser --headed open https://app.example.com/login && \
agent-browser snapshot -i && \
agent-browser fill @e1 "your-email@example.com" && \
agent-browser fill @e2 "your-password" && \
agent-browser click @e3 && \
echo "请在浏览器中完成 2FA 验证..." && \
agent-browser wait --url "**/dashboard" --timeout 120000 && \
agent-browser state save 2fa-auth.json
```

---

## 二、表单操作类

### 2.1 简单表单

```bash
# 姓名、邮箱、提交
agent-browser open https://example.com/contact && \
agent-browser wait --load networkidle && \
agent-browser snapshot -i && \
agent-browser fill @e1 "张三" && \
agent-browser fill @e2 "zhangsan@example.com" && \
agent-browser fill @e3 "这是留言内容" && \
agent-browser click @submit && \
agent-browser wait --load networkidle && \
agent-browser screenshot result.png
```

### 2.2 复杂表单（下拉/复选/单选）

```bash
agent-browser open https://example.com/register && \
agent-browser wait --load networkidle && \
agent-browser snapshot -i && \
agent-browser fill @name "张三" && \
agent-browser fill @email "test@example.com" && \
agent-browser select @country "China" && \
agent-browser select @city "Beijing" && \
agent-browser check @agree_terms && \
agent-browser check @newsletter && \
agent-browser click @gender_male && \
agent-browser click @submit && \
agent-browser wait --load networkidle
```

### 2.3 文件上传

```bash
# 上传单个文件
agent-browser open https://example.com/upload && \
agent-browser snapshot -i && \
agent-browser upload @file_input /path/to/file.pdf && \
agent-browser click @submit

# 上传多个文件
agent-browser upload @file_input file1.pdf file2.pdf file3.pdf
```

### 2.4 富文本编辑器

```bash
# 先点击编辑器获取焦点，再输入
agent-browser open https://example.com/post/new && \
agent-browser snapshot -i && \
agent-browser click @editor && \
agent-browser type @editor "这是文章标题\n\n这是正文内容..." && \
agent-browser click @publish
```

---

## 三、数据抓取类

### 3.1 单页数据提取

```bash
agent-browser open https://example.com/product/123 && \
agent-browser wait --load networkidle && \
agent-browser snapshot -i && \
echo "商品名称: $(agent-browser get text @name)" && \
echo "价格: $(agent-browser get text @price)" && \
echo "描述: $(agent-browser get text @description)"
```

### 3.2 列表数据提取

```bash
# 使用 JS 提取列表数据
agent-browser open https://example.com/products && \
agent-browser wait --load networkidle && \
agent-browser eval --stdin <<'EOF'
JSON.stringify(
  Array.from(document.querySelectorAll('.product-item')).map(item => ({
    name: item.querySelector('.name')?.textContent,
    price: item.querySelector('.price')?.textContent,
    link: item.querySelector('a')?.href
  }))
)
EOF
```

### 3.3 分页抓取

```bash
#!/bin/bash
BASE_URL="https://example.com/products?page="

for page in {1..10}; do
  agent-browser open "${BASE_URL}${page}"
  agent-browser wait --load networkidle

  agent-browser eval --stdin <<'EOF' >> products.json
  Array.from(document.querySelectorAll('.product')).map(p => ({
    name: p.querySelector('.name')?.textContent
  }))
EOF

  echo "," >> products.json
done

agent-browser close
```

### 3.4 需要登录的数据抓取

```bash
# 先登录
agent-browser --session-name data open https://app.example.com/login && \
agent-browser snapshot -i && \
agent-browser fill @email "user@example.com" && \
agent-browser fill @password "password" && \
agent-browser click @submit && \
agent-browser wait --url "**/dashboard"

# 抓取数据
agent-browser open https://app.example.com/data && \
agent-browser wait --load networkidle && \
agent-browser eval --stdin <<'EOF'
JSON.stringify(
  Array.from(document.querySelectorAll('.data-row')).map(row => ({
    field1: row.querySelector('.col1')?.textContent,
    field2: row.querySelector('.col2')?.textContent
  }))
)
EOF

agent-browser close
```

---

## 四、自动化测试类

### 4.1 登录测试

```bash
#!/bin/bash
test_login() {
  agent-browser open https://app.example.com/login
  agent-browser wait --load networkidle
  agent-browser snapshot -i

  agent-browser fill @email "test@example.com"
  agent-browser fill @password "wrongpassword"
  agent-browser click @submit
  agent-browser wait 2000

  URL=$(agent-browser get url)
  if [[ "$URL" == *"login"* ]]; then
    echo "✅ 错误密码登录测试通过"
  else
    echo "❌ 错误密码登录测试失败"
    agent-browser screenshot login-fail.png
  fi

  agent-browser close
}

test_login
```

### 4.2 表单验证测试

```bash
#!/bin/bash
test_form_validation() {
  agent-browser open https://example.com/register
  agent-browser wait --load networkidle
  agent-browser snapshot -i

  # 测试空表单提交
  agent-browser click @submit
  agent-browser wait 1000

  # 检查是否有错误提示
  ERRORS=$(agent-browser get text @error_container)
  if [[ -n "$ERRORS" ]]; then
    echo "✅ 空表单验证测试通过"
  else
    echo "❌ 空表单验证测试失败"
  fi

  # 测试无效邮箱
  agent-browser fill @email "invalid-email"
  agent-browser click @submit
  agent-browser wait 1000

  agent-browser close
}

test_form_validation
```

### 4.3 页面加载测试

```bash
#!/bin/bash
test_page_load() {
  START=$(date +%s%3N)

  agent-browser open https://example.com
  agent-browser wait --load networkidle

  END=$(date +%s%3N)
  LOAD_TIME=$((END - START))

  if [[ $LOAD_TIME -lt 3000 ]]; then
    echo "✅ 页面加载时间: ${LOAD_TIME}ms"
  else
    echo "⚠️ 页面加载较慢: ${LOAD_TIME}ms"
  fi

  agent-browser close
}

test_page_load
```

---

## 五、截图与文档类

### 5.1 整页截图

```bash
agent-browser open https://example.com && \
agent-browser wait --load networkidle && \
agent-browser screenshot --full full-page.png
```

### 5.2 多页面截图

```bash
#!/bin/bash
PAGES=(
  "https://example.com"
  "https://example.com/about"
  "https://example.com/contact"
)

for url in "${PAGES[@]}"; do
  filename=$(echo "$url" | sed 's/.*\///' | sed 's/^$/home/')
  agent-browser open "$url" && \
  agent-browser wait --load networkidle && \
  agent-browser screenshot --full "${filename}.png"
done

agent-browser close
```

### 5.3 响应式截图（多设备）

```bash
#!/bin/bash
URL="https://example.com"
DEVICES=("iPhone 14" "iPad Pro" "Desktop")

agent-browser open "$URL"

for device in "${DEVICES[@]}"; do
  if [[ "$device" == "Desktop" ]]; then
    agent-browser set viewport 1920 1080
  else
    agent-browser set device "$device"
  fi

  agent-browser wait --load networkidle
  agent-browser screenshot "${device// /-}.png"
done

agent-browser close
```

### 5.4 导出 PDF

```bash
agent-browser open https://example.com/report && \
agent-browser wait --load networkidle && \
agent-browser pdf report.pdf
```

---

## 六、批量操作类

### 6.1 批量发帖

```bash
#!/bin/bash
POSTS=(
  "第一条动态内容"
  "第二条动态内容"
  "第三条动态内容"
)

agent-browser --session-name social open https://social.example.com/login
agent-browser snapshot -i
agent-browser fill @email "user@example.com"
agent-browser fill @password "password"
agent-browser click @submit
agent-browser wait --url "**/home"

for content in "${POSTS[@]}"; do
  agent-browser open https://social.example.com/compose
  agent-browser snapshot -i
  agent-browser fill @content "$content"
  agent-browser click @post
  agent-browser wait 2000
  echo "已发布: $content"
done

agent-browser close
```

### 6.2 批量添加用户

```bash
#!/bin/bash
while IFS=, read -r name email role; do
  agent-browser open https://admin.example.com/users/new
  agent-browser wait --load networkidle
  agent-browser snapshot -i

  agent-browser fill @name "$name"
  agent-browser fill @email "$email"
  agent-browser select @role "$role"
  agent-browser click @submit

  agent-browser wait --url "**/users"
  echo "已添加: $name ($email)"

  agent-browser close
done < users.csv
```

### 6.3 批量下载

```bash
#!/bin/bash
# 获取下载链接
agent-browser open https://example.com/files
agent-browser wait --load networkidle

LINKS=$(agent-browser eval --stdin <<'EOF'
Array.from(document.querySelectorAll('a[download]'))
  .map(a => a.href)
  .join('\n')
EOF
)

agent-browser close

# 下载文件
echo "$LINKS" | while read link; do
  wget "$link"
done
```

---

## 七、监控与定时任务类

### 7.1 价格监控

```bash
#!/bin/bash
# cron: 0 */6 * * * /path/to/monitor.sh

THRESHOLD=100
URL="https://shop.example.com/product/123"

agent-browser open "$URL"
agent-browser wait --load networkidle
agent-browser snapshot -i

PRICE=$(agent-browser get text @price | tr -cd '0-9.')

if (( $(echo "$PRICE < $THRESHOLD" | bc) )); then
  echo "价格低于 $THRESHOLD，当前价格: $PRICE"
  # 发送通知（邮件/webhook）
  curl -X POST "https://api.example.com/notify" \
    -d "message=Price dropped to $PRICE"
fi

agent-browser close
```

### 7.2 网站可用性监控

```bash
#!/bin/bash
URL="https://example.com"
TIMEOUT=10000

START=$(date +%s%3N)
agent-browser open "$URL"
RESULT=$?
END=$(date +%s%3N)

if [[ $RESULT -eq 0 ]]; then
  LOAD_TIME=$((END - START))
  echo "✅ 网站正常，响应时间: ${LOAD_TIME}ms"
else
  echo "❌ 网站不可用"
  # 发送告警
fi

agent-browser close
```

### 7.3 库存监控

```bash
#!/bin/bash
URL="https://shop.example.com/product/123"

agent-browser open "$URL"
agent-browser wait --load networkidle
agent-browser snapshot -i

STOCK=$(agent-browser get text @stock_status)

if [[ "$STOCK" == *"有货"* ]] || [[ "$STOCK" == *"In Stock"* ]]; then
  echo "商品有货: $STOCK"
  # 发送通知
fi

agent-browser close
```

---

## 八、移动端测试类

### 8.1 iOS Safari 测试

```bash
# 前置：npm install -g appium && appium driver install xcuitest

agent-browser -p ios --device "iPhone 16 Pro" open https://example.com && \
agent-browser -p ios wait --load networkidle && \
agent-browser -p ios snapshot -i && \
agent-browser -p ios tap @menu_button && \
agent-browser -p ios swipe up && \
agent-browser -p ios screenshot mobile.png && \
agent-browser -p ios close
```

### 8.2 响应式测试脚本

```bash
#!/bin/bash
URL="https://example.com"

echo "=== 测试移动端视图 ==="
agent-browser set viewport 375 667
agent-browser open "$URL"
agent-browser wait --load networkidle
agent-browser screenshot mobile.png

echo "=== 测试平板视图 ==="
agent-browser set viewport 768 1024
agent-browser open "$URL"
agent-browser wait --load networkidle
agent-browser screenshot tablet.png

echo "=== 测试桌面视图 ==="
agent-browser set viewport 1920 1080
agent-browser open "$URL"
agent-browser wait --load networkidle
agent-browser screenshot desktop.png

agent-browser close
```

---

## 九、调试与排错类

### 9.1 显示浏览器调试

```bash
# --headed 显示浏览器窗口
agent-browser --headed open https://example.com && \
agent-browser wait --load networkidle && \
agent-browser snapshot -i && \
agent-browser highlight @e1
```

### 9.2 查看控制台日志

```bash
agent-browser open https://example.com && \
agent-browser wait --load networkidle && \
agent-browser console && \
agent-browser errors
```

### 9.3 录制操作视频

```bash
agent-browser record start demo.webm && \
agent-browser open https://example.com && \
agent-browser snapshot -i && \
agent-browser click @e1 && \
agent-browser fill @e2 "test" && \
agent-browser click @submit && \
agent-browser wait --load networkidle && \
agent-browser record stop
```

### 9.4 性能追踪

```bash
agent-browser trace start && \
agent-browser open https://example.com && \
agent-browser wait --load networkidle && \
agent-browser trace stop trace.zip
```

---

## 快速参数替换表

| 占位符 | 说明 | 示例 |
|--------|------|------|
| `<url>` | 目标网址 | `https://example.com` |
| `@e1`, `@e2` | 元素引用 | 从 snapshot 获取 |
| `your-email` | 邮箱地址 | `user@example.com` |
| `your-password` | 密码 | `SecurePass123!` |
| `$USERNAME` | 环境变量用户名 | `export USERNAME=user` |
| `$PASSWORD` | 环境变量密码 | `export PASSWORD=pass` |
| `file.json` | 状态文件名 | `auth-state.json` |
| `output.png` | 输出文件名 | `screenshot.png` |
