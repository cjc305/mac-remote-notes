# Mac 遠端連線筆記

> 對話日期：2026-05-15

## 問題：如何讓遠端的 Mac 連入我的 Mac

---

## 方案一：螢幕分享（VNC）

**被連端設定：**
- 系統設定 → 一般 → 共享 → 開啟「螢幕共享」

**連入方：**
- Finder → 前往 → 連接伺服器 → `vnc://對方IP`

---

## 方案二：SSH

**被連端設定：**
- 系統設定 → 一般 → 共享 → 開啟「遠端登入」

**連入方：**
```bash
ssh 使用者名稱@IP
```

---

## 跨網路（不同網段）方案

### TeamViewer（最省事，免設路由器）
- 兩台都裝 TeamViewer
- 被連端顯示 ID + 密碼 → 連入方輸入即可

### SSH + Port Forwarding
1. 被連端開啟遠端登入
2. 查本機 IP：`ipconfig getifaddr en0`
3. 路由器設定 Port Forwarding：外部 Port 22 → 內部 IP:22
4. 查對外 IP：https://whatismyip.com
5. 連入方執行：`ssh 使用者名稱@對外IP`

### Tailscale（VPN P2P，安全性高）
- 兩台都裝 Tailscale，登入同帳號，直接用內網 IP 互連

---

## 推薦順序

```
TeamViewer（最省事）
  ↓ 不想裝第三方
SSH + Port Forwarding
  ↓ 需要 GUI
VNC + Port Forwarding（Port 5900）
```
