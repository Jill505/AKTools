# AKTools
AKTools

Version information 0.3.1
Last Update 12/26/2026
Created By Ankhra Magellan

這主要是我自己用爽的package，個人信奉簡單就是強大，所以功能都寫得很簡單
這些package中包含一些最我常用的東西
另外如果你有裝Odin和Dotween的話這個package會用起來更爽
但實際上不裝也行

AK多語言系基底 AKTools.cs
- 包含一個範例CSV，AKTools核心代碼，刪了大半跑不動
- 一些解析代碼和計算邏輯，另外附贈幾個小零食
- 如果你有裝odin這邊有有提供一些計算小邏輯

AK_Language.cs
- 加語言往這裡面的enum加一行你要的語言，剩下的丟給agent叫他幹活，他讀documents會知道要怎麼做的

儲存系統
- 開箱即用，想存啥變數丟到SaveFile.cs裡面他會自己存，記得自己呼叫SaveFile()和LoadFile()，支援不同槽位
- 提供 Class BasicSettingsFile，不會因為槽位更動的存檔，都是些如音樂音效大小、語言相關的設定
- 提供 Class Snapshot，用於檢視存檔，提供存檔圖片、存檔名字，剩下自己加
- 方法 GetAllSnapshots()用於一次得到所有SnapShot
- SaveManager的prefab在裝odin的情況下可以在editor mode修改一些東西，沒裝就是唯讀

音樂音效系統
- 支援三個方法 PlaySFX() PlayMusic() PlayAudioGroup() 他們都吃string，如果你裝Odin的話可以用選單
- 放到Resources/SFX Resources/Music Resources/AudioGroup就可以播放音樂音效
- 範例. 如果你需要再更細緻的設定 可以考慮呼叫 PlaySFXDeluxe() 他提供至少七個多載包含淡入淡出、音調pitch是否隨time scale改變、是否跨場景等等你需要以及不需要的功能
- 你可以建立RandomAudioGroupSO，一樣用SFX呼叫，裡面可以放不同的Audio，呼叫就隨機播放，讓我少寫幾行代碼的功能
- 沒聲音的話你先檢查報錯有沒有AKError，他會告訴你出了什麼問題

故事系統
- 吃csv和指令表，看雲端範例，傻瓜式galgame maker
- 提供20+以上演出預制菜，換背景淡入但出啥的自己看文件
- Comm/賈維斯/指令表就是無敵的
- 指令表文件看這裡 https://docs.google.com/spreadsheets/d/13CbEdT5DzEgsCP4hIabVHYeOoEpGpuYBxM1ea6hOn9E/edit?usp=sharing
- 另外提供了一個網頁式編輯工具 https://jill505.github.io/StoryManagerEditorWebsite/
!! 請注意，理想情況下如果你想要在專案中為你的專案新增指令，那麼你應該自己複製一份指令表文件副本，並在其中紀錄 !!

一些酷酷的2DVFX
AK_VFXManager內包含兩個來自PawnAfterSlumber的特效
- 萬事萬物砍一半特效
- 斬殺特效

額外小零食
- 螢幕擷取工具，提供兩個方法，一個返回Sprite，一個返回RawTexture
- 圖片負片效果工具，右鍵Invert Colors，方便反轉黑白圖片，當你找到的素材或組員給你的icon你剛好需要黑/白版本時你會很感謝有這個
- AK_ButtonExtension.cs 提供幾個UnityEvent方便做按鈕功能，另外提供預設音效，一樣有裝odin就是婆羅門
- KYS.cs 延遲幾秒後自動Destroy的小腳本，命名惡趣味，頂好用
- AKTools.Delay(float sec, Action func) 延遲sec秒後自動執行，理論上容易埋屎，但這真的方便，一用一個不吱聲 吱吱勞鼠




未來挖坑：

AKProjectSetting.cs與AKProjectSetting Prefab
用於一些AK系基本設定用的Prefab

AKPlayerSetting.cs
- 全螢幕/視窗模式/全螢幕視窗模式
- 解析度切換
- 顯示螢幕切換
- 自由比例螢幕切換

這邊記得和上面的SaveSystem.BasicSetting連動

SoundManager擴充
- WorldAudioGroupObject
依據距離改變聲音大小的AudioGroup物件，需要追蹤一個參考物件，沒參考物件的時候不會有聲音，另外記得寫Gizmos
- RandomSFXGroupSO
新增 Random Pitch Min / Max 與 Random Volume Min/Max功能

AKGeneralSettingInterface.cs / prefab
包含一些通用的設定方法
音效滑桿啥的

簡單的介面翻譯系統
調整font size, tmp font
吃.csv就抓對應語言
吃不到就抓取 dictionary<readonly string, string> 這個快速翻譯通道

SaveSystem擴充
支援儲存時畫面自動截圖並存到snapshot，用一個bool開關，預設為true

圖片A+B功能
B在上面，建議是png否則會全部蓋掉的，另外兩張圖片比例記得要一樣喔

圖片Resize功能

滑鼠懸停說明框

通用load screen

通用轉場

權重隨機抽選
不重複隨機抽選

- 攝影機震動
- 打擊停頓
- 慢動作效果
- 受傷閃白
- 殘影效果
- 傷害數字
- 血跡噴濺
- 物件彈跳效果

- 自動判斷操作裝置
- 自動切換按鍵圖示

- 一鍵開啟存檔資料夾

StoryManager更新
- 提供每個字亮出來時候的UnityEvent
- 講話聲音
- 字體新增時的動畫
- 指令表提供<br>這樣的方式來</br> <color=red>變化字體顏色</color>
- 指令表提供{shake=0.3} 這樣的方式來呼叫演出指令
- 支援不同語言有不同顯示速率

StoryCSV_Editor
- 也許考慮用網頁實現
- 接收一份.json ProjectSettingFile

AK TMP Extension
- 字體動畫
