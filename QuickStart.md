Ancestor分為 `Ancestor.Core` 與 `Ancestor.DataAccess` 兩個專案

- `Ancestor.Core`
  - 包含 `IAncestorResult` 、 `IModel` 等核心介面
  - 包含 `DBObject` 、 `AncestorResult` 等核心類別
- `Ancestor.DataAccess`
  - 包含 `IDataAccessObject` DAO介面與Oracle、MSSQL、MySQL三種DAO的實作
  - 包含部分語法工具如 `Between()` 、 `NotNull()` 等



## 事前準備

執行程式(.exe)請設置為 `x86` 編譯，因為ODAC舊版只有x86，如果未設置(AnyCPU or x64)，很容易出現 `BadImageFormatException`

## 建立連線

Ancestor使用 `DBObject` 建立連線資訊，並透過 `DAOFactory` 產生 `IDataAccessObject` 實例物件

實際的資料庫存取是透過 ``IDataAccessObject`` 來達成

```cs
//建立連線
var dbObject = new DBObject
{
    ID = "", /* 連線ID */
    Password = "", /* 連線密碼 */
    Node = "", /* 連線DataSource */
    ConnectedMode = DBObject.Mode.TNSNAME, /* 連線方式(Direct|DSN|TNSNAME) */
    DataBaseType =  DBObject.DataBase.Oracle, /* 資料庫類別 */
};

//透過Factory取得DAO物件
var factory = new DAOFactory(dbObject);
var dao = factory.GetDataAccessObjectFactory();
```

## 使用語法

在 `IDataAccessObject` 中大致上都有對應的語法可以操作，執行的結果會回傳 `AncesotrResult` 物件

### 增刪改查

Ancestor的查詢是透過 `Query()` 語法，有SQLString、Model與Lambda三種查詢方式

```cs
//透過SQLString查詢
var sqlRes = dao.Query("Select * from Member where MID = :MID", new { MID = "49" } );
//透過Model查詢
var mdlRes = dao.Query(new Member { MID = "49" });
//透過Lambda查詢
var lamRes = dao.Query<Member>(r => r.MID == "49");
```

詳細請參考 [查詢](Query)

新增是透過 `Insert()` 語法，後面帶入要新增的物件

```cs
var res = dao.Insert(new Member());
```

修改是透過 `Update()` ，後面帶入更新的查詢條件

```cs
var updateModel = new Member { MID = "49" }
var res = dao.Update(newModel, updateModel);
```

刪除是透過 `Delete()`

```cs
var res = dao.Delete(new Member { MID = "49" });
```

Insert、Delete、Update都可以再接RealType(Type)或RealName(string)，表示實際要新增(刪除修改)的對象名稱

```cs
// INSERT MEMBER2 (MID) VALUES ('49');
var res = dao.Insert(new Member { MID = "49"}, "Member2");

// UPDATE MEMBER2 SET NAME = 'Alice' WHERE MID = '49'
var res2 = dao.Update(new Member { Name = "Alice" }, new Member { MID = "49" }, typeof(Member2));
```

### StoreProcedure/Function/Package

執行 `StoreProcedure` / `Function` / `Package` 是透過 `ExecuteStoredProcedure()` 來執行

```cs
var parameters = new List<DBParameter> 
{
    ...
};
var res = dao.ExecuteStoredProcedure("PACKAGE.STOREPROCEDURE_NAME", isBindByName, parameters);
```

如果是執行Function，則需要多放入一個 `DBParameter { ParameterDirection = ParameterDirection.ReturnValue }` 參數來接回傳值

## 回傳結果

確保每次都檢查回傳的 `AncestoreResult.IsSuccess` 來判斷是否執行成功，如果執行失敗的話大部分的錯誤訊息會放在 `AncestorResult.Message`

```cs
var res = dao.Query(...);

if(!res.IsSuccess)
    Console.WriteLine(res.Message); //顯示錯誤訊息
```

要取得查詢的結果，使用 `AncestroResult.ResultList<IModel>()` 來將結果統一轉換為 `List<IModel>`

```cs
List<Member> memberList = res.ResultList<Member>();
```

詳細請參考 [回傳結果](AncestorResult)

## 難字轉換
請參考 [難字](Hardword)