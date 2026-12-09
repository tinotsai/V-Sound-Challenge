# V-Sound Challenge
免費非官方 VTuber 音樂猜歌網頁遊戲。HTML/CSS/JavaScript 單頁版本，無後端、無安裝需求。

## 部署
建立公開 GitHub Repository `V-Sound-Challenge`，將本資料夾的檔案放在 main 分支根目錄。Settings → Pages → Deploy from a branch → main / (root) → Save。預期網址 https://tinotsai.github.io/V-Sound-Challenge/ 。如果名稱不同，修改 index.html 的 canonical 與 sitemap.xml。Search Console 可驗證網址前置字元並提交 sitemap.xml；Google 收錄並不保證。robots.txt 必須在網域根目錄才有爬蟲規則效力，故此專案子路徑不放無效的 robots.txt。

## 題庫
- SakuraBeats Volume 1：10 首 Silvervale & Shanty Shark 合作演奏曲，CC BY 4.0。音源是創作者公開 MP3 下載連結，僅播放前 4/8/12 秒，不重新上傳；外部音源能否直接串流尚未確認。
- hololive：10 首官方資料文字題；沒有未經確認授權的歌曲音檔。
- 合成測試：8 個虛構旋律，Web Audio API 即時生成，可離線測試。

SakuraBeats 授權與來源：https://www.shantyshark.com/sakurabeats 、https://www.shantyshark.com/sakurabeats-vol-1 、https://creativecommons.org/licenses/by/4.0/ 。播放片段屬節錄，音樂仍屬原作者。hololive 官方歌曲資料：https://hololive.hololivepro.com/en/music/ 。

三種模式、難度、四選一、連擊計分、結果、歷史紀錄、歌曲圖鑑。SakuraBeats 同一組創作者所以禁用演唱者模式；文字題與合成測試支援全部模式。LocalStorage 紀錄限定當前瀏覽器。暫停按鈕停止片段，重播從頭開始。

## 擴充
在 index.html 的 packs 資料增加已確認可用的曲目。`title`, `artist`, `type`, `source`, `audio` (合法可直接播放的網址), `hint` (文字題)。演唱者模式題庫至少需四個不同演唱者。請先確認音樂錄音及公開使用授權，勿擷取或上傳未獲許可的音訊。未來可將 CSS、JS 與歌曲資料拆檔。
