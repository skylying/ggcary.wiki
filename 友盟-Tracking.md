| Page Name | Action Point | Event Name | Remark |
| ------------- | ------------- | ------------- |  ------------- |
| welcome_1 | -  | - | - |
| welcome_2 | -  | - | - |
| welcome_3 | 開始使用按鈕  | welcome_complete | - |
| login | Close | giveup_login | - |
| login | Later | skip_login | - |
| login | Login | login | - |
| login | - | login_failed | 登入失敗時 |
| login | forgot password? | forgot_password | - |
| reset_password_1 | Next | confirm_number | - |
| reset_password_1 | - | wrong_format | 手機格式錯誤時 |
| reset_password_2 | Next | reset_code_verify | - |
| reset_password_2 | Resend | reset_code_resend | - |
| reset_password_2 | - | reset_code_verify_failed | 驗證碼錯誤時 |
| reset_password_3 | Submit | reset_password | - |
| reset_password_3 | - | password_not_match | 兩次密碼不同時 |
| signup | Close | giveup_signup | - |
| signup | Later | skip_signup | - |
| signup | - | signup_incorrect_format | 註冊資訊不符格式時 |
| signup | - | signup_with_affiliate_code | Code 欄位有值時, 參數帶入 Code 值回傳 |
| signup | - | signup_without_affiliate_code | Code 欄位無值時|
| signup_verification | Back | giveup_verification | - |
| signup_verification | Resend | signup_code_resend | - |
| signup_verification | Verify | signup_code_verify | - |
| signup_verification | - | signup_code_verify_failed | 驗證碼錯誤 |
| license | - | - | - |
| signup_success | Continue | signup_success | - |
| news | livechat icon | livechat_at_news | - |
| news | promotion icon | promotion_at_news | - |
| news | signup icon | signup_at_news | - |
| news | deposit icon | deposit_at_news | - |
| news_detail_{id} | - | - | - |
| livechat | - | - | - |
| promotion | - | - | - |
| promotion_detail_{id} | - | - | - |
| bet_fun | livechat icon | livechat_at_bet_fun | - |
| bet_fun | statistic icon | statistic_at_bet_fun | - |
| bet_fun | signup icon | signup_at_bet_fun | - |
| bet_fun | deposit icon | deposit_at_bet_fun | - |
| bet_fun_detail_{id} | livechat icon | livechat_at_bet_fun_detail_{id} | - |
| bet_fun_detail_{id} | statistic icon | statistic_at_bet_fun_detail_{id} | - |
| bet_fun_detail_{id} | gold icon | livechat_at_bet_fun_detail_{id}_bet_gold | - |
| bet_fun_detail_{id} | silver icon | livechat_at_bet_fun_detail_{id}_bet_silver | - |
| bet_fun_detail_{id}_confirm | x icon | bet_fun_detail_{id}_confirm_cancel | - |
| bet_fun_detail_{id}_confirm | +20 | bet_20| - |
| bet_fun_detail_{id}_confirm | +50 | bet_50| - |
| bet_fun_detail_{id}_confirm | +100 | bet_100| - |
| bet_fun_detail_{id}_confirm | +200 | bet_200| - |
| bet_fun_detail_{id}_confirm | +500 | bet_500| - |
| bet_fun_detail_{id}_confirm | - | bet_fun_success | 下注成功時 |
| bet_fun_detail_{id}_confirm | - | bet_fun_failed | 餘額不足時 |
| bet_fun_detail_{id}_confirm | Deposit | bet_fun_detail_confirm_deposit | - |
| bet_real | livechat icon | livechat_at_bet_real | - |
| bet_real | statistic icon | statistic_at_bet_real | - |
| bet_real | - | 3rd_party_bet_failed | 遊戲 Loading 失敗時 |
| game_data | - | - | - |
| sidebar | Deposit | depost_at_sidebar | - |
| sidebar | Withdraw | withdraw_at_sidebar | - |
| sidebar | Promotion | promotion_at_sidebar | - |
| sidebar | Store | store_at_sidebar | - |
| profile | Deposit | depost_at_profile | - |
| profile | Withdraw | withdraw_at_profile | - |
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||
|||||

