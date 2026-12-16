<h1 align="center"><a href="https://zhaoyu-portfolio-epu.pages.dev/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./art/greeting.svg"><img src="./art/wave.svg" width="544" alt="Hi there, I'm Zhaoyu 👋"></picture></a></h1>

<p>
  <a href="https://zhaoyu-portfolio-epu.pages.dev/"><img src="./art/portfolio.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;<strong>作品集</strong></a>&nbsp;&nbsp;
  <a href="mailto:mdfkyu063@gmail.com" title="mdfkyu063@gmail.com"><img src="./art/mail.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;<strong>寄信</strong></a>&nbsp;&nbsp;
  <a href="#games"><img src="./art/play.svg" width="28" height="28" align="absmiddle" alt="">&nbsp;<strong>遊戲</strong></a>
</p>

我是凃炤宇，做過 Modbus 設備通訊和圖控整合。這兩款網頁遊戲是我和 AI 一起做的。

I'm Zhaoyu, a communications software engineer in Taiwan, with experience in Modbus device communication and HMI/SCADA integration. I built these browser games with AI.

<a id="games"></a>

# <img src="./art/joystick.svg" width="32" height="32" align="absmiddle" alt=""> <samp>遊戲作品</samp>

## <img src="./art/robot.png" width="32" height="32" align="absmiddle" alt=""> 零號防線

`Vue` `TypeScript` `Canvas` `Web Audio`

維修機器人會自動開火。你負責閃彈幕、挑技能，用一條命闖過十關。

<a href="https://zhaoyu-portfolio-epu.pages.dev/survival/"><img src="./art/try.svg" align="absmiddle" width="62" height="30" alt="試玩" title="試玩《零號防線》"></a> <a href="https://github.com/DAGAGA82D/zero-line-defense"><img src="./art/source.svg" align="absmiddle" width="80" height="30" alt="原始碼" title="查看《零號防線》原始碼"></a> <a href="https://github.com/DAGAGA82D/zero-line-defense/releases/tag/v1.0.0"><img src="./art/release-v1.0.0.svg" align="absmiddle" width="84" height="30" alt="《零號防線》正式版 v1.0.0" title="查看《零號防線》v1.0.0 發布說明與下載原始碼"></a>

<a href="https://zhaoyu-portfolio-epu.pages.dev/survival/" title="試玩《零號防線》"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./art/zero-line.png"><img src="./art/zero-line.gif" width="800" alt="零號防線實機畫面，鐵壁在冷卻站閃避首領的扇形彈幕和地板放電"></picture></a>

## <img src="./art/lantern.png" width="32" height="32" align="absmiddle" alt=""> 霧隱｜返山

`Three.js` `WebGL` `Web Audio`

姊姊失蹤十二年後，寄來一封約你在朱橋見面的信。戴上耳機，留意身後的腳步聲。

<a href="https://surp.mdfkyu063.workers.dev/"><img src="./art/try.svg" align="absmiddle" width="62" height="30" alt="試玩" title="試玩《霧隱｜返山》"></a> <a href="https://github.com/DAGAGA82D/fog-return"><img src="./art/source.svg" align="absmiddle" width="80" height="30" alt="原始碼" title="查看《霧隱｜返山》原始碼"></a> <a href="https://github.com/DAGAGA82D/fog-return/releases/tag/v1.0.0"><img src="./art/release-v1.0.0.svg" align="absmiddle" width="84" height="30" alt="《霧隱｜返山》正式版 v1.0.0" title="查看《霧隱｜返山》v1.0.0 發布說明與下載原始碼"></a>

<a href="https://surp.mdfkyu063.workers.dev/" title="試玩《霧隱｜返山》"><picture><source media="(prefers-reduced-motion: reduce)" srcset="./art/fog-return.jpg"><img src="./art/fog-return.gif" width="800" alt="霧隱｜返山實機畫面，沿著石燈籠照亮的山路穿過鳥居"></picture></a>

<img align="right" src="./art/desk.svg" width="26%" alt="戴著耳機寫遊戲的像素機器人">

# <img src="./art/notes.svg" width="32" height="32" align="absmiddle" alt=""> <samp>開發筆記</samp>

- [選卡後的 0.68 秒，怎麼接回原本的走位？](https://github.com/DAGAGA82D/zero-line-defense/blob/main/docs/technical.md#topic-3)
- [用隨機種子重建走過的地圖](https://github.com/DAGAGA82D/zero-line-defense/blob/main/docs/technical.md#topic-5)
- [讓女鬼循聲追人，繞開山路上的障礙](https://github.com/DAGAGA82D/fog-return/blob/main/docs/technical.md#topic-5)
- [朱橋下的倒影需要每幀重畫嗎？](https://github.com/DAGAGA82D/fog-return/blob/main/docs/technical.md#topic-10)

# <img src="./art/terminal.svg" width="32" height="32" align="absmiddle" alt=""> <samp>技術實作</samp>

<details>
<summary><strong>零號防線</strong>　選卡、敵人追蹤與地圖快取</summary>

- **Vue 選卡介面**　升級時暫停戰鬥，玩家可以點選卡片或按數字鍵。選完後，畫面先定格 0.16 秒，再用 0.52 秒逐漸恢復正常速度，讓玩家有時間接著閃避。
- **TypeScript 敵人追蹤與碰撞判定**　我用敵人和目標的相對位置算出追蹤方向，再用移速乘上兩幀之間的時間，決定敵人要走多遠。當敵人和機器人的中心距離小於雙方碰撞半徑的總和，就會造成接觸傷害。
- **Canvas 戰場繪製**　我用 `requestAnimationFrame` 配合瀏覽器更新畫面。每幀先計算角色移動和攻擊結果，再畫出地形、敵人與彈幕。敵人蓄力時，地面會先標出攻擊範圍，讓玩家有時間閃避。
- **隨機地圖**　我把地圖切成區塊，用每關的隨機種子和區塊座標決定掩體與補給的位置。玩家走遠再折返，掩體仍在原處。已拾取的補給會另外記錄，避免同一箱重複出現。
- **底圖快取**　我用 `Map` 保留最近使用的 16 塊底圖，讓畫面更新時能直接沿用畫好的地板紋理。快取滿了，就先移除最久沒用的那一塊。

[產品設計手冊](https://github.com/DAGAGA82D/zero-line-defense/blob/main/docs/product.md) · [技術設計手冊](https://github.com/DAGAGA82D/zero-line-defense/blob/main/docs/technical.md)

</details>

<details>
<summary><strong>霧隱｜返山</strong>　場景、循聲追蹤與空間音效</summary>

- **Three.js 山林場景**　我用 `InstancedMesh` 批次繪製重複出現的樹木和石塊，讓它們共用模型，再分別調整位置、大小和朝向。遠處的物件改用較簡單的模型，減少繪圖負擔。
- **水面倒影**　我把第二台攝影機放在主視角相對於水面的鏡射位置，將拍到的橋和樹林繪製成貼圖，映在溪面上。視角變化很小時會短暫沿用上一張貼圖，快速轉頭時則立即更新。
- **循聲追蹤**　玩家奔跑時，腳步聲能傳到走路時的 3 倍遠。女鬼聽到聲音就會記下位置，即使看不到玩家，也會前往聲音傳來的地方搜索。
- **障礙物繞行**　女鬼會先判斷能不能直線走到目標。遇到障礙物時，才用廣度優先搜尋（BFS）在附近的格子裡找繞路的轉折點，避免每幀重新規劃路線。
- **Web Audio 空間音效**　我用 `PannerNode` 模擬女鬼的腳步聲和耳語從哪裡傳來。玩家轉頭時，聲音的左右方位會跟著改變，戴上耳機就能循聲辨認她的位置。

[產品設計手冊](https://github.com/DAGAGA82D/fog-return/blob/main/docs/product.md) · [技術設計手冊](https://github.com/DAGAGA82D/fog-return/blob/main/docs/technical.md)（含劇透）

</details>

# <img src="./art/toolbox.svg" width="32" height="32" align="absmiddle" alt=""> <samp>語言與工具</samp>

**程式語言**

<p>
  <img src="./art/skills-js-ts.svg" alt="JavaScript、TypeScript" width="246" height="34">
  <img src="./art/skills-cs-sql.svg" alt="C#、SQL" width="123" height="34">
</p>

**網頁與遊戲**

<p>
  <img src="./art/skills-vue-three.svg" alt="Vue、Three.js" width="173" height="34">
  <img src="./art/skills-canvas-audio.svg" alt="Canvas、Web Audio" width="205" height="34">
</p>

**工業通訊與工具**

<p>
  <img src="./art/skills-modbus-scada.svg" alt="Modbus、HMI/SCADA" width="205" height="34">
  <img src="./art/skills-server-git.svg" alt="SQL Server、Git" width="189" height="34">
</p>
