# GCC
## 基本輸出執行檔
* <h3>編譯成執行檔 -- 輸出 a.out</h3>
``` 
$ gcc sum.c   // 後面沒有-o 名稱  則它會自動輸出檔名為a的檔案
$ ./a //windows
```

* <h3>編譯成執行檔 -- 使用 -o 參數</h3>
```
$ gcc sum.c -o sum //後面定義名稱
$ ./sum   //windows
```

## 用組合語言輸出
 * <h3>產生組合語言</h3>
```
$ gcc -S sum.c -o sum.s
```

* <h3>將組合語言轉換為目的碼 (Object Code)</h3>
```
$ gcc -c sum.s -o sum.o
```

* <h3>將目的碼與函式庫連結後產生執行檔</h3>
```
$ gcc sum.o -o sum
$ ./sum
```

