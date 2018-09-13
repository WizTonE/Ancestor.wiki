Ancestor所有的操作都會回傳 `AncestorResult` 物件

確保每次執行完後都檢查 `IsSuccess` 屬性確認是否有執行成功，如果失敗的話錯誤訊息會儲存在 `Message` 屬性裡面

```cs
var res = dao.Query<Member>( r => r.MID == "49" );

if( !res.IsSuccess )
    Console.WriteLine(res.Message);
```

如果是 `Update` 或 `Delete` ，請務必檢查 `EffectRows` 屬性，來確保影響的資料數是否符合預期

```cs
var res = dao.Update(new Member { Name = "Alice" }, new Member { MID = "49" });

if( !res.IsSuccess ) //執行錯誤
    Console.WriteLine(res.Message);

if( !res.EffectRows != 1) //非預期資料影響數
    Console.WriteLine("Not except result.")

//If error, rollback
```

查詢的回傳結果可能位在 `DataList` 或是 `ReturnDataTable` 屬性之中，應統一使用 `ResultList<TModel>` 來轉換為 `List<TModel>`

```cs
List<Member> list = res.ResultList<Member>(); 
```

