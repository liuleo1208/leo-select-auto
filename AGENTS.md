# 車輛照片上架 SOP / AGENTS.md
每次新對話先讀本檔。使用者要求直接處理，不要要求重傳已有照片。
1. 讀取 main 分支與 cars.json，確認車款及現有圖片，保留其他車輛。
2. 從目前對話附件或 Library 找原始照片，確認檔案可讀。以 Pillow 轉 WebP，優先保留高解析度；若工具傳輸受限，先測小圖。不可使用 AI 生成圖替代。
3. 取得實際圖片 bytes 的 Base64 字串，並計算 Git blob SHA1 (blob + 空格 + byte length + NUL + bytes)。不要把本機路徑或 opaque image pointer 當 Base64。若需手動跨工具傳遞，必須逐字完整傳遞，不能猜測或補寫。
4. GitHub create_blob，encoding=base64，content=實際 Base64。核對返回 SHA 與本機計算值；不一致則停止。可建立未發布的測試 commit，再 fetch_file encoding=base64 檢查。注意二進位讀回介面可能有轉碼問題，不能僅以成功回應判定圖片有效。
5. create_tree 使用最新 main tree，加入 images/車款-序號.webp 與更新後 cars.json；create_commit 使用最新 main parent；update_ref 不強制覆蓋。多圖盡量同批提交。
6. 重新讀 cars.json，確認圖片路徑、檔案及網站部署，實際確認圖片能顯示才稱完整成功。若無法確認，明確回報。
已知失敗：本機路徑直接傳 create_blob 產生錯誤 bytes；files image pointer 非真圖；Canva 縮圖 URL 有期限；GitHub fetch_blob 對二進位可能拒絕。
2026-12-07 RAV4 已提交 images/rav4.webp 與 cars.json，但原始圖片雜湊比對及實際網站顯示未有可靠驗證紀錄，須補驗。高清及批次傳輸尚未確認。
網站：https://liuleo1208.github.io/leo-select-auto/
