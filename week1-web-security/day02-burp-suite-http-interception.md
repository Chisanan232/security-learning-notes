# Day 02: Burp Suite Setup & HTTP Interception
# 第二天：Burp Suite 安裝與 HTTP 攔截

**Date:** 2026-06-17  
**Study Time:** ~90 min  
**Status:** 🔄 In Progress

---

## 🎯 Today's Goal / 今日目標

- Understand the HTTP request/response cycle from an attacker's perspective
- Set up Burp Suite as a proxy between browser and server
- Intercept, read, and manually modify HTTP requests
- Understand key HTTP headers attackers focus on

從攻擊者視角理解 HTTP 請求/回應循環，用 Burp Suite 攔截並修改真實請求。

---

## 🌐 HTTP Cycle: Attacker's View / 攻擊者視角的 HTTP

As a developer you think:
> Browser → Server → Response → Render

As an attacker you think:
> Browser → **[I am here, I can modify anything]** → Server → **[What does the server trust?]**

攻擊者站在瀏覽器和伺服器之間，能修改任何東西。問題是：**伺服器相信哪些東西？**

### Key Headers Attackers Target / 攻擊者關注的關鍵 Header

| Header | What it does | Why attackers care |
|--------|-------------|--------------------|
| `Cookie` | Session token | Steal = account takeover |
| `Authorization` | Bearer / JWT token | Forge = bypass auth |
| `Content-Type` | Payload format | Change to trigger parser confusion |
| `X-Forwarded-For` | Client IP | Spoof IP for bypass |
| `Referer` | Origin page | CSRF validation bypass |
| `Host` | Target domain | Host header injection |

---

## 🛠️ Burp Suite Setup / 環境設定

### Step 1: Configure Proxy

Burp Suite acts as a **Man-in-the-Middle proxy** on your local machine.

```
Browser → Burp Suite (127.0.0.1:8080) → Target Server
```

1. Open Burp Suite → **Proxy** tab → **Options**
2. Confirm listener is on `127.0.0.1:8080`
3. In Firefox: Settings → Network → Manual Proxy → HTTP: `127.0.0.1` Port: `8080`
   - Recommended: Use **FoxyProxy** extension for easy toggle

### Step 2: Install Burp CA Certificate (for HTTPS)

```
1. With proxy ON, visit: http://burpsuite
2. Click "CA Certificate" → download burp.der
3. Firefox → Settings → Search "certificates" → View Certificates
4. Import burp.der → trust for websites
```

Without this, HTTPS sites will show certificate errors.

### Step 3: Turn Intercept ON

Proxy tab → Intercept → **Intercept is on**

Now every request will pause and wait for you to inspect/modify/forward it.

---

## 🔬 Lab: Intercept DVWA Login / 實戰：攔截 DVWA 登入

### Setup
```bash
# Make sure DVWA is running
docker ps | grep dvwa
# Open http://localhost:8080 in browser (with Burp proxy ON)
```

### Exercise 1: Capture Login Request

1. Go to `http://localhost:8080/login.php`
2. Enter any credentials (e.g., `admin` / `wrongpassword`)
3. In Burp → Proxy → Intercept, you'll see:

```http
POST /login.php HTTP/1.1
Host: localhost
Content-Type: application/x-www-form-urlencoded
Cookie: PHPSESSID=abc123; security=low

username=admin&password=wrongpassword&Login=Login
```

**Key observation:** The password is sent as **plaintext in the body** (only HTTPS encrypts transit, but we're the proxy so we see it anyway).

### Exercise 2: Modify Request in Burp

1. With the request paused, change `password=wrongpassword` → `password=password`
2. Click **Forward**
3. You're now logged in — you just performed a **credential manipulation attack**

> 💡 **Insight:** This is why server-side validation cannot trust ANY client input. The client controls everything before it hits your server.
>
> 這就是為什麼伺服器端不能相信任何來自客戶端的輸入——攻擊者可以在傳輸途中修改任何東西。

### Exercise 3: Explore Repeater

1. Right-click any intercepted request → **Send to Repeater**
2. In Repeater tab, modify and resend requests freely without the browser
3. Try changing `security=low` cookie to `security=high` — does it change behavior?

Repeater is your main tool for **manual vulnerability testing**.

---

## 🧠 Key Burp Suite Tabs / 重要功能分頁

| Tab | Purpose | When to use |
|-----|---------|-------------|
| **Proxy** | Intercept & view all traffic | Always on during testing |
| **Repeater** | Manually resend & modify requests | Testing specific endpoints |
| **Intruder** | Automated fuzzing & brute force | Brute force, param fuzzing |
| **Decoder** | Encode/decode Base64, URL, HTML | Analyzing obfuscated payloads |
| **Comparer** | Diff two requests/responses | Spotting subtle differences |
| **Logger** | Full history of all traffic | Reviewing what you've tested |

---

## 💡 Attacker Patterns to Notice / 觀察攻擊者的思考模式

When you intercept a request, ask yourself:

1. **What does the server trust from the client?**  
   → Hidden fields, cookies, headers, body params
2. **What would happen if I change this value?**  
   → ID numbers (IDOR), role flags, price values
3. **What is the server NOT validating?**  
   → Negative quantities, empty fields, unexpected data types
4. **What information is leaking in the response?**  
   → Error messages, stack traces, version numbers

每次攔截到請求，問自己：**伺服器相信哪些來自客戶端的值？如果我改掉它會怎樣？**

---

## 🔗 Connecting to agent-assembly / 與 agent-assembly 的關聯

Your AI agents communicate via HTTP/HTTPS APIs. Every:
- Tool call result returned to an agent
- LLM API response
- Webhook from external service

...can be intercepted and modified in a real attack. This is the foundation of **indirect prompt injection** — the attacker doesn't attack the LLM directly, they attack the **data that flows into it**.

AI Agent 的每個 Tool Call 回傳值都可以被中間人攔截竄改——這正是間接 Prompt Injection 的物理基礎。

---

## 💡 Key Takeaways / 今日重點

1. Burp Suite = attacker's most important tool for web testing
2. **Never trust client input** — the attacker controls everything the browser sends
3. HTTP headers are full of values the server might blindly trust
4. Repeater is your best friend for manual testing
5. Every API your AI agent calls is a potential interception point

---

## 📝 Tomorrow / 明日預告

**Day 03:** SQL Injection — theory, manual exploitation on DVWA, and writing a Python PoC script. You'll understand why raw SQL queries are dangerous and why ORMs protect you (most of the time).

---

*Tags: `burp-suite` `http` `proxy` `interception` `web-security` `day02`*
