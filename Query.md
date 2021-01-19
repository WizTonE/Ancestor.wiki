查詢可分為三種方式 
- SQL String
- Model
- Lambda


## SQL String 

Ancestor可以透過SQL String直接進行查詢

```cs
var res = dao.Query("SELECT * FROM MEMBER", null);
```

如果有查詢條件可以使用 **物件參數** 來查詢

```cs
var res = dao.Query("SELECT * FROM MEMBER WHERE MID = :MID", new { MID = "49" });
```

除了物件參數外，也可以使用 `Dictionary<string, object>` 來查詢


```cs
var dic = new Dictionary<string, object>();
dic.Add("MID", "49");

var res = dao.Query("SELECT * FROM MEMBER WHERE MID = :MID", dic);
```


## Model

Ancestor使用Model查詢時，會解析傳入的模型，若屬性不為 `null` 則會當作條件查詢

**注意: 這種查詢方式無法做出大於或小於的查詢 ( `WHERE FIELD > :Value` )**

```cs
var model = new Member
{
    MID = "49",
    Age = 16
};

//WHERE MID = :MID AND AGE = :AGE
var res = dao.Query(model);
```

## Lambda

Lambda查詢類似Dapper，可以組合出許多不同的查詢條件，並可以進行 ``Join`` 查詢

可分為 ``單一資料表查詢`` 與 ``多資料表查詢`` ，每種查詢都有 ``一般查詢`` 與 ``代理查詢`` 兩種方式，此外都可以另外加入 ``Selector`` 來避免回傳的資料過於龐大

### 單一資料表查詢

```cs 
var res = dao.Query<IModel>( expression [, selector [, realType]]);
```

- predicate: 查詢條件，類別為 ``Expression<Func<IModel, bool>>``
- selector: 選鑿項目，類別為 ``Expression<Func<IModel, object>>`` ，選擇性
- realType: 實際 ``IModel`` 的類別，選擇性

單一資料表查詢是最基本的查詢方式，若不帶 ``selector`` 的話查詢結果會儲存到 ``AncestorResult.DataList`` 中

```cs   
//SELECT ... FROM Member WHERE MID = :MID
var res = dao.Query<Member>(r => r.MID == "49");
```

如果帶入 ``selector`` 則可以選擇要查詢的欄位，結果會儲存到 ``AncestorResult.DataTable`` 中

```cs   
//SELECT Member.NAME, Member.AGE FROM Member WHERE MID = :MID
var res = dao.Query<Member>(r => r.MID == "49", r => new { r.NAME, r.AGE });
```

### 多資料表查詢

當需要Join兩張以上的資料表時，可以加入多個 `IModel` 來進行查詢，並在條件處設定資料表間的關聯性，此時的 ``selector`` 為必要參數

```cs
// SELECT Member.NAME 
// FROM Member, Order 
// WHERE Member.MID = Order.MID AND MID = :MID
var res = dao.Query<Member, Order>(
    (m, o) => m.MID == o.MID && && m.MID == "49", 
    (m, o) => new { m.NAME });
```

如果想要抓出該表的所有欄位，則在 ``selector`` 的地方回傳 ``new[] { var.SelectAll() }``

```cs
// SELECT Member.MID, Member.AGE ... 
// FROM Member, Order 
// WHERE Member.MID = Order.MID AND MID = :MID
var res = dao.Query<Member, Order>(
    (m, o) => m.MID == o.MID &&  m.MID == "49", 
    (m, o) => new [] { m.SelectAll() });
```

此時依然可以加上其他需要的欄位進行查詢

```cs
// SELECT Member.MID, Member.AGE ..., Order.XX, ... Member.MID 
// FROM Member, Order 
// WHERE Member.MID = Order.MID AND MID = :MID
var res = dao.Query<Member, Order>(
    (m, o) => m.MID == o.MID &&  m.MID == "49", 
    (m, o) => new [] { m.SelectAll(), o.SelectAll(), m.MID });
```

如果要使用 ``LeftJoin`` ，則在條件上加上 ``Plus()`` (**目前僅限Oracle可以使用**)

```cs
// SELECT Member.MID, Member.AGE ..., Order.XX, ... Member.MID 
// FROM Member, Order 
// WHERE Member.MID = Order.MID(+) AND MID = :MID
var res = dao.Query<Member, Order>(
    (m, o) => m.MID == o.MID.Plus() &&  m.MID == "49", 
    (m, o) => new [] { m.SelectAll(), o.SelectAll(), m.MID });
```

### 代理查詢


一般查詢是以 ``IModel`` 的類別名稱作為資料表名稱傳遞進去，此時若有 ``realType`` 的話則是以 ``realType`` 的類別名稱作為資料表名稱帶入

```cs
class ExtMember : Member 
{ 
    public string PID { set; get; }
}

//SELECT ... FROM Member WHERE PID = :PID AND MID = :MID
var res = dao.Query<ExtMember>(r => r.PID = "Z987654321" && r.MID == "49", typeof(Member));
```

多資料表的查詢也是以相同的模式來執行，注意此時 ``realType`` 會有兩個，若不需要則帶入原本 ``IModel`` 的 ``type`` 即可

```cs
class ExtMember : Member 
{ 
    public string PID { set; get; }
}

// SELECT Member.NAME 
// FROM Member, Order 
// WHERE Member.MID = Order.MID AND PID = :PID AND MID = :MID
var res = dao.Query<ExtMember, Order>(
    (m, o) => m.MID == ordeor.MID && m.PID = "Z987654321" && m.MID == "49", 
    (m, o) => new { m.NAME },
    typeof(Member), typeof(Order));
```

此外Type也可以用string取代，但就不會使用Hardword等特性