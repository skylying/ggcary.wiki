(置頂)
### 中英對照 wording
[Google doc](https://docs.google.com/spreadsheets/d/1jq-sfgeFiXgB6ly4HblYZBfsdNYCwJibOwVvYXo_jhQ/edit#gid=1654744243)

### Wireframe
[Wireframe](https://app.moqups.com/skylying/Ac5tTmrny4/view)

## ggcary_v10 (01/22)
### Change Log

- 修正 app tracking 會用到的所有 page name

### pdf 檔案
https://github.com/skylying/ggcary/raw/master/GGCarry_wireframe_v10.pdf


---


## ggcary_v9 (01/12)
### Change Log

- 補完所有表單 error message
- 補充一頁 tutorial 4

### pdf 檔案
https://github.com/skylying/ggcary/raw/master/GGCarry_wireframe_v9.pdf


---

## ggcary_v8 (12/18) Feature Lock Version
### Change Log

- 新增趣味競猜封盤 UI
- 賽事統計資料 & 賽果因 in-play 不支援, 移除賠率競猜上方的入口 icon
- 移除充值頁面的小幫手文案區, 統一移到 tip icon 點擊開新頁面處理


### pdf 檔案
https://github.com/skylying/ggcary/raw/master/GGCarry_wireframe_v8.pdf


---

## ggcary_v7 (12/8)
### Change Log
- 新增 app 更新介面, 分兩種狀況, 非強制更新與強制更新
- Reset Password 的頁面因為技術限制, 新增 username 欄位
- profile setting 中移除 claim 按鈕, 改為統一發送任務完成獎勵訊息
- 整合 deposit & withdraw history 到單一頁面, 用 tab 切換
- 本地銀行充值移除存款時間和來源帳號兩個必填選項
- 標註所有送審時需要隱藏的頁面與元件

### pdf 檔案
https://github.com/skylying/ggcary/raw/master/GGCarry_wireframe_v7.pdf

---

## ggcary_v6 (11/28)
### Change Log
- welcome page 新增一頁, 並調整文案
- 新增 App splash page
- 移除註冊成功的 popup dialog
- 大幅簡化註冊流程
  - 現在註冊只剩下帳號密碼便可通關, 其餘資訊全部放在 Profile Setting 裡面補足
  - Withdraw 前需填妥四大訊息, 每填完一個 (或驗證完) 皆會收到小筆金額獎賞 (數字另議)
    - 真實姓名
    - 手機
    - 信箱
    - 個人帳戶
- Withdraw 改變, 列出四項必填訊息, 並引導使用者到 Profile Setting 補足後才能進行提款
- 新增 Verification Email UI
- 在賠率競猜新增賽事分析頁入口按鈕, 後面新增賽事分析的 listview + detail view
- 本地銀行充值與 web UI 同步, 移除充值時間與來源帳戶這兩個選項, 新增存款人姓名

### pdf 檔案
https://github.com/skylying/ggcary/raw/master/GGCarry_wireframe_v6.pdf

---
## ggcary_v5 (11/24)
### Change Log
- 新增 news 的閱覽量數字顯示
- 新增 Withdraw (Mobile Not Verified) 頁面
  - 頁內按鈕點擊直接跳轉 Profile => Profile Settings
- 新增 Withdraw (Verified but no account) 頁面
- 合併 Profile setting 裡面的 edit 與 verify 按鈕, 並整合兩個 flow
- 每一獨立頁面左上角新增友盟 tracking 的 page name
- 初次進入 app 時, 在為登入的狀況下, landing page 改為趣味競猜 (之前是賠率競猜)
  - 在登入的狀況下, landing page 為賠率競猜

### pdf 檔案
https://github.com/skylying/ggcary/raw/master/GGCarry_wireframe_v5.pdf

--- 
## ggcary_v4 (11/16)
### Change Log
- 更新中英對照 wording
- 手機驗證頁面的 X 為避免混淆為關閉 app, 改為 Back
- 新增 Forget password 手機驗證流程
- Welcome 3 頁結束後原本跳轉 News,改為先跳轉 Login
  - Login 左上角在第一次強迫進入時顯示「稍後再說」
  - 不是從 welcome 進來的話就顯示「關閉」, 點擊後返回原本的地方
  - 點擊稍後在說之後導入競猜頁
- 手機驗證新增在後台可以切換的機制
  - 開啟驗證狀態下：
    - 註冊點擊 Submit 後跳轉 Verification Code 頁, 不可 skip
  - 未開啟驗證狀態下：
    - 註冊點擊 Submit 後若手機格式無誤, 直接放行進入競猜頁
    - Profile Setting 頁面新增編輯與驗證按鈕流程
    - Withdraw 頁新增警示訊息, 驗證完手機後方能提現
- App Landing page 改為賠率競猜, Navigation Bar 的 News 和競猜交換位置
  - 進入競猜時必須有 Loading 的緩衝 UI 
  - ** 如果使用者為 Guest, landing 頁為趣味競猜 ** (重要)
- 標示現有的 webview 
  - News detail 頁 (非 News 主頁)
  - Promotion detail 頁 (非 Promotion 主頁)
  - 賠率競猜的數據分析頁
  - Reward 頁
  - 商城


### pdf 檔案
https://github.com/skylying/ggcary/raw/master/GGCarry_wireframe_v4.pdf

--- 
## ggcary_v3 (11/13)
### Change Log
- 註冊頁移除 email, 改為 mobile, 並新增 mobile 驗證流程
- 登入頁移除 social login 按鈕
- 新增 License Agreement 頁面 (原本 About 下面那段移到獨立頁面)
- Ranking 頁新增 Rank History 介面
- Ranking 頁新增 Guest 介面
- 競猜頁新增說明： 
  - 使用者為訪客 => 點到競猜預設 tab 為趣味競猜, 點擊房間卡片後跳轉登入頁, 點擊賠率 tab 跳轉登入頁
  - 試用者為註冊會員 => 點到競猜預設 tab 為賠率競猜

### pdf 檔案
https://github.com/skylying/ggcary/raw/master/GGCarry_wireframe_v3.pdf

---

## ggcary_v2 (11/10)
### Change Log
- 新增 Live Chat
- 修改部分 wording
- 把 logout 移到 profile 下面

### pdf 檔案
https://github.com/skylying/ggcary/raw/master/GGCarry_wireframe_v2.pdf