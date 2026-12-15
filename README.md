![DAGAGA82D 的像素夜景](art/night-shift.png)

## 凃炤宇的網頁遊戲作品

這兩款遊戲都是我和 AI 一起開發的，可以直接在瀏覽器裡玩。

## [零號防線](https://zhaoyu-portfolio-epu.pages.dev/survival/)

像素風生存遊戲。維修機器人會自動攻擊，你要閃避彈幕、搭配升級能力，用一條命打過十關。

我用 Vue 做選卡介面，用 TypeScript 處理敵人追蹤與碰撞判定，再用 Canvas 畫出戰場。地形由每關的隨機種子和區塊座標決定，折返時掩體還在原處。為了減少重繪，我把最近用過的 16 塊底圖留在快取裡。

## [霧隱｜返山](https://surp.mdfkyu063.workers.dev/)

第一人稱恐怖解謎遊戲。為了尋找失蹤十二年的姊姊，你重返霧隱山，沿途解開鐘聲和燈陣的謎題。聽見身後的腳步聲時，回頭盯住女鬼，她才會停下來。

我用 Three.js 搭建山林場景，用第二台攝影機繪製水面倒影。女鬼會循聲追蹤，我用 Web Audio 讓玩家能從腳步聲和耳語判斷她的方位。

[個人作品集](https://zhaoyu-portfolio-epu.pages.dev/) · [聯絡信箱](mailto:mdfkyu063@gmail.com)
