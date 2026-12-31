# claude-plugin

:gb: [English README](README.md)

**実験の言葉で頼めば、Claude がスケジュールを組んで走らせます。** 強化スケジュールを自前のコードで書く代わりに、OperantKit で設計・検査・シミュレーションするよう Claude に教える、Claude Code のプラグインです。

> 切り替え遅延 2 秒の並立 VI 30 秒 VI 60 秒スケジュールを設計して、Method 節を書いて。

特別な書き方は要りません。条件づけ・スケジュール・Method 節の話になると、Claude がプラグインを読み込みます。

- **FR や VI を、その場で書かせない。** 間隔の乱数も切り替え遅延も、試験のある OperantKit に任せるよう指示します。
- **書いたら、必ず検査。** 式が通らなければ、エラーを読んで直し、もう一度検査します。
- **答えに、走らせた数を。** 反応と強化子の回数は、シミュレーションで数えます。
- **分野の言葉で話す。** 「報酬」でなく強化子、「きっかけ」でなく弁別刺激。
- **論文にも、ログにも。** Method 節とスケジュールの行き来も、記録の要約も頼めます。

## 入れる

```bash
pip install operantkit-mcp
claude plugin marketplace add OperantKit/claude-plugin
claude plugin install operantkit@operantkit
claude mcp list
# plugin:operantkit:operantkit: operantkit-mcp  - ✔ Connected
```

サーバには Python 3.11 以上が要ります。最後の行に `ENOENT: Executable not found in $PATH` と出たら、サーバを入れた環境を有効にして、そこから Claude Code を起動してください。

自分から呼ぶときは `/operantkit:operantkit` と打ちます。

### Codex に入れる

Codex も、このリポジトリから同じプラグインを読み込みます。

```bash
pip install operantkit-mcp
codex plugin marketplace add OperantKit/claude-plugin
codex plugin add operantkit@operantkit
codex mcp list
# operantkit  operantkit-mcp  ...  enabled
```

`enabled` は登録されたという意味で、サーバが起動したことは示しません。サーバを入れた環境から Codex を起動してください。

## 頼んだあとに、Claude がすること

| 頼みごと | Claude への指示 | 返るもの |
|---|---|---|
| 切り替え遅延つきの並立スケジュールを | `Conc(VI 30-s, VI 60-s, COD=2-s)` と書いて検査する | 正規の形と、エラーか警告 |
| どれくらい強化子が出る? | 同じ式をシミュレーションする | レバーごとの反応と強化子の回数 |
| Method 節を書いて | 同じ式を文章にする | JEAB の英語か、日本行動分析学会の日本語 |
| この論文の手続きを使いたい | Method 節から式を取り出し、読めなかった部分を自分で読んで補う | 検査を通った式 |

この手順は、すべて読める文章で書いてあります。気に入らなければ、自分の研究室向けに書き換えられます。

| 部品 | 働き |
|---|---|
| [skill](skills/operantkit/SKILL.md) | OperantKit をいつ、どう使うか |
| [早見表](skills/operantkit/reference.md)と[例](skills/operantkit/examples.md) | スケジュールの書き方 |
| [サーバの設定](.mcp.json) | 検査・シミュレーション・分析をする [operantkit-mcp](https://github.com/OperantKit/operantkit-mcp) の起動 |

## 知っておくこと

- プラグインは Claude への指示です。大事な式と数字は、自分でも確かめてください。
- 模擬の被験体は一定の率で反応し、学習しません。分かるのはスケジュールが何を出すかで、動物がどう振る舞うかではありません。
- Claude Code と Codex 以外のアシスタントでは、[operantkit-mcp](https://github.com/OperantKit/operantkit-mcp) を直接登録します。

プラグインを変えたときは、clone した中で `claude plugin validate --strict .` を実行して確かめます。

MIT ライセンスです。[LICENSE](LICENSE) を参照してください。
