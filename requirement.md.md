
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

[使用者]:user.md
[物品]:object.md
[帳戶系統]:userSystem.md
[使用者資訊]:userInfo.md
[物品資訊]:objectInfo.md
[過濾條件]:objectFilter.md
[物品地圖]:objectMap.md

## 使用個案

單元測試：

1. 註冊 : register(user, password)
   * userManager.register('userA', '1234567') => success
   * userManager.register('userA', '0000000') => fail (使用者已存在)
2. 登入
   * userManager.login('userA', '0000') => fail
   * userManager.login('userA', '1234567') => success
3. 新增物品
   * var obj = objManager.create('userA')
   * UI.fillInfo(obj) => objManager.save(obj)
4. 查詢物品
   * var objList = objManager.query(filer, location)
   * UI.listView(objList)
   * UI.mapView(objList)
5. 刪除物品
   * UI.delete(obj.id) => objManager.delete(obj.id)

整合測試：

1. 登入
   * user = UI.login('userA', '1234567') => success 
2. 新增物品： 
   * obj = UI.createObject(user) => obj.location = mapSystem.getCurrentLocation() => UI.fillObjectData(obj) => objManager.save(obj)
3. 搜尋物品：
   * 3.1 loc = mapSystem.getCurrentLocation()
   * 3.2 UI.listObj(loc, user.filter)
   * 3.3 filter = UI.setFilterCondition() => goto 3.2 UI.listObj(loc, filter)
4. 購買物品：
   * 第一版不提供商務功能，系統只扮演資訊服務的角色。
   * 物品擁有者賣出之後，可以提出 [轉移物品所有權] 之請求給 [購買者] ，購買者確認之後，該物品之擁有者就換人了。
   * 很多物品並非商品，像是廟宇、橋梁、自然景物、..... (本系統並非只是為了買賣而做的)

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


