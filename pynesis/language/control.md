---
description: if・while・for・switchなどの制御構文
audience: Pynesisでプログラムを書く人
---

# 制御構文
制御構文は，条件や値に応じて，実行する文を選んだり繰り返したりする文である．構文は次のとおりである．  

| 働き | 構文 |
|:-|:-|
| 条件で実行する文を選ぶ | `if`・`else if`・`else` |
| 文を繰り返す | `while`・`do`-`while`・`for` |
| 値で実行を始める位置を選ぶ | `switch`・`case`・`default` |
| 実行の位置を移す | `break`・`continue`・`return` |

```c
int classify(int n) {
    if (n < 0) {
        return -1;
    } else if (n == 0) {
        return 0;
    }
    switch (n) {
    case 1:
        return 1;
    default:
        break;
    }
    int count = 0;
    while (n > 1) {
        n = n / 2;
        count++;
    }
    return count;
}
```

# 条件と本体
## 条件
`if`・`while`・`do`-`while`・`for`の条件は，次のように真偽を判定する．  

| 条件の値 | 偽 | 真 |
|:-|:-|:-|
| ポインタ以外 | `0` | `0`以外 |
| ポインタ | `nullptr` | `nullptr`以外 |

ポインタを条件にする書き方は，[pynesis/language/pointer.md](pointer.md)の「演算」を参照．構造体そのものと，戻り値のない関数の呼び出しは，条件に書けない(コンパイルエラー)．  

## 本体
`if`・`else`・`while`・`do`-`while`・`for`の本体には，`{`と`}`で囲んだブロックか，1つの文を書く．`;`だけの空の文も書ける．  

# if文
`if (条件) 本体`は，条件が真なら本体を実行する．`else`を続けると，条件が偽のときに`else`の本体を実行する．  

`else if`は，`else`の本体に`if`文を1つ書いたものである．`else`は，それより前にある`if`のうち，まだ`else`を持たない最も内側の`if`に対応する．  

# 繰り返しの文
各構文は，次の順に実行する．  

| 構文 | 実行の順 |
|:-|:-|
| `while (条件) 本体` | 条件を評価する．真なら本体を実行して，条件の評価へ戻る．偽なら抜ける |
| `do 本体 while (条件);` | 本体を実行してから，条件を評価する．真なら本体へ戻り，偽なら抜ける．本体は少なくとも1回実行する |
| `for (初期化部; 条件部; 更新部) 本体` | 初期化部を1回実行してから，条件部を評価する．真なら本体と更新部を実行して，条件部の評価へ戻る．偽なら抜ける |

## forの初期化部・条件部・更新部
初期化部・条件部・更新部は，どれも省略できる．条件部を省略すると，常に真とみなす(`for (;;)`は，`break`か`return`で抜けるまで繰り返す)．  

初期化部には，式か変数の宣言を書く．初期化部で宣言した変数は，その`for`文の中でだけ参照できる([pynesis/language/scope.md](scope.md)の「ブロックスコープ」を参照)．  

# switch文
`switch (式)`は，式の値と一致する`case`の位置から本体を実行する．本体は，必ず`{`と`}`で囲む．  

## 式
式には，整数型の式を書く．ポインタを書くと，コンパイルエラーになる．  

式は，1回だけ評価する．式の値と`case`の値は，32ビットのビット列が一致するかで比べる．このため，`-1`と`0xFFFFFFFF`は同じ値として扱う．  

## caseとdefault
`case`と`default`は，`switch`の本体の直下にだけ書ける．本体の中のブロックや`if`文の本体には書けない．  

- `case`の値は，定数式で書く([pynesis/language/variable.md](variable.md)の「定数式」を参照)  
- 同じ値の`case`を2つ以上書くと，コンパイルエラーになる  
- `default`は，本体のどの位置にも書ける．1つの`switch`文に1つまで書ける  

## 実行の順
実行を始める位置は，次のように決まる．  

| 場合 | 実行を始める位置 |
|:-|:-|
| 式の値と一致する`case`がある | その`case`の位置 |
| 一致する`case`がなく，`default`がある | `default`の位置 |
| 一致する`case`も`default`もない | 本体を実行せずに`switch`文を抜ける |

実行は，次の`case`・`default`の位置を越えて続く．このため，`case 1: case 2:`のように並べると，複数の値で同じ文を実行できる．`break`を書いた位置では，`switch`文を抜ける．  

# break文とcontinue文
| 文 | 対象の文 | 動作 |
|:-|:-|:-|
| `break` | それを囲む最も内側の`while`・`do`-`while`・`for`・`switch`文 | 対象の文を抜ける |
| `continue` | それを囲む最も内側の`while`・`do`-`while`・`for`文 | 本体の残りを飛ばして，次の繰り返しへ進む．`while`・`do`-`while`では条件の評価へ，`for`では更新部へ進む |

`switch`文の中に書いた`continue`は，`switch`文を囲む繰り返しの文を次の繰り返しへ進める．対象の文に囲まれていない位置に`break`や`continue`を書くと，コンパイルエラーになる．  

# return文
`return`文は，値を書かない`return;`と，値を書く`return 式;`の両方の形で書ける．どちらを書けるかは，関数の戻り値型で決まる([pynesis/language/function.md](function.md)の「戻り値」を参照)．  
