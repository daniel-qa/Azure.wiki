語法

```
SELECT * FROM c WHERE c.pk = "Share" AND c.issuer = "1629875867"
```

有先設 pk，其實已經大大減少查詢負擔，其餘設定，效能差異不大(少於10萬筆情況下)