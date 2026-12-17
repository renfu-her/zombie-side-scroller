# 活屍橫向大冒險

[English README](README.md)

一款 16:9、像超級瑪利歐一樣跳來跳去的橫向捲軸像素遊戲：人類倖存者
跑、跳、蹲下、滾動，闖過 5 個活屍關卡，使用
[pixelcore](https://github.com/xikhar/pixelcore) skill 建立。

直接在瀏覽器玩：https://renfu-her.github.io/zombie-side-scroller/

目前版本：**v0.1.0**（2026-12-17）

姊妹作，各自一個 repo 互相連結：
[Taiwan Night Market Snacks](https://github.com/renfu-her/taiwan-night-market-snacks)、
[Taiwan Night Market FPS](https://github.com/renfu-her/taiwan-night-market-fps)、
[Taipei 101 Pixel City](https://github.com/renfu-her/taipei-101-pixel-city)。

## DEMO 畫面

![主選單](screenshots/demo-menu.jpg)

![遊玩畫面](screenshots/demo-gameplay.jpg)

瀏覽器截圖：主選單，以及第 1 關遊玩畫面。

## 玩法

- 跑、跳、蹲下、滾動（滾過低矮通道、閃避），像瑪利歐一樣踩活屍頭。
- **單向浮空平台**：從下方可以直接經過、跳起穿過去、落下站在上面，
  按蹲下＋跳往下穿回來。
- **地形每次隨機產生**：平台、箱子、坑洞、武器、醫療包、活屍位置
  每局都不同，保證可以通過。BOSS 區地形每關不同、每次也隨機變化。
- 背景顏色收斂：每關 2–3 種低飽和主色調，角色、活屍、武器和 HUD
  保持清楚。
- 殭屍和 BOSS 被打倒會倒下化成煙霧消失，不留屍體。掉落的醫療包和
  彈藥會留下來。
- **可以補血**：醫療包（+1♥）每關都有、BOSS 戰前必有一個、打倒
  活屍會掉落。滿血吃到給分數。

## 武器

- **武器 Auto 預設開啟**，可以在主選單或暫停選單關閉（1P/2P 各自
  設定）。Auto 會自動攻擊射程內最近的敵人，不會幫你移動跳躍；關閉
  改手動攻擊。
- 初始武器是**刀子，永遠不損壞**（無限次近戰揮砍）。
- 進階武器拾取進背包可以切換，**全部都有上限**：手槍 24、散彈槍
  12、衝鋒槍 60、步槍 16、十字弓 14、火焰噴射器 80、手榴彈 6、
  電鋸 50。用完自動切回刀子。

## 5 關、5 隻 BOSS

1. **廢棄醫院** — 巨型護士活屍（丟針筒、衝撞）
2. **地下鐵月台** — 列車長活屍（召喚小活屍、衝刺）
3. **廢棄學校** — 校長活屍（丟書本、跳躍震地）
4. **午夜商場** — 屠夫活屍（揮大刀、旋轉）
5. **地下實驗室** — 活屍王（毒液彈幕、召喚、狂暴）

每一關背景音樂都不一樣（醫院陰森鋼琴、地下鐵電子、學校懷舊、商場
霓虹、實驗室合成器，BOSS 戰加快）。**背景音樂和角色聲音是兩個獨立
開關**，預設都開啟，主選單和暫停選單都能分別開關。

打贏最後 BOSS，**Congratulations!** 從畫面中間彈出，接著 **Winner**
大字和製作人員列表，有總分、再玩一次和回主選單按鈕。

## 操作

| 動作 | 1P | 2P |
| --- | --- | --- |
| 移動 | A / D | ← / → |
| 跳 | W | ↑ |
| 蹲下／滾動 | S | ↓ |
| 攻擊（手動） | F | L |
| 切換武器 | Q | . |
| 暫停 | 空白鍵／Esc | 空白鍵／Esc |

1P/2P 不同顏色、有 1P/2P 標籤，各自武器背包和 Auto 設定。畫面約佔
瀏覽器寬度 80%、16:9 置中，手機等比例縮小加觸控按鈕。

## 如何執行

直接用瀏覽器打開 `index.html`，或啟動本機伺服器：

```bash
python3 -m http.server 8000
# 然後打開 http://localhost:8000/
```

或直接玩線上版：
https://renfu-her.github.io/zombie-side-scroller/

## 更新紀錄

- **2026-12-17 — v0.1.0**：第一版。16:9 橫向捲軸，跑跳蹲滾加踩踏，
  武器 Auto 預設開啟可關閉，初始刀子不損壞，8 種進階武器都有上限，
  醫療包補血，5 關 5 隻不同 BOSS、每關不同背景音樂，音樂和角色
  聲音分開開關，1P/2P，Congratulations! / Winner 結尾。發布前同日
  依試玩修正：畫面精細化 1920×1080、殭屍和 BOSS 被打倒化煙消失
  不留屍體、浮空平台單向可從下方經過、背景低飽和少色調、地形
  每次隨機產生、BOSS 區地形每關不同且隨機變化。

## 如何建立

Ren 一項一項指定：活屍加人類、橫向 16:9、像超級瑪利歐一樣跳、
武器 Auto 可以關閉、初始刀子不損壞、進階武器有上限、5 關每關不同
BOSS、最後 Winner 加恭喜英文、跑跳蹲下滾動、1P/2P、背景音樂和
角色聲音分開處理。之後同日依試玩追加：可以補血、每一關背景音樂
都不一樣、畫面更精細、殭屍被打倒就消失、紅框平台從下方可以經過、
背景顏色不要太多、地形隨機產生、BOSS 地形也不同。遊戲是單一 HTML
檔，純 Canvas 2D，音樂音效 Web Audio 合成，依照
[pixelcore](https://github.com/xikhar/pixelcore) skill 建立。

驗證方式：瀏覽器主選單和遊玩畫面截圖，以及程式邏輯測試：跑跳蹲滾、
刀子不損壞、武器上限和用完切回刀子、Auto 開關、補血和上限、BOSS
前必有醫療包、5 隻 BOSS 和過關流程、Congratulations/Winner/製作
人員結尾、2P 操作、暫停、音樂和聲音分開開關、5 關音樂主題不同、
殭屍和 BOSS 打倒消失移除、單向平台下方經過／跳穿站上／往下穿，
以及 150 組隨機地形種子（5 關 × 30）檢查可通過、BOSS 區地形變化。
操作手感、觸控手感和音效聽感未實測。

## 製作人員

- Game Design / Director — Ren
- Programming / Pixel Art / Music — 阿晶 (Muse)
- Engine / Skill — [pixelcore](https://github.com/xikhar/pixelcore)
