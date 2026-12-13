# Discord Bot

一個使用 discord.py 的 Discord 機器人。

## 功能

- 頻道管理（刪除、鎖定、解鎖、NSFW）
- 身份組批量建立
- 成員踢出 / 停權
- 訊息發送
- 伺服器設定修改

## 指令列表

| 指令 | 說明 |
|------|------|
| `.setup` | 執行完整流程（刪頻道、建身分組、建頻道、發送訊息、改頭像與名稱） |
| `.delete` | 刪除伺服器所有頻道 |
| `.kick_all` | 踢出所有成員 |
| `.ban_all` | 停權所有成員 |
| `.leave` | 機器人離開伺服器 |
| `.spam` | 在所有文字頻道發送訊息 |
| `.croles` | 建立 100 個身份組 |
| `.invs_delete` | 刪除所有邀請連結 |
| `.nsfw_all` | 將所有文字頻道設為 NSFW |
| `.unnsfw_all` | 取消所有文字頻道 NSFW |
| `.lock` | 鎖定所有文字頻道 |
| `.unlock` | 解鎖所有文字頻道 |
| `.help` | 將指令列表傳送到私訊 |

## 安裝

1. 安裝 Python 3.10 或以上版本

2. 安裝套件：

```bash
pip install -r requirements.txt
