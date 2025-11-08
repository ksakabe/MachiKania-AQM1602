# MachiKania-AQM1602

MachiKaniaで8x2 LCDディスプレイAQM1602を使用するクラスファイルです。`AQM1602.BAS`をカレントディレクトリあるいは`/LIB/AQM1602/`に保存します。


# メソッド

AQM1602クラスには次のメソッドがあります。

## コンストラクタ:INIT

AQM1602を初期化するメソッドです。引数にAQM1602のI<sup>2</sup>Cアドレスを指定します。

`AQM1602::INIT(A)`

- A : AQM1602のI<sup>2</sup>Cアドレス

``` BASIC
A=$3E
AQM1602::INIT(A)
```

## 文字列出力メソッド : WSTR

引数に指定した行､列に文字列を出力します。

`AQM1602::WSRT(R, C, S$)` 

- R : 行の指定1または2
- C : 列の指定1から16
- S$ : 出力する文字列

``` BASIC
R=1
C=1
S$="Hello"
AQM1602::WSRT(R,C,S$)
```

## 画面クリアメソッド : CLCD

LCD画面をクリアします。

`AQM1602::CLCD()`

# 使用例

LCD初期化後､1行目に`HELLO`､2行目に`World`を表示し､2行目の8桁目から1桁目に向けて8から1の数字を表示します。

``` BASIC:AQM1602T.BAS
USECLASS AQM1602
A=$3E

CALL AQM1602::INIT(A)
CALL AQM1602::CLS()

CALL AQM1602::WSTR(1,1,"HELLO")
CALL AQM1602::WSTR(2,1,"World")

FOR I=8 TO 1 STEP -1
  CALL AQM1602::WSTR(2,I,DEC$(I))
  DELAYMS 500
NEXT

WHILE INKEY()=0:WEND

CALL AQM1602::CLCD()
END
```
