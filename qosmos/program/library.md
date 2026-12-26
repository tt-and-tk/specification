---
description: 実行ファイルのソースから取り込むライブラリの一覧と，取り込み方
audience: Qosmosの実行ファイルを作る人
---

# ライブラリ
Qosmosは，Pynesisで実行ファイルを作る人が使えるライブラリを提供している．ライブラリは，`qurge`リポジトリの`mypc.srcs/pn/lib/`にある．  

実行ファイルを作る人は，使うライブラリのファイルを，自分のソースに`#include`を書いて取り込む([pynesis/language/preprocessor.md](../../pynesis/language/preprocessor.md)の「#include」を参照)．`#include`には，自分のソースから見たライブラリのファイルのパスを書く．  

取り込んだ関数は，自分のソースに書いた関数と同じく，実行ファイルの一部になる．カーネルの機能が要る関数だけが，中でシステムコールを呼ぶ．  

次の例は，自分のソースと同じディレクトリに`lib/`がある場合のものである．  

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
| `args.pn` | 1行を半角空白で区切った引数と，行の末尾の`&`を取り出す関数(`extract_arg`など) |
| `decimal.pn` | 整数を，符号ありの10進数の文字列へ変換する関数`format_decimal(value, text)` |
| `exception.pn` | 例外の番号から，原因のメッセージを得る関数`exception_message(cause)`([qosmos/program/process.md](process.md)の「例外のエラーメッセージ」を参照) |
| `syscall.pn` | システムコールを呼ぶ関数([qosmos/program/syscall.md](syscall.md)を参照)と，ヌル終端の文字列をコンソールへ出力する関数`print(text)` |
| `syscall_number.pn` | システムコールの番号・エラーの値など，システムコールの取り決めの値．`syscall.pn`を取り込むと，合わせて取り込まれる |

各関数の引数と戻り値は，ソースの宣言のコメントに書いてある．  
