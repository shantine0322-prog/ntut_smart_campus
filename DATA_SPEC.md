# 資料介接規格（新訂格式，不是 V7 原始欄位）
results.json 根物件：source（版本、檔名、研究日期）、method（模型假設及限制）、scenarios（陣列）。
每個 scenario：id（唯一字串）、label（方案名稱）、weights（可省略；依序效率、壅塞、公平性，三個非負數總和1，僅在實際目標一致時填）、metrics（陣列）、frames（陣列）。
每個 metric：label、unit（字串）、before、after（有限數值）。差異由網頁計算 after-before，正負不自動解讀為好壞。缺失指標省略，並在 method 說明。建議另記來源檔、欄位、分母、聚合方式供審核。
每個 frame：day（例如週一）、time（HH:MM）、before、after（assets/ 下的 PNG/JPG/WebP 相對路徑）、note（色階、單位、情境說明）。無圖可省略路徑。每個方案、星期、時段組合唯一。
不得公開學生個人課表、姓名、學號或可識別軌跡。使用聚合資料。
