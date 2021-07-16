# LazyPassword

於v1.4.10開始提供動態密碼解析功能

在 `DBObject` 新增下列屬性
```cs
dbObject.IsLazyPassword = true; // 啟動動態密碼解析
dbObject.LazyPasswordSecretKey = ""; // 動態密碼解析使用金鑰 (與ID配對)
dbObject.LazyPasswordSecretKeyNode = ""; // 動態密碼解析使用連線字串名稱 (與AppConfig.ConnectionStrings搭配)
dbObject.LazyPasswordDataSource = ""; // 動態密碼解析使用連線字串的資料來源名稱
dbObject.LazyPasswordConnectionString = ""; // 動態密碼解析使用的連線字串
```
動態解析密碼會使用到 `SecretKey`(金鑰) 與 連線主機，可以從以下方式則一進行設定:
- DBObject 
- AncestorGlobalOption
- app.config (web.config)

## IsLazyPassword

設定是否要啟動LazyPassword功能

DBObject.IsLazyPassword (nullable bool) 如果為 `null`，系統會參考 `Ancestor.Core.AncestorGlobalOption.GlobalLazyPassword` 屬性來決定是否要開啟此功能

`Ancestor.Core.AncestorGlobalOption.GlobalLazyPassword` 也可以透過.Config來設定，Key為`ancestor.option.lzpw.enable`

```xml
<appSettings>
    <add key="ancestor.option.lzpw.enable" value="true" />    
</appSettings>
```

## SecretKey

除了直接設定之外，系統會自動解析appSettings裡面符合Pattern的設定值

會搭配 `Ancestor.Core.AncestorGlobalOption.LazyPasswordSecretKeyPrefix` 屬性值來搜尋

例如:
- Config
```xml
<appSettings>
    <add key="LZPW_USERID" value="secret_key_here" />       
</appSettings>
```


- 程式碼
```cs
// 設定值
Ancestor.Core.AncestorGlobalOption.LazyPasswordSecretKeyPrefix = "LZPW_"; // 前輟詞，預設為LZPW_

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

`Ancestor.Core.AncestorGlobalOption.LazyPasswordSecretKeyPrefix ` 也可以透過.Config來設定，Key為ancestor.option.lzpw.prefix

```xml
<appSettings>
    <add key="ancestor.option.lzpw.prefix" value="LZPW_" />    
</appSettings>
```

## SecretKeyNode

除了直接設定之外，系統會自動解析appSettings裡面符合Pattern的設定值

會搭配 `Ancestor.Core.AncestorGlobalOption.LazyPasswordSecretKeyNodePrefix` 屬性值來搜尋

都找不到時會使用預設的 `Ancestor.Core.AncestorGlobalOption.LazyPasswordSecretKeyNode` 屬性值

例如:

- Config
```xml
<appSettings>
    <add key="LZPWN_USERID" value="node_for_userid" />       
</appSettings>
```


- 程式碼
```cs
// 設定值
Ancestor.Core.AncestorGlobalOption.LazyPasswordSecretKeyNodePrefix = "LZPWN_"; // 前輟詞，預設為LZPWN_
Ancestor.Core.AncestorGlobalOption.LazyPasswordSecretKeyNode = "lzpwNode";  // 預設node

// 宣告DBObject
// 但不給予SecretKeyNode值
var dbObject = new DBOBject 
{
  ID = "USERID",
  IsLazyPassword = true,
  Node = "DSN",
}
```
系統會自動找尋appSettings中 `LZPWN_USERID` 的值作為SecretKeyNode

如果沒有找到時會使用`Ancestor.Core.AncestorGlobalOption.LazyPasswordSecretKeyNode`的值

搜尋順序為:
1. DBObject.LazyPasswordSecretKeyNode
2. Ancestor.Core.AncestorGlobalOption.LazyPasswordSecretKeyNodePrefix + DBObject.ID
3. Ancestor.Core.AncestorGlobalOption.LazyPasswordSecretKeyNode


也可以透過.Config來設定，Key為`ancestor.option.lzpw.node.prefix`跟`ancestor.option.lzpw.node`

```xml
<appSettings>
    <add key="ancestor.option.lzpw.node.prefix" value="LZPWN_" />    
    <add key="ancestor.option.lzpw.node" value="lzpwNode" /> 
</appSettings>
```

## LazyPasswordConnectionString 與 LazyPasswordDataSource
於 `1.4.13.0` 之後提供

可以指定取得密碼的對象主機

`LazyPasswordConnectionString`的優先度會比`LazyPasswordDataSource`來的高

例如指定`LazyPasswordConnectionString`，則會從該ConnectionString產生連線並取得密碼

如果指定`LazyPasswordDataSource`，則會先查詢出 `SecretKeyNode`後，替換掉其中的DataSourceName


除了`AncestorGlobalOption`皆有Global設定外，也可以從`app.config`來設定
```xml
<appSettings>
    <add key="ancestor.option.lzpw.node.dsn" value="{NewDataSource}" />    
    <add key="ancestor.option.lzpw.node.connstr" value="{NewConnectionString}" /> 
</appSettings>
```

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
    <add key="LZPW_TESTUSR" value="xxxx" />
    <add key="LZPWN_TESTUSR" value="xxxx" />
    <add key="ancestor.option.lzpw.enable" value="true" />
    <add key="ancestor.option.lzpw.prefix" value="LZPW_" />
    <add key="ancestor.option.lzpw.node.prefix" value="LZPWN_" />
    <add key="ancestor.option.lzpw.node" value="pwd_node" />
  </appSettings>

```

- File: Program.cs
```cs
var dbObject = new DBObject 
{
  ID = "TESTUSR",
  Node = "dsn",
};
var dao = new DAOFactory(dbObject).GetDataAccessObjectFactory();
```
