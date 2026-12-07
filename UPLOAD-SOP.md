# 車輛上架 SOP（LEO SELECT AUTO）

網站：https://liuleo1208.github.io/leo-select-auto/
Repo: liuleo1208/leo-select-auto；main；cars.json；images/。

新對話先讀本文件及最新 cars.json，不要重建網站。使用者希望由助理直接處理，不要求手動上傳或重傳已可取得的照片。

1. 確認附件真實檔案路徑及格式；必要時從 Library 找回原檔。
2. 使用 Pillow 轉 WebP，保留原始車輛內容。優先高清，必要時縮小測試。取得真正的 Base64 字串及 Git blob SHA-1（sha1(b'blob '+str(len(data)).encode()+b'\0'+data)）。
3. GitHub create_blob(content=真正的 Base64, encoding=base64)。不得把本機路徑、圖片指標或 Canva 限時網址當成圖片編碼。核對回傳 SHA 與本地計算結果；不一致不得發布。
4. 讀取最新 main branch commit SHA 及 tree SHA，讀取 cars.json。create_tree 使用 base_tree_sha，加入圖片 blob 與更新後 cars.json，保留其他車輛。create_commit 指向新 tree，parent_sha 為最新 main。update_ref 使用 expected_sha，不強制覆寫。
5. 重新讀取 cars.json 確認圖片路徑，驗證實際圖片及 Pages 部署。未驗證不得宣稱成功。批次圖片可先建立多個 blob，再一次提交。

已知失敗：傳入 /mnt/data/... 路徑給 create_blob 會被誤解碼；files image pointer 不是真實 Base64；Canva 縮圖 URL 有期限；fetch_blob 對二進位資料可能報 UTF-8 錯誤。可使用未發布 commit 的 fetch_file encoding=base64 驗證，但仍需核對原始 SHA。

2026-12-07：RAV4 images/rav4.webp 已寫入 main 並更新 cars.json，實際圖片完整性及 Pages 顯示仍需獨立驗證；高清與批次傳輸仍待改善。不要把先前低解析度測試當作已驗證的高清流程。
