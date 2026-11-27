# 完整 Mermaid ER 配色與欄位背景高光範例

[返回主技能](../SKILL.md)。

## 範圍與來源

這是樣式與完整欄位示範，不對應任何真實專案或業務功能。
兩表一線只是最小樣式示例，不是每張圖的規模上限。
實際功能應將使用者指定來源中的所有相關真實 TABLE、VIEW 與連線整合在一張圖，可以連續串接、多路分支、匯合及交叉連接。
同一張表可同時連接多張表，不因表數、關聯數、流程階段或不同配色而拆圖。
兩個物件均為教學用虛構定義，只示範排版、連線與強調樣式。
關係線用分類編號作邏輯對照，示意一筆項目對應零或一筆分類、一筆分類對應零至多筆項目。
此處不宣稱實際資料庫已建立 FK、所有資料都有對應分類或已驗證基數。
正式功能文件必須另依來源證據決定基數。

- `demo_db.category【分類】`：4 欄，全部為教學用虛構定義。
- `demo_db.item【項目】`：6 欄，全部為教學用虛構定義。

範例名稱不是實際資料庫名稱，不提供任何真實主機、IP、連接埠、連線字串或內部檔案連結。
示意來源位置使用 `Document/drawio/<伺服器代稱>/<資料庫代稱>/Tables/<物件代稱>.drawio`，此為路徑格式而非可點擊檔案。
本範例的虛構物件不得直接帶入使用者實際功能文件。

## 表卡三欄順序

1. 左欄顯示 PK 等原始鍵標記，沒有鍵時留白。
2. 中欄顯示資料庫真實欄位名稱，保持原拼字與欄位順序。
3. 右欄顯示原中文註解。

Mermaid 原生屬性列要求填入 type，而 PK／FK／UK 是不分大小寫的保留字，不能直接放到 type 位置。
本範例以合法 token `_` 保留左欄，再用 CSS 將佔位文字字級設為零，並在真實主鍵列的左欄使用偽元素顯示 PK。
`_` 是排版佔位，不是資料庫型別、欄位或鍵。
無鍵列的左欄保持空白，中文註解仍放在原生 comment，真實欄位名稱保持不變。
這項三欄排版依賴 htmlLabels 與 themeCSS，閱讀器忽略設定時可能顯示佔位符而沒有 PK。
本範例的型別與鍵由教學定義指定，實際任務仍以使用者提供的 drawio 為準，不能將程式邏輯對照自行標成 FK。

## 可直接參照的 Mermaid 原始碼

整段設定與圖必須一起複製。
JSON 格式的前置設定也是有效 YAML，放在 mermaid code fence 裡，不能放在 Markdown 文件的外層 frontmatter。
下圖將 R01 兩端 category_id 所在整列及中間關聯文字框都填成黃底黑字，其他資料列固定白底黑字，表頭固定灰底黑字。
深色閱讀器外框不應改變卡片內部配色。
TABLE 與 VIEW 的完整表頭名稱僅使用斜體，不加底線，font-weight 為 400，表頭底色維持原樣。

```mermaid
---
{
  "config": {
    "theme": "base",
    "look": "classic",
    "htmlLabels": true,
    "themeVariables": {
      "fontFamily": "Arial, sans-serif",
      "primaryColor": "#E4E4E4",
      "primaryTextColor": "#111111",
      "primaryBorderColor": "#666666",
      "lineColor": "#767676",
      "textColor": "#111111",
      "mainBkg": "#FFFFFF",
      "nodeBorder": "#666666",
      "attributeBackgroundColorOdd": "#FFFFFF",
      "attributeBackgroundColorEven": "#FFFFFF",
      "labelBackground": "#FFFFFF"
    },
    "themeCSS": ".node .outer-path path:first-child { fill: #E4E4E4 !important; }\n.node .row-rect-odd path:first-child, .node .row-rect-even path:first-child { fill: #FFFFFF !important; }\n.node .label, .node .label * { color: #111111 !important; fill: #111111 !important; }\n.node path[fill=\"none\"] { stroke: #666666 !important; }\n.relationshipLine { stroke: #767676 !important; }\n.edgeLabel, .edgeLabel * { color: #000000 !important; fill: #000000 !important; background-color: #FFD600 !important; }\ng[id*=\"entity-CATEGORY-\"] g:nth-child(1 of .row-rect-odd, .row-rect-even) path:first-child { fill: #FFD600 !important; }\ng[id*=\"entity-CATEGORY-\"] .attribute-type:nth-child(1 of .attribute-type), g[id*=\"entity-CATEGORY-\"] .attribute-type:nth-child(1 of .attribute-type) * { color: #000000 !important; fill: #000000 !important; }\ng[id*=\"entity-CATEGORY-\"] .attribute-name:nth-child(1 of .attribute-name), g[id*=\"entity-CATEGORY-\"] .attribute-name:nth-child(1 of .attribute-name) * { color: #000000 !important; fill: #000000 !important; }\ng[id*=\"entity-CATEGORY-\"] .attribute-keys:nth-child(1 of .attribute-keys), g[id*=\"entity-CATEGORY-\"] .attribute-keys:nth-child(1 of .attribute-keys) * { color: #000000 !important; fill: #000000 !important; }\ng[id*=\"entity-CATEGORY-\"] .attribute-comment:nth-child(1 of .attribute-comment), g[id*=\"entity-CATEGORY-\"] .attribute-comment:nth-child(1 of .attribute-comment) * { color: #000000 !important; fill: #000000 !important; }\ng[id*=\"entity-ITEM-\"] g:nth-child(6 of .row-rect-odd, .row-rect-even) path:first-child { fill: #FFD600 !important; }\ng[id*=\"entity-ITEM-\"] .attribute-type:nth-child(6 of .attribute-type), g[id*=\"entity-ITEM-\"] .attribute-type:nth-child(6 of .attribute-type) * { color: #000000 !important; fill: #000000 !important; }\ng[id*=\"entity-ITEM-\"] .attribute-name:nth-child(6 of .attribute-name), g[id*=\"entity-ITEM-\"] .attribute-name:nth-child(6 of .attribute-name) * { color: #000000 !important; fill: #000000 !important; }\ng[id*=\"entity-ITEM-\"] .attribute-keys:nth-child(6 of .attribute-keys), g[id*=\"entity-ITEM-\"] .attribute-keys:nth-child(6 of .attribute-keys) * { color: #000000 !important; fill: #000000 !important; }\ng[id*=\"entity-ITEM-\"] .attribute-comment:nth-child(6 of .attribute-comment), g[id*=\"entity-ITEM-\"] .attribute-comment:nth-child(6 of .attribute-comment) * { color: #000000 !important; fill: #000000 !important; }\n\n.node .attribute-type .nodeLabel p { font-size: 0 !important; }\ng[id*=\"entity-CATEGORY-\"] .attribute-type:nth-child(1 of .attribute-type) .nodeLabel p::after, g[id*=\"entity-ITEM-\"] .attribute-type:nth-child(1 of .attribute-type) .nodeLabel p::after { content: 'PK'; font-size: 16px; color: #000000; }\n\ng[id*=\"entity-ITEM-\"] .attribute-name:nth-child(3 of .attribute-name), g[id*=\"entity-ITEM-\"] .attribute-name:nth-child(3 of .attribute-name) *, g[id*=\"entity-ITEM-\"] .attribute-comment:nth-child(3 of .attribute-comment), g[id*=\"entity-ITEM-\"] .attribute-comment:nth-child(3 of .attribute-comment) * { font-weight: 400 !important; font-style: normal !important; text-decoration: underline !important; }\n\n.edgeLabel rect, .edgeLabel .label rect, .relationshipLabelBox rect, rect.relationshipLabelBox, rect.labelBkg { fill: #FFD600 !important; opacity: 1 !important; }\n.edgeLabel .label, .edgeLabel .label *, .edgeLabel p, .edgeLabel span { color: #000000 !important; background-color: #FFD600 !important; }\n\n.relationshipLine, .edgePath .path, .flowchart-link { stroke-width: 3px !important; }\nmarker path, marker circle, marker line, marker polyline, marker polygon { stroke-width: 1.5px !important; }\n\n.relationshipLine, .edgePath .path, .flowchart-link { stroke: #767676 !important; }\nmarker, marker path, marker circle, marker line, marker polyline, marker polygon { stroke: #767676 !important; }\nmarker[id*=\"pointEnd\"] path, marker[id*=\"pointStart\"] path { fill: #767676 !important; }\n\nmarker.onlyOne path, marker.zeroOrOne path, marker.zeroOrOne circle, marker.oneOrMore path, marker.zeroOrMore path, marker.zeroOrMore circle { transform: scale(0.2); }\nmarker[id$=\"onlyOneStart\"] path, marker[id$=\"onlyOneStart\"] circle { transform-box: view-box; transform-origin: 0px 9px; }\nmarker[id$=\"onlyOneEnd\"] path, marker[id$=\"onlyOneEnd\"] circle { transform-box: view-box; transform-origin: 18px 9px; }\nmarker[id$=\"zeroOrOneStart\"] path, marker[id$=\"zeroOrOneStart\"] circle { transform-box: view-box; transform-origin: 0px 9px; }\nmarker[id$=\"zeroOrOneEnd\"] path, marker[id$=\"zeroOrOneEnd\"] circle { transform-box: view-box; transform-origin: 30px 9px; }\nmarker[id$=\"oneOrMoreStart\"] path, marker[id$=\"oneOrMoreStart\"] circle { transform-box: view-box; transform-origin: 18px 18px; }\nmarker[id$=\"oneOrMoreEnd\"] path, marker[id$=\"oneOrMoreEnd\"] circle { transform-box: view-box; transform-origin: 27px 18px; }\nmarker[id$=\"zeroOrMoreStart\"] path, marker[id$=\"zeroOrMoreStart\"] circle { transform-box: view-box; transform-origin: 18px 18px; }\nmarker[id$=\"zeroOrMoreEnd\"] path, marker[id$=\"zeroOrMoreEnd\"] circle { transform-box: view-box; transform-origin: 39px 18px; }\n\ng[id*=\"entity-CATEGORY\"] .attribute-type:nth-child(1 of .attribute-type), g[id*=\"entity-CATEGORY\"] .attribute-type:nth-child(1 of .attribute-type) *, g[id*=\"entity-CATEGORY\"] .attribute-name:nth-child(1 of .attribute-name), g[id*=\"entity-CATEGORY\"] .attribute-name:nth-child(1 of .attribute-name) *, g[id*=\"entity-CATEGORY\"] .attribute-keys:nth-child(1 of .attribute-keys), g[id*=\"entity-CATEGORY\"] .attribute-keys:nth-child(1 of .attribute-keys) *, g[id*=\"entity-CATEGORY\"] .attribute-comment:nth-child(1 of .attribute-comment), g[id*=\"entity-CATEGORY\"] .attribute-comment:nth-child(1 of .attribute-comment) * { font-weight: 700 !important; font-style: normal !important; text-decoration: none !important; }\n\ng[id*=\"entity-ITEM\"] .attribute-type:nth-child(6 of .attribute-type), g[id*=\"entity-ITEM\"] .attribute-type:nth-child(6 of .attribute-type) *, g[id*=\"entity-ITEM\"] .attribute-name:nth-child(6 of .attribute-name), g[id*=\"entity-ITEM\"] .attribute-name:nth-child(6 of .attribute-name) *, g[id*=\"entity-ITEM\"] .attribute-keys:nth-child(6 of .attribute-keys), g[id*=\"entity-ITEM\"] .attribute-keys:nth-child(6 of .attribute-keys) *, g[id*=\"entity-ITEM\"] .attribute-comment:nth-child(6 of .attribute-comment), g[id*=\"entity-ITEM\"] .attribute-comment:nth-child(6 of .attribute-comment) * { font-weight: 700 !important; font-style: normal !important; text-decoration: none !important; }\n\n.edgeLabel, .edgeLabel * { font-weight: 700 !important; font-style: normal !important; text-decoration: none !important; }\n\n.node .label.name, .node .label.name * { font-style: italic !important; text-decoration: none !important; font-weight: 400 !important; }\n"
  }
}
---
erDiagram
    direction LR
    CATEGORY["demo_db.category【分類】"] {
        _ category_id "分類編號"
        _ category_name "分類名稱"
        _ created_at "建立時間"
        _ updated_at "更新時間"
    }
    ITEM["demo_db.item【項目】"] {
        _ item_id "項目編號"
        _ item_name "項目名稱"
        _ status "項目狀態"
        _ group_code "群組代碼"
        _ group_name "群組名稱"
        _ category_id "分類編號（對應分類主表）"
    }
    CATEGORY |o--o{ ITEM : "R01｜CATEGORY.category_id = ITEM.category_id（邏輯對照示意）"
```

## 高光對照與圖例

| 物件 | 欄位 | 完整列序號 | 背景 | 文字 |
| --- | --- | --- | --- | --- |
| 分類 CATEGORY | category_id | 1 | #FFD600 | #000000 |
| 項目 ITEM | category_id | 6 | #FFD600 | #000000 |

高光固定採亮黃背景 #FFD600 與黑色文字 #000000，文字對背景的對比約為 14.9:1。
高光覆蓋鍵、真實欄位名稱與中文註解所在的整列，沒有 emoji 或文字前綴。
主連線使用 3px 粗實線，端點輪廓改為 1.5px，ER 端點圖形縮放至 20%。
連線與端點統一使用中灰色 #767676，閱讀方向為 LR。
所有系列及深淺閱讀模式均使用同一連線色，空心端點保留空心。
中間標籤使用與兩端欄位相同的 #FFD600 背景及 #000000 文字。
R01 兩端高光欄位的鍵標記、名稱、中文註解及中間標籤同時使用粗體，font-weight 為 700。

## 多系列高光的優先順序

依主技能的「關聯系列配色與標籤」分配系列，所有文字使用黑色 #000000。

| 順位 | 背景色 | 色碼 | 輪用系列 |
| --- | --- | --- | --- |
| 1 | 亮黃 | #FFD600 | R01、R07、R13 |
| 2 | 天藍 | #66CCFF | R02、R08、R14 |
| 3 | 粉紅 | #FF99CC | R03、R09、R15 |
| 4 | 淺綠 | #99E699 | R04、R10、R16 |
| 5 | 橘 | #FFB366 | R05、R11、R17 |
| 6 | 淡紫 | #C4A3FF | R06、R12、R18 |

本範例只有 R01，因此沿用亮黃背景。
新增第二個有證據的關聯系列時，其兩端欄位與中間標籤一併使用天藍背景，第三個系列使用粉紅背景。
多系列時須依各個節點、列序號及關聯標籤分別產生 CSS selector，不能把本範例單系列的全域黃色 edgeLabel 規則直接套用至所有標籤。
同一主圖依序使用系列色碼，用完六色重新從亮黃開始，系列編號持續增加。
共用同一欄位的多條關聯合併為同一視覺配色群組，沿用最早分配的色碼，各關係仍保留原有語意與基數。
文字條件專用欄位僅使用底線，維持正常字型、正常字重及原底色。

## 文字敘述欄位的底線範例

本圖的 category_id 參與關聯線，因此兩端保持整列黃底黑字。
若以 <u>demo_db.item.status</u> 作為狀態篩選條件，這是文字敘述用途，沒有新增跨表關聯線。
圖內第 3 列的 status 與項目狀態僅使用底線，font-style 為 normal，font-weight 為 400，整列保留白底，沒有背景高光。
此示例由 themeCSS 的 font-style: normal、text-decoration: underline、font-weight: 400 實作，原欄位識別字保持不變。
其他文字敘述涉及的欄位依同樣規則處理。

## 樣式套用與修改規則

### 應做事項

1. 明確設定 attributeBackgroundColorOdd 與 attributeBackgroundColorEven，並一併指定文字顏色。
2. 本範例的 themeCSS 針對 Mermaid 11.14.0、classic renderer 產生的 SVG 結構。
3. 使用 entity-CATEGORY- 與 entity-ITEM- 作節點識別片段，避開每次渲染會改變的圖 ID 前綴與尾碼。
4. 背景 selector 使用 nth-child(k of .row-rect-odd, .row-rect-even) 選擇第 k 筆屬性列。
5. 文字 selector 分別選擇第 k 個 attribute-type（鍵）、attribute-name（真實欄位名稱）與 attribute-comment（中文註解）。
6. 增刪欄位、改別名或換 Mermaid 版本後，重新計算欄位序號，並同步更新背景與文字的 selector。
7. 若原卡有粉紅 VIEW，另外依其節點 ID 指定粉紅表頭與內容底色，再為參與映射的列與中間標籤指定該系列背景色與黑字。
8. 閱讀器若忽略 themeCSS 或不支援 CSS nth-child(of selector)，明確回報此閱讀器未實現背景高光。
9. 本技能僅提供 Mermaid 文件與樣式範例。

### 禁止事項

10. 不要求執行驗證腳本、測試、預覽產生或檢查報告。
11. 不以整卡上色、僅改文字色或加符號代替整列背景高光。
12. 不將此範例的基數、欄位序號或節點 ID 直接套用到其他功能。
13. 不只修改主題變數就宣稱特定欄位高光成功。
14. 不把 SVG／PNG 預覽當作可編輯 Mermaid 原始碼的替代品。

## 本次修正的失效原因

Mermaid 11.14.0 會移除前置設定中含有大於或小於符號的字串值。
因此 themeCSS 使用 CSS 子代組合符時，可能整段被移除，語法解析仍成功卻沒有高光。
本範例採後代選擇器，保留 strict 安全設定。
欄位奇數列與偶數列的底色均明確指定為白色，避免部分列透明、遇深色頁面變成黑底黑字。
此結果僅涵蓋上述版本及 renderer，不代表 Codex 或其他閱讀器一定採用相同版本與設定。

官方參考：[Mermaid 主題設定](https://mermaid.js.org/config/theming.html)、[ER 語法](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)。
