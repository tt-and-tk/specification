---
description: 実行ファイルのソースから取り込むライブラリの一覧と，取り込み方
audience: Qosmosの実行ファイルを作る人
---

# ライブラリ
実行ファイルをPynesisで書くときに使えるライブラリを，`qurge`リポジトリの`mypc.srcs/pn/lib/`に置く．使うファイルだけを，`#include`で取り込む([pynesis/language/preprocessor.md](../../pynesis/language/preprocessor.md)の「#include」を参照)．パスは，取り込む側のソースの置き場所に合わせる．  

```c
#include "lib/decimal.pn"
#include "lib/syscall.pn"

int main(void) {
    char text[DECIMAL_SIZE];    // 10進数の文字列

    format_decimal(-5, text);   // 整数を文字列へ変換する
    print(text);                // -5を出力する
    print("\n");
    return 0;
}
```

| ファイル | 内容 | カーネルも取り込むか |
|:-|:-|:-|
| `args.pn` | 1行を半角空白で区切った引数と，行の末尾の`&`を取り出す関数(`extract_arg`など) | 取り込む |
| `decimal.pn` | 整数を，符号ありの10進数の文字列へ変換する関数`format_decimal(value, text)` | 取り込む |
| `exception.pn` | 例外の番号から，原因のメッセージを得る関数`exception_message(cause)`([qosmos/program/process.md](process.md)の「例外のエラーメッセージ」を参照) | 取り込む |
| `syscall.pn` | システムコールを呼ぶ関数([qosmos/program/syscall.md](syscall.md)を参照)と，文字列を出力する関数`print(text)` | 取り込まない |
| `syscall_number.pn` | システムコールの番号・エラーの値など，システムコールの取り決めの値．`syscall.pn`が取り込む | 取り込む |

`print(text)`は，ヌル終端の文字列をコンソールへ出力する．文字数は関数の中で数えるため，渡さなくてよい．  

各関数の引数と戻り値は，ソースの宣言のコメントに書いてある．  
