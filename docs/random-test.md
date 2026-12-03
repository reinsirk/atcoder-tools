# ランダムテストの使い方

`atcoder-tools test --random-test` は、入力生成プログラムで作ったケースを使い、提出用プログラムをローカルで検証します。通常は、同じ入力に対する提出用プログラムと愚直解（小さい入力を単純な方法で解くプログラム）の出力を比較します。

## 補助ファイルを作る

`~/.atcodertools.toml` の `[random_test]` に設定を追加します。既にこのセクションがある場合は、その中の項目を更新してください。

```toml
[random_test]
enabled = true
generator_filename = "generate.cpp"
iterations = 1000
```

C++ の例では `gen` が `main.cpp` と `metadata.json` のほか、`naive.cpp`、`generate.cpp`、`judge.cpp`、`interactor.cpp` の雛形を作ります。生成済みの補助ファイルはそのまま使われます。補助ファイルを手動で用意する場合、`enabled = false` でも実行できます。

generator は起動のたびに、問題の入力形式に沿った **1 ケース分**のデータを標準出力に書きます。入力サイズを愚直解で解ける範囲に抑え、最小値や同じ値が並ぶ場合など、確かめたい境界条件も生成対象に含めてください。

## C++ で通常のランダムテストを試す

ABC086 A では、2 整数の積の偶奇を判定します。以下では、片方が偶数かどうかで判定する解と、積を計算して判定する解を比較します。[ABC086 A - Product](https://atcoder.jp/contests/abc086/tasks/abc086_a?lang=ja)

```sh
atcoder-tools gen abc086 --without-login --lang cpp --workspace ~/atcoder-workspace
cd ~/atcoder-workspace/abc086/A
```

問題ディレクトリの 3 ファイルに以下のコードを保存します。

**`main.cpp`**

```cpp
#include <iostream>

int main() {
    int a, b;
    std::cin >> a >> b;
    std::cout << (a % 2 == 0 || b % 2 == 0 ? "Even" : "Odd") << '\n';
}
```

**`naive.cpp`**

```cpp
#include <iostream>

int main() {
    int a, b;
    std::cin >> a >> b;
    std::cout << ((a * b) % 2 == 0 ? "Even" : "Odd") << '\n';
}
```

**`generate.cpp`**

```cpp
#include <iostream>
#include <random>

int main() {
    std::mt19937 rng(std::random_device{}());
    std::uniform_int_distribution<int> value(1, 10000);
    const int a = value(rng);
    const int b = value(rng);
    std::cout << a << ' ' << b << '\n';
}
```

```sh
atcoder-tools test --random-test --iterations 100
```

`Passed all 100 random test cases!` が出れば、生成された 100 ケースで両方の出力が一致しています。`--iterations` を省くと TOML の `iterations` が使われ、`0` を指定すると失敗または Ctrl+C まで続きます。通常判定は半角スペース・タブ・CR・LF で区切ったトークン列を比較します。小数の誤差を許容する問題では、メタデータまたは `--judge-type` と `--error-value` で判定を設定できます。

## 失敗した入力を再現する

最初の不一致、実行エラー、タイムアウト、空入力で実行が止まります。表示された `random-test-failures/case-…/` に `input.txt`、実行されたプログラムの標準出力と標準エラー、終了状態を記録した `status.txt` が保存されます。

通常モードでは `main.txt` と `naive.txt` を比較します。C++ の場合は、表示されたパスに置き換えて保存済みの入力を実行できます。

```sh
./main < random-test-failures/case-番号-識別子/input.txt
./naive < random-test-failures/case-番号-識別子/input.txt
```

コンパイルが失敗した場合は、ケース生成の前に止まります。表示されたコンパイラの出力を確認してください。

## 問題に合わせて判定方式を選ぶ

判定方式は実行時の `--random-test-mode` で選びます。省略時は `normal` です。問題ページから推定した形式は `metadata.json` に参考情報として保存されます。旧 TOML 設定の `mode` は無視されます。

### 正しい出力が複数ある問題

`judge.cpp` に検証処理を実装し、`judge` モードを指定します。generator、愚直解、提出用プログラムをすべて用意してください。

```sh
atcoder-tools test --random-test --random-test-mode judge
```

検証プログラムはファイルパスを、入力（`argv[1]`）、愚直解の出力（`argv[2]`）、提出用プログラムの出力（`argv[3]`）の順に受け取ります。提出用プログラムの出力が問題の条件を満たすかを検証します。最適化問題では、愚直解の出力を使って最適値も確かめられます。正しければ `0`、誤りなら非ゼロで終了し、判定理由は標準エラーに書きます。

コンパイル済みの検証プログラムは `--judge-exec ./judge` で指定できます。サンプルでも使う場合は `atcoder-tools test --judge-exec ./judge` を実行します。このとき第 2 引数にはサンプルの出力例が渡ります。

### インタラクティブ問題

`interactor.cpp` に対話と検証を実装し、`interactive` モードを指定します。このモードで使うソースは generator、提出用プログラム、対話用プログラムです。

```sh
atcoder-tools test --random-test --random-test-mode interactive
```

generator が書いた秘密のデータは、対話用プログラムに `argv[1]` のファイルパスで渡ります。対話用プログラムは初期情報と問い合わせへの応答を標準出力に書き、提出用プログラムの問い合わせと最終回答を標準入力から読みます。両方のプログラムで、送信のたびに出力を flush します。対話用プログラムは最終回答や問い合わせ回数を検証して、正しければ `0`、誤りなら非ゼロで終了します。

合格には両方の正常終了が必要です。`--timeout` は対話全体の秒数です。コンパイル済みの対話用プログラムは `--interactor-exec ./interactor` で指定できます。失敗時は `input.txt` に秘密のデータ、`main.txt` と `interactor.txt` に双方が送った内容が保存されます。

## ファイル名とテンプレートを設定する

`[random_test]` の `generator_filename`、`judge_filename`、`interactor_filename` でソース名を指定できます。拡張子で実行言語が決まります。愚直解は提出用プログラムと同じ言語です。

補助ファイルごとに `naive_template_file`、`generator_template_file`、`judge_template_file`、`interactor_template_file` を指定できます。`gen` の前にテンプレートを用意し、既存の補助ファイルを再生成するときは別名で保存してください。Jinja2 の変数や条件分岐は補助ファイルのテンプレートでも使えます。入力処理を展開する場合は `naive_template_file` を使います。別言語の generator には `[codestyle.python]` などの言語別テンプレートも適用できます。

`[tester]` または `[compiler]` の `compile_command` で、提出用プログラムと同じ言語の補助ファイルにも同じ設定を使う場合は、ソース名に `{filename}` を指定します。

```toml
[compiler]
compile_command = "g++ {filename}.cpp -o {filename} -std=c++23 -O2"
```

`compile_command` に `main.cpp` のような固定名がある場合、補助ファイルは各言語の標準設定でコンパイルされます。`compile_only_when_diff_detected = true` で、変更があるソースだけを再コンパイルできます。`--timeout` は、通常モードと `judge` モードでは各プログラムの実行時間を秒単位で指定します。
