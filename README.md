![Build Status](https://github.com/kyuridenamida/atcoder-tools/actions/workflows/tests.yml/badge.svg?branch=stable)
[![codecov](https://codecov.io/gh/kyuridenamida/atcoder-tools/branch/master/graph/badge.svg)](https://codecov.io/gh/kyuridenamida/atcoder-tools)
[![PyPI](https://img.shields.io/pypi/v/atcoder-tools.svg)](https://pypi.python.org/pypi/atcoder-tools)
[![Downloads](https://static.pepy.tech/badge/atcoder-tools)](https://pepy.tech/project/atcoder-tools)
[![Downloads/month](https://static.pepy.tech/badge/atcoder-tools/month)](https://pepy.tech/project/atcoder-tools)

【重要】バージョン2.15.0以降ではABCを含むコンテストの開催期間中においてもコード自動生成が許可されるようになりました (2025/11/9)
====

以前、AtCoderではatcoder-toolsを含むコード自動生成ツールを特定のコンテストで禁止するルール変更を行っていましたが、2025/10/03に発表された最新のルールでは生成AIを用いないコード生成は明示的に許容されるようになりました。
詳しくは『[生成AIの技術向上に伴うABC,ARC,AGCにおけるルール変更について](https://atcoder.jp/posts/1567)』を御覧ください。

これに伴い、バージョン2.15.0にて、**開催中の**ABCコンテストにおいても入力解析部分の実行を再びスキップしないようになりました。

AtCoder Tools
====
Python 3.10 から 3.14 で動作する [AtCoder](https://atcoder.jp/) からサンプル入力をダウンロードしたりする際に便利なツールです。

このツールには次のような機能があります。
- AtCoderへのログイン，入出力例データなどの抽出
- 枝刈り探索による高精度・高速な入力フォーマット解析 (ARC、ABC、AGCについては約9割ほど)
- 問題文中に含まれるMOD値、YES/NO文字列、誤差ジャッジのための誤差値等の定数値抽出
- サンプルのローカルテスト機能
    - 誤差ジャッジに対応 by [@chaemon](https://github.com/chaemon/)
- コード提出機能
- 入力フォーマット解析結果や抽出した定数値を用いたテンプレートからのコード自動生成(以下の表に記載されている言語をサポートしています)
    - カスタムテンプレートに対応
    - 他言語対応のためのコントリビューション(≒中間形式からコードに変換する部分のPR)を募集中です!

|対応言語  |Contributor 1|Contributor 2|
|---:|:---:|:---:|
|C++|[@kyuridenamida](https://github.com/kyuridenamida/) (generator, template)|[@asi1024](https://github.com/asi1024/) (template)|
|Java|[@kyuridenamida](https://github.com/kyuridenamida/) (generator, template)||
|Rust|[@fukatani](https://github.com/fukatani/) (generator, template)|[@koba-e964](https://github.com/koba-e964/) (template, CR)|
|Python3|[@kmyk](https://github.com/kmyk/) (generator, template)|[@penpenpng](https://github.com/penpenpng/) (generator)|
|D|[@penpenpng](https://github.com/penpenpng/) (generator, template)||
|Nim|[@chaemon](https://github.com/chaemon/) (generator, template)||
|C#|[@chaemon](https://github.com/chaemon/) (generator, template)||
|Swift|[@firewood](https://github.com/firewood/) (generator, template)||
|Go|[@nu50218](https://github.com/nu50218/) (generator, template)|[@chaemon](https://github.com/chaemon/) (generator, template)|
|Julia|[@yatra9](https://github.com/yatra9/) (generator, template)|[@chaemon](https://github.com/chaemon/) (generator, template)|

## Demo
<img src="https://user-images.githubusercontent.com/233559/52807100-f6e2d300-30cd-11e9-8906-82b9f9b2dff7.gif" width=70%>

## How to install
`pip3 install atcoder-tools` 

ただの`pip`だとPython 2系を使ってインストールされる可能性があるためうまくいかないかもしれません。

## Userscript by [@kmyk](https://github.com/kmyk/) (NEW! 2019/03/06)

> **現在利用できません**: このUserscriptとそのデータ配信に使っていた GitHub Pages (kyuridenamida.github.io/atcoder-tools) が停止しているため、インストールリンク・APIともに機能していません。ソースコードは `webapp/` 以下に残っています (詳細: [#264](https://github.com/kyuridenamida/atcoder-tools/issues/264))。

Tampermonkey(各種ブラウザで動作)でインストールすることが可能なUserscriptです。公開されている過去問を対象として、atcoder-toolsで自動生成されたコードをそのままAtCoderのスニペット上で利用できます。
1. Tampermonkey をインストールする ([Chrome](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo), [FireFox](https://addons.mozilla.org/en-US/firefox/addon/tampermonkey/))
2. https://kyuridenamida.github.io/atcoder-tools/index.user.js にアクセスしてUserscriptをインストール
3. ログインした状態で適当な問題ページに行く(e.g. https://atcoder.jp/contests/abc120/tasks/abc120_d)
4. 正しくインストールされている場合、ページ下部のコードスニペットにコードが標準で埋め込まれている (atcoder-toolsの対応言語のみ)
<img src="https://user-images.githubusercontent.com/233559/53821542-56d3e780-3fb1-11e9-89d9-24a3d0e9af5c.png" width=50%>

## Analysis
https://kyuridenamida.github.io/atcoder-tools/

各問題ごとの解析結果などが載っています。

> **注**: 上記のサイトは現在停止しています。

## Usage


*重要: AtCoderにCAPTCHAが導入されたため、従来のユーザー名/パスワードによる自動ログインが困難になりました。
現在は**ブラウザのREVEL_SESSIONクッキーを使用したログイン方式**を採用しています。
初回実行時にクッキー取得手順が表示されますので、ブラウザでAtCoderにログイン後、開発者ツールからREVEL_SESSIONクッキーの値をコピーして入力してください。
一度設定すれば、クッキーの有効期限まで自動的にログイン状態が維持されます。*

### ログイン方法 (REVEL_SESSIONクッキー)

1. ブラウザでAtCoderにログインします: https://atcoder.jp/login
2. F12キーを押して開発者ツールを開きます
3. 「Application」タブ（Firefoxの場合は「Storage」タブ）をクリック
4. 左側から「Cookies」→「https://atcoder.jp」を選択
5. 「REVEL_SESSION」の「Value」列の値をコピー
6. atcoder-toolsの実行時に表示されるプロンプトに貼り付け

このクッキー値はローカルに保存され、次回以降の自動ログインに使用されます。ユーザー名・パスワードこそ流出しないものの、この値を悪用されると第三者があなたのアカウントにログインできてしまいます。 
流出しないように管理してください。LICENSEにもあるように、このツールを利用したことによるいかなる不利益に対してもatcoder-toolsの開発者は一切責任を負いません。


- `atcoder-tools gen {contest_id}` コンテスト環境を用意します。
- `atcoder-tools test` カレント・ディレクトリ上に実行ファイルと入出力(in_\*.txt, out_\*.txt)がある状態で実行するとローカルテストを行います。
- `atcoder-tools test --random-test` generatorが生成した入力で提出用プログラムと愚直解の出力を比較します。
- `atcoder-tools submit` カレント・ディレクトリ上で実行すると対応する問題がサンプルに通る場合ソースコードを提出します。既にAtCoder上にその問題に対する提出がある場合、`-u`を指定しないと提出できないようになっています。
- `atcoder-tools version` 現在の atcoder-tools のバージョンを出力します。

`atcoder-tools gen --help`で`atcoder-tools gen`の引数の詳細について確認することができます。

例: 
```console
atcoder-tools gen agc001
cd ~/atcoder-workspace/agc001/A
g++ main.cpp
atcoder-tools test
```

`--without-login` 引数を指定するとログインなしでデータをダウンロードできます(一般公開されているコンテストのみ)。

```console
$ atcoder-tools gen  [contest_id] --without-login
```

### AtCoder Problemsのバーチャルコンテスト

`gen`には、AtCoder ProblemsのバーチャルコンテストURLまたはIDも指定できます。
各問題のサンプル入出力をAtCoderから取得し、コードと`metadata.json`を生成します。

以下は、コンテスト名が`練習コンテスト`の場合の例です。
`{virtual_contest_id}`は対象バチャコンのIDに置き換えてください。

```console
atcoder-tools gen 'https://kenkoooo.com/atcoder/#/contest/show/{virtual_contest_id}' --without-login
cd ~/atcoder-workspace/練習コンテスト/A
g++ main.cpp -o main
atcoder-tools test
```

IDだけを指定する場合も同じ環境を生成します。

```console
atcoder-tools gen '{virtual_contest_id}' --without-login
```

保存先は`{workspace}/{バチャコン名}/A/`、`B/`、…です。
日本語・空白・`#`はそのまま使い、フォルダ名に使えない文字（`/`、`\`、`:`など）は`_`に置き換えます。
名前が空または取得できない場合はバチャコンIDを使います。
バチャコンでの問題順にディレクトリ名を付けるため、元のコンテストで同じ問題番号だった問題も別々に保存されます。
`metadata.json`には元のコンテストIDと問題番号を保存し、通常のコンテストと同じ`test`・`submit`を使えます。
`--workspace`、`--lang`、`--parallel`、`--skip-existing-problems`や設定ファイルも通常どおり使えます。

対象は公開されているバチャコンです。取得するテストケースは問題文のサンプルです。

### gen の詳細
```
usage: atcoder-tools gen
       [-h] [--without-login] [--workspace WORKSPACE] [--lang LANG]
       [--template TEMPLATE] [--parallel] [--save-no-session-cache]
       [--skip-existing-problems] [--config CONFIG]
       contest_id

positional arguments:
  contest_id            Contest ID (e.g. arc001), or AtCoder Problems virtual contest URL/ID

optional arguments:
  -h, --help            show this help message and exit
  --without-login       Download data without login
  --workspace WORKSPACE
                        Path to workspace's root directory. This script will create files in {WORKSPACE}/{contest_name}/{alphabet}/ e.g. ./your-workspace/arc001/A/
                        [Default] /home/kyuridenamida/atcoder-workspace
  --lang LANG           Programming language of your template code, cpp or java or rust or python or nim or d or cs or julia.
                        [Default] cpp
  --template TEMPLATE   File path to your template code
                        [Default (C++)] /atcodertools/tools/templates/default_template.cpp
                        [Default (Java)] /atcodertools/tools/templates/default_template.java
                        [Default (Rust)] /atcodertools/tools/templates/default_template.rs
                        [Default (Python3)] /atcodertools/tools/templates/default_template.py
                        [Default (NIM)] /atcodertools/tools/templates/default_template.nim
                        [Default (D)] /atcodertools/tools/templates/default_template.d
                        [Default (C#)] /atcodertools/tools/templates/default_template.cs
  --parallel            Prepare problem directories asynchronously using multi processors.
  --save-no-session-cache
                        Save no session cache to avoid security risk
  --skip-existing-problems
                        Skip processing every problem for which a directory already exists
  --config CONFIG       File path to your config file
                        [Default (Primary)] /home/kyuridenamida/.atcodertools.toml
                        [Default (Secondary)] /atcoder-tools/atcodertools/tools/atcodertools-default.toml
```

### test の詳細

```
usage: atcoder-tools test [-h] [--exec EXEC] [--num NUM]
                                         [--dir DIR] [--timeout TIMEOUT]
                                         [--knock-out]
                                         [--skip-almost-ac-feedback]
                                         [--judge-type JUDGE_TYPE]
                                         [--error-value ERROR_VALUE]
                                         [--random-test] [--iterations ITERATIONS]
                                         [--random-test-mode {normal,judge,interactive}]
                                         [--judge-exec JUDGE_EXEC | --interactor-exec INTERACTOR_EXEC]

optional arguments:
  -h, --help            show this help message and exit
  --exec EXEC, -e EXEC  File path to the execution target. [Default] Automatically detected exec file
  --num NUM, -n NUM     The case number to test (1-origin). All cases are tested if not specified.
  --dir DIR, -d DIR     Target directory to test. [Default] Current directory
  --timeout TIMEOUT, -t TIMEOUT
                        Timeout for each test cases (sec) [Default] 1
  --knock-out, -k       Stop execution immediately after any example's failure [Default] False
  --skip-almost-ac-feedback, -s
                        Hide inputs and expected/actual outputs if result is correct and there are error outputs [Default] False,
  --judge-type JUDGE_TYPE, -j JUDGE_TYPE
                        error type must be one of [normal, absolute, relative, absolute_or_relative]
  --error-value ERROR_VALUE, -v ERROR_VALUE
                        error value for decimal number judge: [Default] 0.000000001
  --random-test         Run random tests using main, naive and generator
  --iterations ITERATIONS
                        Number of random tests (0: until failure or Ctrl+C; default: 1000)
  --random-test-mode {normal,judge,interactive}
                        Select the random-test judging mode [Default] normal
  --judge-exec JUDGE_EXEC
                        Output validator command for sample or random tests (exit 0: accepted)
  --interactor-exec INTERACTOR_EXEC
                        Random-test local interactor command (exit 0: accepted)
```

### ランダムテスト

[AtCoderの解説記事の方法1](https://info.atcoder.jp/entry/algorithm_lectures/randomtest)と同じように、提出用プログラム、入力を生成するgenerator、愚直解を別々のファイルに書いて比較できます。
`~/.atcodertools.toml`に次の設定を追加すると、通常の`gen`で`main.cpp`に加えて`naive.cpp`・`generate.cpp`・`judge.cpp`・`interactor.cpp`を生成します。問題形式に関係なく、4つの補助ファイルをすべて用意します。追加の引数は不要です。

```toml
[random_test]
enabled = true
generator_filename = "generate.cpp"
iterations = 1000
```

個別のテンプレートを指定しなければ、`naive.cpp`は`main.cpp`と同じテンプレート・入力処理を使います。`generate.cpp`も同じテンプレートを使いますが、標準入力を読む処理は生成しません。
愚直解には単純な解法を、generatorには問題の制約を満たす小さなランダム入力を標準出力へ書く処理を実装してください。generatorは各ケースにつき1回起動されるため、乱数の種には`std::random_device`などを使ってください。
`gen`を再実行しても、既存の補助ファイルは上書きしません。使う方式に必要なファイルを実装してください。`enabled`の既定値は`false`です。

```console
atcoder-tools gen abc001
cd ~/atcoder-workspace/abc001/A
# main.cpp、naive.cpp、generate.cppを実装する
atcoder-tools test --random-test
atcoder-tools test --random-test --iterations 10000
atcoder-tools test --random-test --iterations 0
```

開始時に3つのプログラムをコンパイルし、入力生成・愚直解・提出用プログラムの順に実行します。`--iterations`はTOMLの`iterations`より優先され、`0`を指定すると不一致またはCtrl+Cまで繰り返します。
最初の不一致、実行エラー、タイムアウト、generatorの空出力で停止し、入力・各プログラムの出力・標準エラー・実行結果を`random-test-failures/case-番号-識別子/`に保存します。
通常の判定では、半角スペース・タブ・改行（CR・LF）で区切った出力のトークン列を比較します。小数の許容誤差は通常の`test`と同様にメタデータ、`--judge-type`、`--error-value`で指定できます。`--timeout`は各プログラムの実行時間制限です。
判定方式は実行時の`--random-test-mode normal|judge|interactive`で選び、省略時は常に`normal`になります。

`generator_filename`でファイル名と拡張子を指定できます。例えば`generator.cpp`や`generate.py`を指定すると、拡張子に対応する言語でコンパイル・実行します。
generatorが提出用プログラムと異なる言語の場合は、その言語の標準テンプレートを使います。カスタムテンプレートは`[codestyle.python]`などの言語別テーブルで指定できます。
愚直解は提出用プログラムと同じ言語で生成します。補助ファイルを手動で作れば、`enabled = false`でもランダムテストを実行できます。

補助ファイルごとに専用テンプレートを指定することもできます。次の項目を同じ`[random_test]`内に追加してください。使いたい項目だけ指定できます。

```toml
[random_test]
enabled = true
judge_template_file = "~/templates/judge.cpp"
interactor_template_file = "~/templates/interactor.cpp"
# naive_template_file = "~/templates/naive.cpp"
# generator_template_file = "~/templates/generate.cpp"
```

指定するテンプレートファイルはあらかじめ作成してください。`~`はホームディレクトリに展開します。
`judge_template_file`と`interactor_template_file`には、`int main(int argc, char* argv[])`を持つ専用の雛形などを指定できます。通常のC++コードに加え、mainと同様にJinja2の変数や条件分岐も使用できます。
`naive_template_file`ではmainと同じ予測結果を使って入力処理を展開できます。generator・judge・interactorでは入力形式を渡さずにテンプレートを展開します。
省略した項目には従来のテンプレートを使います。同じ言語ならmainのテンプレート、異なる言語のjudge・interactorならその言語の標準テンプレートを使います。generatorは前述の言語別テンプレート設定も利用できます。
専用テンプレートを指定しても、生成済みの補助ファイルは上書きしません。変更を反映したい場合は、該当の補助ファイルを別名で保存してから`gen`を再実行してください。

コンパイル設定は`[tester]`または`[compiler]`の`compile_command`を使います。同じ言語の3つのファイルに共通の設定を適用するには、ファイル名を`{filename}`で指定してください。
固定の`main.cpp`を指定した既存のコンパイル設定では、補助ファイルに標準のコンパイル設定を使います。異なる言語のgeneratorにも標準のコンパイル設定を使います。
`compile_only_when_diff_detected = true`なら変更のあるソースだけを再コンパイルします。

```toml
[compiler]
compile_command = "g++ {filename}.cpp -o {filename} -std=c++23 -O2"
```

#### 解が複数ある問題・条件を満たす出力を作る問題

検証プログラムを使う問題では`--random-test-mode judge`を指定します。判定用ソースの指定を省略すると、提出用プログラムと同じ言語の`judge.cpp`などを使います。`judge.cpp`の雛形は`gen`時に生成されます。ファイル名は`judge_filename`で変更できます。
検証プログラムには、出力が問題の条件を満たすか確認する処理を実装してください。最適化問題では、愚直解の出力から最適値も確認します。

```toml
[random_test]
enabled = true
generator_filename = "generate.cpp"
judge_filename = "judge.cpp"
```

検証プログラムは3つのファイルパスを引数として受け取ります。C++では`int main(int argc, char* argv[])`に変更し、`argv[1]`から入力、`argv[2]`から愚直解の出力、`argv[3]`から提出用プログラムの出力を読みます。
正しい出力なら終了コード`0`、誤った出力や検証失敗なら非ゼロで終了してください。判定理由は標準エラーに書くと失敗時に保存されます。

```console
# judge.cppをコンパイルして検証する
atcoder-tools test --random-test --random-test-mode judge
# 同じ設定のまま、通常の出力比較に切り替える
atcoder-tools test --random-test --random-test-mode normal
# コンパイル済みの検証プログラムを直接指定する
atcoder-tools test --random-test --random-test-mode judge --judge-exec ./judge
```

通常のサンプルテストでも、同じ引数形式の検証プログラムを使えます。`argv[2]`にはサンプルの出力例を渡します。
サンプルテストでは検証プログラムを事前にコンパイルし、`--judge-exec`で明示的に指定してください。引数がなければ従来どおり出力を比較します。

```console
g++ judge.cpp -o judge -std=c++23
atcoder-tools test --judge-exec ./judge
atcoder-tools test
```

#### インタラクティブ問題

`--random-test-mode interactive`を指定すると、愚直解との比較の代わりに、提出用プログラムと対話用プログラムを接続して実行します。
対話用ソースの指定を省略すると、提出用プログラムと同じ言語の`interactor.cpp`などを使います。
このモードでは`naive.cpp`の実装・コンパイルは不要です。`interactor.cpp`の雛形も`gen`時に生成されます。ファイル名は`interactor_filename`で変更できます。

```toml
[random_test]
enabled = true
generator_filename = "generate.cpp"
interactor_filename = "interactor.cpp"
```

generatorは秘密のデータを標準出力に書きます。対話用プログラムはC++の`argv[1]`に渡されるファイルからそのデータを読み、解答プログラムに渡す初期入力や問い合わせへの応答を標準出力に書きます。
解答プログラムの問い合わせ・回答は対話用プログラムの標準入力に届きます。対話用プログラムは最終回答と問い合わせ回数などを検証し、正しければ終了コード`0`、誤りなら非ゼロで終了してください。
両方のプログラムで、相手が読む前に出力をflushしてください。判定には両方のプログラムの正常終了が必要です。`--timeout`は対話全体の時間制限です。

```console
atcoder-tools test --random-test --random-test-mode interactive
atcoder-tools test --random-test --random-test-mode interactive --interactor-exec ./interactor
```

失敗時には秘密の入力、解答側と対話側それぞれの送信内容、標準エラー、実行結果を保存します。
`--random-test-mode`で`normal`・`judge`・`interactive`を選びます。省略時は常に`normal`です。TOMLでは判定方式を指定せず、旧設定に`mode`が残っていても無視します。
`judge_filename`と`interactor_filename`はファイル名を変更するための設定です。指定を省略しても、提出用プログラムと同じ言語でjudgeとinteractorを生成します。実行時には選んだ方式の補助プログラムだけをコンパイル・実行します。

ランダムテスト用の生成を有効にした場合、HTMLの日本語・英語に明記されたインタラクティブ形式や「答えが複数ある場合はどれを出力してもよい」といった文言を検出し、`metadata.json`に記録します。
HTMLの判別結果は参考情報として保存し、実行時の判定方式は変更しません。問題に応じて`--random-test-mode`で方式を選んでください。
HTMLの判別は限られた表現に対応しています。検証・対話のロジックは利用者が実装します。


### submit の詳細

```
usage: atcoder-tools submit [-h] [--exec EXEC] [--dir DIR]
                                           [--timeout TIMEOUT] [--code CODE]
                                           [--force] [--save-no-session-cache]
                                           [--unlock-safety]
                                           [--judge-type JUDGE_TYPE]
                                           [--error-value ERROR_VALUE]

optional arguments:
  -h, --help            show this help message and exit
  --exec EXEC, -e EXEC  File path to the execution target. [Default] Automatically detected exec file
  --dir DIR, -d DIR     Target directory to test. [Default] Current directory
  --timeout TIMEOUT, -t TIMEOUT
                        Timeout for each test cases (sec) [Default] 1
  --code CODE, -c CODE  Path to the source code to submit [Default] Code path written in metadata.json
  --force, -f           Submit the code regardless of the local test result [Default] False
  --save-no-session-cache
                        Save no session cache to avoid security risk
  --unlock-safety, -u   By default, this script only submits the first code per problem. However, you can remove the safety by this option in order to submit codes twice or more.
  --judge-type JUDGE_TYPE, -j JUDGE_TYPE
                        error type must be one of [normal, absolute, relative, absolute_or_relative]
  --error-value ERROR_VALUE, -v ERROR_VALUE
                        error value for decimal number judge: [Default] 1e-09
```

### codegen の詳細

```
usage: ./atcoder-tools codegen [-h] [--without-login] [--lang LANG]
                               [--template TEMPLATE] [--save-no-session-cache]
                               [--config CONFIG]
                               url

positional arguments:
  url                   URL (e.g. https://atcoder.jp/contests/abc012/tasks/abc012_3)

optional arguments:
  -h, --help            show this help message and exit
  --without-login       Download data without login
  --lang LANG           Programming language of your template code, cpp or java or rust.
                        [Default] cpp
  --template TEMPLATE   File path to your template code
                        [Default (C++)] /home/user/GitHub/atcoder-tools/atcodertools/tools/templates/default_template.cpp
                        [Default (Java)] /home/user/GitHub/atcoder-tools/atcodertools/tools/templates/default_template.java
                        [Default (Rust)] /home/user/GitHub/atcoder-tools/atcodertools/tools/templates/default_template.rs
  --save-no-session-cache
                        Save no session cache to avoid security risk
  --config CONFIG       File path to your config file
                        [Default (Primary)] /home/user/.atcodertools.toml
                        [Default (Secondary)] /home/user/GitHub/atcoder-tools/atcodertools/tools/atcodertools-default.toml
```


## 設定ファイルの例
`~/.atcodertools.toml`に以下の設定を保存すると、コードスタイルや、コード生成後に実行するコマンドを指定できます。
設定ファイルはcodestyle, postprocess, tester, submit, etc, compiler, random_testのテーブルに分かれていて、codestyle.nimというようにテーブル名の後に.[言語名]で指定するとその言語のみに適用されます。

以下は、次の挙動を期待する場合の`~/.atcodertools.toml`の例です。

- `indent_type='space'` スペースがインデントに使われる(`'tab'`を指定した場合はタブが使われる)
- `indent_width=4` インデント幅は4である (`indent_width`が無指定の場合`4`(nim言語以外), `2`(nim言語)が規定値として使われます。)
- `template_file='~/my_template.cpp'` コード生成テンプレートとして`~/my_template.cpp`を使う
- `workspace_dir='~/atcoder-workspace/'` ワークスペースのルートは `~/atcoder-workspace/`
- `lang='cpp'` 言語設定は `cpp` (提出時もしくはデフォルトのコードジェネレーター生成時に使われます)
- `code_generator_file="~/custom_code_generator.py"` カスタムコードジェネレーター `~/custom_code_generator.py`を指定する
- `code_generator_toml="~/universal_code_generator.toml"` ユニバーサルコードジェネレーター `~/universal_code_generator.toml`を指定する
- `exec_on_each_problem_dir='clang-format -i ./*.cpp'` `exec_on_contest_dir='touch CMakeLists.txt'`
    - 問題用ディレクトリ内で毎回`clang-format`を実行して、最後に`CMakeLists.txt`(空)をコンテスト用ディレクトリに生成する

- `compile_before_testing` テスト前にコンパイルを実行するか否かをTrue/Falseで指定。何も指定しないとFalseとなります。
- `compile_only_when_diff_detected` テスト前のコンパイルの際、元のソースに変更があった場合のみ実行するかをTrue/Falseで指定。何も指定しないとFalseとなります。
- `timeout_adjustment=1.2` 問題文に記載された実行時間制限にこの値をかけた秒数がローカルテストの際の実行時間制限になります。例えばatcoderで制限時間2秒の問題は2x1.2=2.4秒となります。atcoderとローカルの実行環境が異なる場合の調整に使用してください。

なお、`compile_before_testing`, `compile_only_when_diff_detected`はいずれもtesterの引数で指定することも可能で、指定した場合はそちらが優先されます。

- `download_without_login=false` AtCoderにログインせずにダウンロードを行う機能を使わない (公開コンテストに対してのみ可能)
- `parallel_download=false` データの並列ダウンロードを無効にする
- `save_no_session_cache=false` ログイン情報のクッキーを保存する
- `skip_existing_problems=false` ディレクトリが既に存在する問題の処理をスキップする
- `in_example_format="in_{}.txt"` テストケース(input)のフォーマットを`in_1.txt, in_2.txt, ...`とする
- `out_example_format="out_{}.txt"` テストケース(output)のフォーマットを`out_1.txt, out_2.txt, ...`とする


```toml
[codestyle]
indent_type='space' # 'tab' or 'space'
indent_width=4
template_file='~/my_template.cpp'
workspace_dir='~/atcoder-workspace/'
lang='cpp' # Check README.md for the supported languages.
code_generator_file="~/custom_code_generator.py"
[postprocess]
exec_on_each_problem_dir='clang-format -i ./*.cpp'
exec_on_contest_dir='touch CMakeLists.txt'
[compiler]
compile_command='g++ main.cpp -o main -std=c++17'
compile_only_when_diff_detected=true
[tester]
compile_before_testing=true
compile_only_when_diff_detected=true
timeout_adjustment=1.2
[etc]
download_without_login=false
parallel_download=false
save_no_session_cache=false
skip_existing_problems=false
in_example_format="in_{}.txt"
out_example_format="out_{}.txt"
```

また、以下のように提出時にコマンドを実行してその結果を提出することが可能です。C++以外のAC-libraryを自動に展開するような用途で用いることができます。下記の例はNim言語でACLのexpanderを実行しその出力ファイルを提出し、その後ローカルの出力ファイルを削除するという設定です。
なお、C++に関してはAC-libraryがatcoderのジャッジにも搭載されているためこのような設定は不要です。

- `exec_before_submit` 提出前に実行するコマンド
- `submit_filename` exec_before_submitを実行した結果提出するファイルが変わる場合に指定
- `exec_after_submit` 提出後に行う処理

```toml
[submit.nim]
exec_before_submit='rm ./combined.nim | python3 ~/git/Nim-ACL/expander.py main.nim --lib /home/chaemon/git/Nim-ACL/ -s'
exec_after_submit='rm ./combined.nim'
submit_filename='./combined.nim'
```


### カスタムコードジェネレーター
[標準のC++コードジェネレーター](https://github.com/kyuridenamida/atcoder-tools/blob/master/atcodertools/codegen/code_generators/cpp.py)に倣って、
`(CogeGenArgs) -> str(ソースコード)`が型であるような`main`関数を定義した.pyファイルを`code_generator_file`で指定すると、コード生成時にカスタムコードジェネレーターを利用できます。


### ユニバーサルコードジェネレーター
ユニバーサルコードジェネレーターはループ・配列アクセス方法等のいくつかの言語仕様を記述するだけでカスタムコードジェネレーターよりも簡単にコード生成することを意図して作成したジェネレーターです。設定ファイルの`code_generator_toml`で指定します。書き方は以下です。

- *base_indent* 入力部分のインデント数
- *insert_space_around_operators* 入力部分の変数や演算子の間にスペースを入れるかどうかをtrue/falseで指定
- *newline_after_input* 入力部分で入力ごとに空行を入れるかどうかをtrue/falseで指定
- *global_prefix* グローバル変数の宣言時に入れる接頭辞(Javaなどでstaticを指定したりできます)

以下のようにテーブルを定義します。各項目はダブルコーテーションあるいはシングルコーテーションを用いた文字列で指定します。Pythonのformatメソッドに渡されるため、波括弧等の文字を直に書きたい場合はエスケープする必要があります。
テーブルのキーは整数(int), 浮動小数(float), 文字列(str), およびこれら3つを使った1次元配列(seq), 2次元配列(2d_seq)となっています。

- *[index]* ループインデックスの名称を指定します。１重目を`i`, 2重目を`j`で指定してください。省略可能で省略した場合はi, jが指定されます。Perl, PHPなどの言語で$i, $jなどとi, j以外の名前を指定しなければならないとき用のつもりです。
- *[loop]* ループに関することを記述します
    - **header** ループの最初に記述する内容。ループを回すための変数は`{loop_var}`, 回す回数は`{length}`を用いてください。
    - **footer** ループの最後に記述する内容。C++, Javaでは閉じカッコになります。波括弧の場合は`}}`とエスケープする必要があることに注意してください。
- *[type]* タイプ(int, float, str)のタイプについて記述します。例を参照してください。
- *[default]* デフォルトの値について記述します。例を参照してください。注意: TOMLの表記に癖があるようで、ダブルコーテーション2つ(空の文字列)を表記する際にはstr='""'とするとよいようです。"\"\""だとエラーになるようです。
- *[input_func]* int, float, strについて入力時に呼び出す関数を記述します。
- *[arg]* solve関数の引数の記述方法について指定します。`int`, `float`, `str`, `seq`, `2d_seq`について記述してください。`{name}`が変数名, `{type}`が`seq`, `2d_seq`についてベースとなる型です。
- *[actual_arg]* `seq`, `2d_seq`についてsolve関数を呼び出す際の引数の渡し方について記述します。C++などでmoveをつかってメモリを節約したいときなどに指定できます。省略可能で、省略した場合はそのまま渡されます。

複数テストケースの外側ループと`solve`関数の呼び出しは、ユニバーサルコードジェネレーターのTOMLではなくテンプレート側に記述します。
トップレベルの`solve_function`設定は使用しません。`[loop]`は引き続き、配列入力など入力コード内部で生成するループの構文を指定します。

- *[access]* 配列のアクセス方法について記述します。`seq`, `2d_seq`について指定してください。`{name}`で変数名, `{index_i}`, `{index_j}`でインデックス名を指定します。


以下は宣言・確保・入力を行うためのコードを記述します。いくつかを同時に行う方法も指定できます。いずれも一行または複数行に渡る指定が可能でセミコロン等の終端子も(必要な言語では)記述してください。
キーワードとして`{name}`, `{type}`はそれぞれ対象となる変数名、タイプ名で、上記で指定した`{default}`が使えます。また、指定していれば`{input_func}`も使えます。`seq`, `2d_seq`の場合は`{type}`はベースとなる型名になります(`vector<int>`における`int`)のでご注意ください。また、`seq`の長さは`{length}`, `2d_seq`の長さは`{length_i}`, `{length_j}`となっています。

- *[declare]* int, float, str, seq, 2d_seqの宣言方法について記述します。
- *[allocate]* `seq`, `2d_seq`の確保の方法を記述します。
- *[declare_and_allocate]* `seq`, `2d_seq`について宣言と確保を同時に行う方法について記述します。
- *[input]* int, float, strの入力方法について記述します。

以下は入力コードの冗長性を下げる目的で指定するテーブルで省略可能なものです。指定方法についてはPythonの設定を参照してください。

- *[allocate_and_input]* `seq`, `2d_seq`について確保と入力をまとめて行うことができる場合に記述します。省略した場合、上記で指定した確保と入力の方式を複合したものが挿入されます
- *[declare_and_allocate_and_input]* `seq`, `2d_seq`について宣言・確保・入力をまとめて行うことができる場合に記述します。省略した場合、上記で指定した宣言と確保と入力の方式を複合したものが挿入されます

例えばC++での設定方法は以下です。
```toml
base_indent = 1
insert_space_around_operators = false

# global変数宣言時の接頭辞
global_prefix = ""

# ループ
[loop]
header = "for(int {loop_var} = 0 ; {loop_var} < {length} ; {loop_var}++){{"
footer = "}}"

# タイプ
[type]
int = "long long"
float = "long double"
str = "std::string"

# デフォルト値
[default]
int = "0"
float = "0.0"
str = '""'

# 引数
[arg]
int = "long long {name}"
float = "long double {name}"
str = "std::string {name}"
seq = "std::vector<{type}> {name}"
2d_seq = "std::vector<std::vector<{type}>> {name}"

# 引数への渡し方
[actual_arg]
seq = "std::move({name})"
2d_seq = "std::move({name})"

# 配列アクセス
[access]
seq = "{name}[{index}]"
2d_seq = "{name}[{index_i}][{index_j}]"

# 宣言
[declare]
int = "long long {name};"
float = "long double {name};"
str = "std::string {name};"
seq = "std::vector<{type}> {name};"
2d_seq = "std::vector<std::vector<{type}>> {name};"

# 確保
[allocate]
seq = "{name}.assign({length}, {default});"
2d_seq = "{name}.assign({length_i}, std::vector<{type}>({length_j}));"

# 宣言と確保
[declare_and_allocate]
seq = "std::vector<{type}> {name}({length});"
2d_seq = "std::vector<std::vector<{type}>> {name}({length_i}, std::vector<{type}>({length_j}));"

# 入力
[input]
#int = "std::cin >> {name};"
int = "std::scanf(\"%lld\", &{name});"
#float = "std::cin >> {name};"
float = "std::scanf(\"%Lf\", &{name});"
str = "std::cin >> {name};"
```

例えばPythonでの設定方法は以下です。
```toml
base_indent = 1
insert_space_around_operators = true

# global変数宣言時の接頭辞
global_prefix = ""

# インデックス
[index]
i = "i"
j = "j"

# ループ
[loop]
header = "for {loop_var} in range({length}):"
footer = ""

# タイプ
[type]
int = "int"
float = "float"
str = "str"

# デフォルト値
[default]
int = "int()"
float = "float()"
str = "str()"

# 宣言
[declare]
int = ""
float = ""
str = ""
seq = ""
2d_seq = ""

# 確保
[allocate]
seq = "{name} = [{default}] * ({length})"
2d_seq = "{name} = [[{default}] * ({length_j}) for _ in {length_i}]"

# 宣言と確保
[declare_and_allocate]
seq = "{name} = [{default}] * ({length})  # type: \"List[{type}]\""
self.declare_and_allocate_2d_seq = "{name} = [[{default}] * ({length_j}) for _ in {length_i}]  # type: \"List[List[{type}]]\""

# 入力関数
[input_func]
int = "int(next(tokens))"
float = "float(next(tokens))"
str = "next(tokens)"

# 入力
[input]
int = "{name} = {input_func}"
float = "{name} = {input_func}"
str = "{name} = {input_func}"

# 宣言と入力
[declare_and_input]
int = "{name} = {input_func}  # type: int"
float = "{name} = {input_func}  # type: float"
str = "{name} = {input_func}  # type: str"

# 確保と入力
[allocate_and_input]
seq = "{name} = [{input_func} for _ in range({length})]"
2d_seq = "{name} = [[{input_func} for _ in range({length_j})] for _ in range({length_i})]"

# 宣言と確保と入力
[declare_and_allocate_and_input]
seq = "{name} = [{input_func} for _ in range({length})]  # type: \"List[{type}]\""
2d_seq = "{name} = [[{input_func} for _ in range({length_j})] for _ in range({length_i})]  # type: \"List[List[{type}]]\""

# 引数
[arg]
int = "{name}: int"
float = "{name}: float"
str = "{name}: str"
seq = "{name}: \"List[{type}]\""
2d_seq = "{name}: \"List[List[{type}]]\""

# 配列アクセス
[access]
seq = "{name}[{index}]"
2d_seq = "{name}[{index_i}][{index_j}]"
```

## テンプレートの例

`atcoder-tools gen`コマンドに対し`--template`でテンプレートソースコードを指定できます。
テンプレートエンジンの仕様については[jinja2](http://jinja.pocoo.org/docs/2.10/) の公式ドキュメントを参照してください。

### テンプレートに渡される変数

- **prediction_success** 入力形式の推論に成功したとき`True`、失敗したとき`False`
- **multi_case** 複数テストケース形式が検出されたとき`True`
- **input_part** 単一テストケース用の入力コード
- **prefix_input_part** 複数テストケースのループ前に一度だけ実行する入力コード。テストケース数の入力などを含む
- **case_input_part** 各テストケースで実行する入力コード
- **case_count_var** テストケース数を保持する変数名。単一テストケースでは`None`
- **case_loop_var** テストケースのループ変数名。入力変数と衝突しない名前が選ばれる。単一テストケースでは`None`
- **formal_arguments** `solve`関数の型つき引数列。複数テストケースでは1ケース分の引数列
- **actual_arguments** `solve`関数を呼び出す際の型なし引数列。複数テストケースでは1ケース分の引数列
- **global_declaration** グローバル変数の宣言コード
- **global_input_part** グローバル変数へ入力するコード
- **mod** 問題文中に存在するmodの整数値
- **yes_str** 問題文中に存在するyesやpossibleなど、真を表しそうな文字列値
- **no_str** 問題文中に存在するnoやimpossibleなど、偽を表しそうな文字列値

`prediction_success`が`True`のとき、入力形式に関する上記の変数がテンプレートへ渡されます。
単一テストケースでは`input_part`を使用し、複数テストケースでは`prefix_input_part`と`case_input_part`を用いて、外側ループと`solve`関数の呼び出しをテンプレートに記述してください。

### 既存のカスタムテンプレートとの互換性

複数テストケース形式が検出されたにもかかわらず、カスタムテンプレートが`multi_case`を参照していない場合、`prediction_success`は`False`として扱われます。
これは古いテンプレートが先頭の1ケースだけを読み込み、誤ったコードを静かに生成することを防ぐためです。
複数テストケースに対応する場合は、Jinja2テンプレートでは`multi_case`を条件分岐に使用してください。旧形式の`${...}`テンプレートでも`multi_case`を明示的に参照する必要があります。
単一テストケースの生成動作は従来どおりです。

### C++テンプレート例

```c++
#include <bits/stdc++.h>
using namespace std;

{% if mod %}
const long long MOD = {{ mod }};
{% endif %}
{% if yes_str %}
const string YES = "{{ yes_str }}";
{% endif %}
{% if no_str %}
const string NO = "{{ no_str }}";
{% endif %}

{% if prediction_success %}
void solve({{ formal_arguments }}) {

}
{% endif %}

int main() {
    {% if prediction_success %}
    {% if multi_case %}
    {{ prefix_input_part }}
    for (int {{ case_loop_var }} = 0;
         {{ case_loop_var }} < {{ case_count_var }};
         ++{{ case_loop_var }}) {
        {{ case_input_part | replace('\n', '\n        ') }}
        solve({{ actual_arguments }});
    }
    {% else %}
    {{ input_part }}
    solve({{ actual_arguments }});
    {% endif %}
    {% else %}
    // Failed to predict input format
    {% endif %}
    return 0;
}
```

## Contribution

[CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。

## Licence

[MIT](https://github.com/kyuridenamida/ToolsForAtCoder/blob/master/LICENCE)

## Author

[kyuridenamida](https://github.com/kyuridenamida) ([@kyuridenamida](https://twitter.com/kyuridenamida))
