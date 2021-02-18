# LazyPassword

於v1.4.10提供動態密碼解析功能

在 `DBObject` 新增下列屬性
```cs
dbObject.IsLazyPassword = true; // 啟動動態密碼解析
dbObject.LazyPasswordSecretKey = ""; // 動態密碼解析使用金鑰 (與ID配對)
dbObject.LazyPasswordSecretKeyNode = ""; // 動態密碼解析使用連線字串名稱 (與AppConfig.ConnectionStrings搭配)
```
動態解析密碼會使用到SecretKey與SecretKeyNode，需要進行設定，或是在GlobalOption進行全域設定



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

## Sample

### 範例1，個別設定
```cs
var dbObject = new DBObject 
{
  ID = "TESTUSR",
  IsLazyPassword = true,
  LazyPasswordSecretKey = "xxxx", // secret key here
  LazyPasswordSecretKeyNode = "lzpwdsn", // secret key node here
  Node = "dsn",
};
var dao = new DAOFactory(dbObject).GetDataAccessObjectFactory();
```

### 範例2，全域設定
- File: App.Config
```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <appSettings>
    <add key="LZPW_TESTUSR" value="54A47E97B9F6726C2739737E5B40B5E47D1025A9CD790FACC2EFF783B7473506" />
    <add key="ancestor.option.lzpw.prefix" value="LZPW_" />
    <add key="ancestor.option.lzpw.node" value="dynamic_password_node" />
  </appSettings>

```

- File: Program.cs
```cs
var dbObject = new DBObject 
{
  ID = "TESTUSR",
  IsLazyPassword = true,  
  Node = "dsn",
};
var dao = new DAOFactory(dbObject).GetDataAccessObjectFactory();
```
