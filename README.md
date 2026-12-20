# 4s_robodesign_Jubilant

2026 ロボット設計製作論 チーム Jubilant の**入口**のリポジトリです。チームが公開しているものの一覧と、開発の約束を置きます。

コードは機能ごとに別のリポジトリに分けています。
**全部をそろえて動かす手順は [robodesign2026_jubilant](https://github.com/2026-robodesign-jubilant/robodesign2026_jubilant) にあります。最初にそちらの README を読んでください。**

## 作ったもの

実用性と親しみやすさを兼ね備えた、多機能なデスクライト型コミュニケーションロボットです。
CRANE-X7 の先端に RealSense D435 とライトを付けて、次のことをします。

- 四隅に ArUco マーカーを印刷した紙（カード）を机に置くと、カメラを紙に正対させ、書かれた英語の文書を Claude で日本語の要点にして、VOICEVOX で読み上げます
- 紙に押印欄があれば、机の置き場から はんこを取り、欄に押して、置き場へ戻します
- 紙が無いまま時間がたつと、うとうとして眠ります（腕の動きとライトの明るさで表します）。カメラの前で手を振ると起きます
- どの動きをいつするかは、ビヘイビアツリー（BT）の木 1 本で決めます

## リポジトリ一覧

すべて Organization [2026-robodesign-jubilant](https://github.com/2026-robodesign-jubilant) にあります。

| リポジトリ | 担当 | 使えるもの | 読むところ |
|---|---|---|---|
| [robodesign2026_jubilant](https://github.com/2026-robodesign-jubilant/robodesign2026_jubilant) | 追従・統合担当 | 全リポジトリのそろえ方（`team.repos`）、Docker、全体を起動する launch、BT の木 | README、[`docs/integration/`](https://github.com/2026-robodesign-jubilant/robodesign2026_jubilant/tree/main/docs/integration)（スキルの一覧・評価・問題と対応の記録） |
| [manipulator_BehaviorTreeController](https://github.com/2026-robodesign-jubilant/manipulator_BehaviorTreeController) | 追従・統合担当 | BT で各スキルを組み合わせて動かす土台。いまあるノードを、BT から呼べるスキルにする手順 | README、`docs/usage.md`、`docs/architecture.md` |
| [aruco_follower](https://github.com/2026-robodesign-jubilant/aruco_follower) | 追従・統合担当 | ArUco マーカーの検出、紙の中心への正対、待機姿勢などのアームのスキル | README、`docs/`（測定結果） |
| [ocr](https://github.com/2026-robodesign-jubilant/ocr) | 読み上げ・はんこ担当 | 紙を真上から見た画像に補正 → Claude で日本語の要点 → VOICEVOX で読み上げ。OCR エンジンの比較結果 | README、`ocr_recognizer/benchmark/RESULTS.md` |
| [stamp](https://github.com/2026-robodesign-jubilant/stamp) | 読み上げ・はんこ担当 | 押印欄を探す、はんこを置き場から取る・押す・戻す（2024 年度 P班 `crane_x7_stamp` が土台） | README |
| [crane-x7-sleep-model](https://github.com/2026-robodesign-jubilant/crane-x7-sleep-model) | 眠気担当 | 眠気の計算、眠気モーション、手振りで起きる、ライトの明るさ | README、`src/arm_control/` の資料。**チームで使っているのはブランチ `feat/wave-realsense-ros`** |
| [hardware](https://github.com/2026-robodesign-jubilant/hardware) | ライト担当 | カメラとライトを先端に固定する部品（CAD・STL） | README |
| [micon_for_light](https://github.com/2026-robodesign-jubilant/micon_for_light) | ライト担当 | ライトを光らせるマイコンのプログラム | README |
| このリポジトリ | 全員 | この一覧と、開発の約束（下の「毎回の開発の流れ」） | ― |

CRANE-X7 本体は rt-net 公式の [crane_x7_ros](https://github.com/rt-net/crane_x7_ros) と [crane_x7_description](https://github.com/rt-net/crane_x7_description) を使います。
版は robodesign2026_jubilant の `team.repos` で 1 回だけ決めます。自分のリポジトリにコピーして入れないでください（同じパッケージが 2 つあると colcon がビルドを止めます）。

## いまの状態（2026-12-20）

| 段階 | 状態 |
|---|---|
| 各リポジトリを単体で動かす | できている。確かめた内容と日付は、各リポジトリの README にあります |
| 全員のスキルを 1 本の木につなぐ | できている（2026-12-19）。ロボット無しの模擬で、紙 1 枚の流れ（正対 → 読む → 読み上げ → 押印）と、眠る・起きるが通ります |
| 実機で全体を通す | 2026-12-19 の時点では、まだ通っていません。実機では、スキルを 1 つずつ確かめている段階です |

評価の結果は [full_flow_evaluation.md](https://github.com/2026-robodesign-jubilant/robodesign2026_jubilant/blob/main/docs/integration/full_flow_evaluation.md)、
残っている問題と対応は [issue_log.md](https://github.com/2026-robodesign-jubilant/robodesign2026_jubilant/blob/main/docs/integration/issue_log.md) にあります。

## つないでみて分かったこと（来年度の人へ）

各自のパッケージは単体で動きましたが、最後にそれらをつなぐところで詰まりました。

| つないで初めて見つかったこと | 対応 | 記録 |
|---|---|---|
| 腕の動かし方が 3 通りあった（MoveItPy・`MoveGroupInterface`・関節の軌道を直接送る） | 経路の計画・実行・検証は、1 つの move_group に頼むと決めた。軌道を直接送ってよい条件も決めた | [統合の約束](https://github.com/2026-robodesign-jubilant/robodesign2026_jubilant/blob/main/docs/integration/README.md) |
| 腕の計画（MoveIt）が二重に起動した（MoveItPy は、ノードの中に MoveIt をもう 1 つ持つ） | MoveItPy をやめ、共有の move_group を使う | [aruco_follower の README](https://github.com/2026-robodesign-jubilant/aruco_follower#アームの動かし方move_group) |
| 同じ名前のカメラ・紙の位置（TF）を、2 つのノードが出していた | 出すノードを 1 つに決め、もう一方は出さない設定にした | [issue_log.md](https://github.com/2026-robodesign-jubilant/robodesign2026_jubilant/blob/main/docs/integration/issue_log.md) の 5 |
| 受け渡すデータの型が合っていなかった（眠気が Float32、木が読むのは Float64） | 間に、型を移すノードを入れた | [full_flow_evaluation.md](https://github.com/2026-robodesign-jubilant/robodesign2026_jubilant/blob/main/docs/integration/full_flow_evaluation.md) |

リポジトリの履歴で見ると、4 人がそれぞれ作り始めたのが 9 月末、つなぐ土台（BT）に着手したのが 11 月 16 日、
全員のスキルを 1 本の木につないだのが発表 2 日前の 12 月 19 日でした。

**反省：作り始める前に、つなぎ方を決めておく。** 決めておくとよかったのは次の 3 つです。

- 腕の動かし方（誰が MoveIt を起動し、各パッケージはどの口から頼むか）
- データの受け渡し方と型（トピック・TF の名前と、誰が出すか）
- 起動のしかた（ロボットとカメラを誰が起動し、各パッケージは何を起動しないか）

今年度から生成 AI の全面的な利用が認められ、1 人で 1 つのパッケージを作れるようになりました。
その分、難しいところは「作る」から「つなぐ」に移ります。同じ形で進める班は、先に統合の形を決めてから作り始めることをすすめます。

## 開発環境

- Ubuntu 24.04（Pop!_OS 可）＋ **ROS 2 Jazzy**
- 全体を動かすときは Docker（robodesign2026_jubilant の README）
- `git`、`python3-vcstool`（`vcs` コマンド。無ければ `sudo apt install python3-vcstool`）

## 全員分のコードを手元にそろえる

手順は [robodesign2026_jubilant の README](https://github.com/2026-robodesign-jubilant/robodesign2026_jubilant#セットアップ初回のみ) に移りました（`team.repos` と Docker）。

- 1 つのリポジトリだけ使いたいときは、そのリポジトリの README の手順で動きます
- このリポジトリの [`jubilant.repos`](jubilant.repos) は 2026-11-16 時点の一覧（ocr と stamp だけ）で、いまは使いません

初めて git を使う人は、最初に名前とメールを設定しておきます（コミットに記録されます）。

```bash
git config --global user.name  "あなたの名前"
git config --global user.email "あなたのメール"
```

## 自分のリポジトリを作ったら

1. Organization の中に作る（https://github.com/organizations/2026-robodesign-jubilant/repositories/new）
2. README と LICENSE を置く（何ができるか・どう動かすか・どこまで確かめたか）
3. robodesign2026_jubilant の `team.repos` に 1 項目足して PR を出す
4. このリポジトリの「リポジトリ一覧」に 1 行足して PR を出す

## 毎回の開発の流れ（GitHub 初心者向け・ここが一番大事）

ルール: **`main` ブランチで直接作業しない。** 自分用の「ブランチ」を切って作業し、
できたら「プルリクエスト(PR)」で `main` に取り込みます。

```bash
# 1. 最新を取り込む（他の人の変更を反映）
git checkout main
git pull

# 2. 作業用ブランチを main から切る（名前は 種類/内容 が分かりやすい）
git checkout -b feat/my-change

# 3. ファイルを編集したら、変更を記録(commit)する
git add <変更したファイル>        # 例: git add ocr_recognizer/
git commit -m "何をしたかの説明"

# 4. GitHub に自分のブランチを上げる(push)
git push -u origin feat/my-change
```

5. ブラウザで GitHub のリポジトリを開くと「Compare & pull request」ボタンが出るので、
   それを押して **Pull Request** を作成。他のメンバーが確認してから `main` に Merge します。

用語メモ:
- **commit** … 変更の「セーブポイント」を作ること（まだ自分の PC の中だけ）
- **push** … セーブした変更を GitHub に送ること
- **Pull Request (PR)** … 「この変更を main に入れていい？」とチームに出す提案

## コミットしてはいけないもの（設定済み）

次のものは `.gitignore` で除外済みなので、`git add` しても上がりません（各リポジトリにも同じ設定を入れてください）（上げると壊れる・肥大するため）。

- `build/` `install/` `log/` … colcon が自動生成する
- `.venv/` `__pycache__/` … Python の仮想環境・中間ファイル
- `target/` … Rust（cargo）のビルド結果
- `*.wav` … VOICEVOX で作った音声ファイル

**API キーは絶対にコミットしない。** コードには書かず、環境変数（`ANTHROPIC_API_KEY` など）から読む。

## 困ったとき

- **push したら main に拒否された** → ルール通りです。ブランチを切ってから push し、PR で取り込みましょう。
- **他の人の変更とぶつかった(conflict)** → 慌てず `git pull` してから落ち着いて解消。分からなければチームで相談。
