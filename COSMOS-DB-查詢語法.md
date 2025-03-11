# COSMOS DB 查詢語法

* **1 . STARTSWITH() - 字串開頭匹配**

用來檢查字串是否以指定的子字串開頭。

```
SELECT * FROM c WHERE STARTSWITH(c.code, 'BI')
```

* **2 . CONTAINS() - 字串包含匹配**

檢查字串是否包含指定的子字串。

```
SELECT * FROM c WHERE CONTAINS(c.code, 'Notice')
```

* **3 . ENDSWITH() - 字串結尾匹配**

檢查字串是否以指定的子字串結尾。

```
SELECT * FROM c WHERE ENDSWITH(c.code, 'Notice')
```

* 4 . ARRAY_CONTAINS() - 陣列包含匹配

檢查指定的陣列中是否包含某個元素。

```
SELECT * FROM c WHERE ARRAY_CONTAINS(c.tags, 'Education')
```

* 5 . IS_DEFINED() - 檢查字段是否已定義

用來檢查字段是否存在或已定義。

```
SELECT * FROM c WHERE IS_DEFINED(c.code)
```

* 6 . IS_NULL() - 檢查字段是否為 null

檢查字段的值是否為 null。

```
SELECT * FROM c WHERE IS_NULL(c.code)
```

* 7 . IN - 用於匹配多個值

檢查字段是否與多個值之一匹配。

```
SELECT * FROM c WHERE c.code IN ('BI', 'AI', 'CI')
```

* 8 . SELECT DISTINCT - 查詢唯一值

查詢結果中只返回唯一的值。

```
SELECT DISTINCT c.code FROM c
```

* 9 . 數值比較

支持常規的數值比較操作，如 =, >, <, >=, <= 和 <> (不等於)。

```
SELECT * FROM c WHERE c.price > 100
```

* 10 . ORDER BY - 排序

用於對查詢結果進行排序。

```
SELECT * FROM c WHERE c.price > 100 ORDER BY c.price DESC
```