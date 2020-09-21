# 難字轉換 (Oracle)

配合中文之難字造字系統，Ancestor使用RawToHex()與UTL_RAW.CAST_TO_VARCHAR2()轉換文字

在需要進行轉換的屬性上加入 `HardwordAttribute` 即可

```cs
public class Member 
{
  public string MID { get; set; }
  [Hardword]
  public string Name { get; set; }
}
```
如上述類別，在操作時Ancestor會自動在該欄位加上RawToHex(查詢)或UTL_RAW.CAST_TO_VARCHAR2(修改)等字樣

並於 `ResultList<>` 階段進行轉換

```cs
// res.List[0]: Member { MID = "1", Name = "B3B9ABD8C4B3" }
var res = dao.Query<Member>(r => r.MID != null);

// members[0]:  Member { MID = "1", Name = "章建議" }
var members = res.ResultList<Member>();
```

系統預設編碼使用Big5(950)，如果需要其他編碼，可以在 `HardwordAttribute` 後方加入codePage參數來指定
```cs
  [Hardword("GB2312")]
  public string Name { get; set; }
```

或是使用GlobalEncoding來指定要使用的編碼

```cs
HardwordAttribute.DefaultEncoding = Encoding.Get("GB2312");
```