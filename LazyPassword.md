# LazyPassword

於v1.4.10提供動態密碼解析功能

在 `DBObject` 新增下列屬性
```cs
dbObject.IsLazyPassword = true; // 啟動動態密碼解析
dbObject.LazyPasswordSecretKey = ""; // 動態密碼解析使用金鑰 (與ID配對)
dbObject.LazyPasswordSecretKeyNode = ""; // 動態密碼解析使用連線字串名稱 (與AppConfig.ConnectionStrings搭配)
```

## SecretKey

除了直接設定之外，系統會自動解析`AppConfig.appSettings`裡面符合Pattern的設定值

會搭配 `Ancestor.Core.AncestorGlobalOption.LazyPasswordSecretPrefix` 屬性值

例如:
```cs
// 設定值
Ancestor.Core.AncestorGlobalOption.LazyPasswordSecretPrefix = "LZPW_"; // 前輟詞，預設為LZPW_

// 宣告DBObject
// 但不給予SecretKey值
var dbObject = new DBOBject 
{
  ID = "USERID",
  IsLazyPassword = true,
  Node = "DSN",
}
```
系統會自動找尋`AppConfig.appSettings`中 `LZPW_USERID` 的值作為SecretKey

## SecretKeyNode

系統要查詢的ConnectionString名稱，於AppConfig.ConnectionStrings中設定

會使用 FGET_USER_PASSWORD 作為查詢函式，回傳String作為連線密碼使用

## 備註

可於各別 `DBObject` 中設定 `LazyPasswordSecretKey` 與 `LazyPasswordSecretKeyNode`，或於全域設定中進行設定
