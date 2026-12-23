---
description: QosmosのPynesisのソースの構成と，ソースからROMの内容と実行ファイルを生成する方法
audience: Qosmosのソースを変更する人
---

# ソースの構成と生成
QosmosはPynesisで書き，`qurge`リポジトリの`mypc.srcs/pn/`に置く．カーネルはROMに入れ，シェル`/bin/sh`は実行ファイルとしてSDカードに置いて動かす．ソースを変更したら，変更の影響を受けるものを生成し直す(「生成し直すもの」を参照)．  

# ソースの構成
| ディレクトリ | 内容 | 生成するもの |
|:-|:-|:-|
| `kernel/` | カーネル．入口は`qosmos.pn` | ROMの内容 |
| `bin/` | SDカードの`/bin`に置く実行ファイル．1つのファイルが1つの実行ファイルの入口になる | ファイルごとに1つの実行ファイル |
| `lib/` | `kernel/`と`bin/`のソースが取り込むライブラリ([qosmos/program/library.md](../program/library.md)を参照) | なし(取り込んだ側の生成物に含まれる) |

# 生成し直すもの
変更したものによって，次のものを生成し直す．  

| 変更したもの | 生成し直すもの |
|:-|:-|
| `kernel/`のソース | ROMの内容(「ROMの生成」を参照) |
| `bin/`のソース | その実行ファイル(「実行ファイルの生成」を参照) |
| `lib/`のファイル | `kernel/`のソースが取り込むファイルではROMの内容，`bin/`のソースが取り込むファイルではその実行ファイル．両方が取り込むファイルでは両方 |
| `lib/syscall_number.pn`のシステムコールの取り決め(機能の番号・エラーの値など)と，実行ファイルの形式([qosmos/program/executable.md](../program/executable.md)の「形式」を参照) | ROMの内容と，SDカードに置いたすべての実行ファイル |
| コンパイラ・アセンブラ(生成結果が変わりうる更新) | ROMの内容と，SDカードに置いたすべての実行ファイル |

# 生成に使うツール
ROMの内容と実行ファイルは，どちらも`pn2mc.exe`で生成する．`pn2mc.exe`は`pynesis`リポジトリでビルドし([pynesis/develop/source.md](../../pynesis/develop/source.md)を参照)，そのディレクトリにPATHを通しておく．起動引数は，[pynesis/compiler/usage.md](../../pynesis/compiler/usage.md)を参照．コマンドは，`qurge`リポジトリの直下で実行する．  

# ROMの生成
ROMの内容(`mypc.srcs/sources_1/new/rom_sv.sv`)は，カーネルのソースから生成したものを使う．カーネルの変更は，`rom_sv.sv`ではなく`.pn`に対して行う．検証などのため一時的に，カーネルのソース以外から作ったROMの内容を置いてもよい．ただし，`.pn`から生成し直すと上書きされるため，コミットしない．  

Vivadoはこの変換を行わず，生成済みの`rom_sv.sv`を，他のHDLのソースと同じく読み込むだけである．このため，`rom_sv.sv`を生成し直したら，[qurge/develop/bitstream.md](../../qurge/develop/bitstream.md)の「ビットストリームの作成」の手順でビットストリームを作り直す．  

`rom_sv.sv`は，次のコマンドで生成する．  

```
pn2mc.exe -pn mypc.srcs/pn/kernel/qosmos.pn -pt mypc.srcs/pn/kernel/qosmos.pt -sv mypc.srcs/sources_1/new/rom_sv.sv
```

`-sv`は必ず指定する．省略すると`.pt`と同じ場所へ出力され，Vivadoが読む`rom_sv.sv`が古いまま残るためである．  

生成し直した`rom_sv.sv`に差分が出たら，コミットする．`.pn`の変更によるものは，その変更と同じコミットに含める．コンパイラ・アセンブラの更新によるものは，単独でコミットする．チェックアウトした直後に変換ツールなしで合成できるよう，`rom_sv.sv`もGit管理の対象としているためである．  

# 実行ファイルの生成
`bin/`のソースは，次の例のコマンドで実行ファイルにする．例は，`/bin/sh`の実行ファイル`SH`を生成する．  

```
pn2mc.exe -pn mypc.srcs/pn/bin/sh.pn -pt mypc.srcs/pn/bin/sh.pt -bin mypc.srcs/pn/bin/SH
```

生成した実行ファイルは，SDカードの`/bin`へ置く([operation.md](../../operation.md)の「実行ファイルを置く方法」を参照)．生成した実行ファイルは，ソースから作り直せるため，Git管理の対象としない．  
