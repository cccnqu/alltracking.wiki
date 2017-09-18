
## 使用方法

1. 使用者註冊： [使用者] 註冊， 註冊成功之後可 [編輯使用者資訊] 。
    * 輸入帳號並檢查帳號是否已存在，若重複則回應帳號已存在之錯誤訊息。
    * 確定帳號不存在之後，先保留該帳號給使用者，接著開始 [設定使用者資訊] (3) 。
2. 使用者登入： [使用者] 登入， [帳戶系統] 取得 [使用者資訊] 。
    * 如果使用者資訊中的 [紀錄行蹤] 與系統的 [衛星定位] 都是打開的，則開始 [記錄位置]。
3. 編輯使用者資訊： 
    * 顯示目前 [使用者資訊]。
    * [使用者] 編輯 [使用者資訊] 的所有欄位並存檔。
4. 物品檢視： 使用者瀏覽地圖上符合 [過濾條件] 的 [物品資訊] 。
    * 清單版： 
    * 地圖版：
    * 檢視中， 使用者可點選物品， 補充或修補該 [物品資訊] (確認或修正物品『位置，種類與屬性』） 。
5. 新增物品： 新增前先用 4 檢查物品是否存在，確認物品不存在後
    * 按下新增物品按鈕，進入物品編輯畫面，編輯完後按下存檔，物品資訊會透過伺服器存入資料庫。

[使用者]:user.md
[物品]:object.md
[帳戶系統]:userSystem.md
[使用者資訊]:userInfo.md
[物品資訊]:objectInfo.md
[過濾條件]:objectFilter.md
[物品地圖]:objectMap.md

## 類別清單

* oTracker : UI, userManager, objManager, server, database
* 使用者介面 UI ：
  * 物件地圖 map： show, 事件： on(move, xy), on(scale, level), on(choose, obj)
  * 物件表格 table ： show, on(choose, obj)
  * 登入畫面 login ： show, input, submit
  * 物件編輯 object : show, create, edit, save, delete, abort  (新增, 修改, 刪除, 放棄)
  * 過濾條件 filter : show, edit, save, abort (編輯修改)
  * 使用者資訊 user : show, edit, save, abort (編輯修改)
* 定位系統 GPS : 
  * GPS.start(), GPS.stop(), GPS.getCurrentLocation()
* 使用者管理員 UserManager : 
  * userList
  * signup(userInfo)
  * login(user, password)
  * logout(user)
  * save(userInfo)
  * get(user.id)
* 物件管理員 ObjManager : 
  * objList
  * obj = create()
  * save(obj)
  * delete(obj.id)
  * get(obj.id)
* 物件儲存體 (ODB)
  * odb = ODB.open(dbName)
  * obj = odb.create(table)
  * odb.save(obj)
  * obj = odb.read(id)
  * odb.select(filter)
  * odb.close()

注意：《原型版》使用純前端架構，不連 server 與資料庫。

## 後端

* 伺服器 Server ：
  * database
  * select(userFilter)
  * select(objFilter)
  * user : CURD
  * obj : CURD
* 資料庫 Database ：
  * userTable : 1. userList = select(userFilter) 2. CURD
  * objTable : 1. objList = select(objFilter) 2. CURD

## 使用者資訊 (UserInfo)

* 檢視模式：使用者勾選物品類別後選擇 1. 顯示所有物品 2. 只顯示追蹤物品 。
* 衛星定位：開啟或關閉
* 紀錄行蹤：開啟或關閉
* 可被追蹤：1. 只有自己 2. 限定朋友 3. 所有人都可以追蹤你。
* 過濾條件：1. 有興趣的物品清單 2. 關鍵字
* 繼承物品：使用者也是一種可被追蹤的 『動態』物品 。
* 地址： 商品交易時，才能郵寄、面交或到場選購。

## 物品資訊 (ObjectInfo)

* 種類： 參照 [物品類別資訊]
* 位置： 經緯度 (可以綁定 [使用者位置] )
* 特性描述： 新品、破舊、....
* 價格： 沒標示者代表非可買賣標的。
* 擁有者： 只有擁有者才能將所有權轉移給其他人。
* 交易方式： 郵寄、面交、到場選購 ....

## 物品類別資訊 (ObjectClass)

* isDynamic: 動態或靜態
* type: 人，商品，建築，植物，動物，自然景觀，....

## 使用者管理系統 (userManager)

* userTable : 使用者表格

## 物品管理系統 (objectManager)

* objTable : 物品表格

## 萬物追蹤系統 (trackSystem)

* userTable + objTable + join(user, obj)


