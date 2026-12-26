---
description: 実行ファイルのソースから取り込むライブラリの一覧と取り込み方
audience: Qosmosの実行ファイルを作る人
---

# ライブラリ
Pynesisで実行ファイルを作る人のために，Qosmosはライブラリを提供している．ライブラリは`qurge`リポジトリの`mypc.srcs/pn/lib/`にある．  

実行ファイルを作る人は，使うライブラリのファイルを自分のソースから`#include`で取り込む([pynesis/language/preprocessor.md](../../pynesis/language/preprocessor.md)の「#include」を参照)．`#include`には自分のソースから見たライブラリのファイルのパスを書く．  

次の例は自分のソースと同じディレクトリに`lib/`がある場合のものである．  

```c
#include "lib/decimal.pn"
#include "lib/syscall.pn"

int main(void) {
    char text[DECIMAL_SIZE];  // 10進数の文字列

    // 整数を文字列へ変換する
    format_decimal(-5, text);

    // 変換した文字列"-5"と改行を出力する
    print(text);
    print("\n");

    return 0;
}
```

| ファイル | 内容 |
|:-|:-|
| `args.pn` | 1行を半角空白で区切った引数と行の末尾の`&`を取り出す関数(`extract_arg`など) |
| `decimal.pn` | 整数を符号ありの10進数の文字列へ変換する関数`format_decimal(value, text)` |
| `exception.pn` | 例外の番号から原因のメッセージを得る関数`exception_message(cause)`([qosmos/program/process.md](process.md)の「例外のエラーメッセージ」を参照) |
| `syscall.pn` | システムコールを呼ぶ関数([qosmos/program/syscall.md](syscall.md)を参照)．ほかに，ヌル終端の文字列をコンソールへ出力する関数`print(text)`がある |
| `syscall_number.pn` | システムコールの番号・エラーの値など，システムコールの取り決めの値．`syscall.pn`を取り込むと合わせて取り込まれる |

各関数の引数と戻り値はソースの宣言のコメントに書いてある．  
