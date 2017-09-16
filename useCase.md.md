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

