# sif-skills

AI を「シゴデキの相棒」（仕事のできる相棒）として働かせるための、Grok Bot 向け Skill 集です。

Skills for Grok Bot that help an AI work like a capable colleague.

Skill も合言葉も日本語で書かれており、日本語での対話を想定しています。Windows の PC で使います。

The Skills and their trigger phrases are written in Japanese and are meant for conversations in Japanese. They run on a Windows PC.

作者 / Author: pokego（[@pokego_ai](https://x.com/pokego_ai)）

この Skill は AI を使って開発したものです。 / These Skills were developed with the help of AI.

---

## 解決したい課題 / Why these Skills exist

AI と長い対話や込み入った作業を進めていると、次のようなズレや手戻りが起きがちです。この Skill 集は、これを抑えるために作りました。

In long or complex work with an AI, things tend to go wrong in the following ways. These Skills were built to keep them in check.

1. 渡した参考資料に、考えを引きずられる。 / It gets anchored on reference material you gave it.
2. 個々の指示をこなすうちに、全体の目的を見失う。 / It loses sight of the overall purpose while carrying out individual instructions.
3. 直前のやり取りに引きずられ、前に決めたことを忘れる。 / It is swayed by the latest exchange and forgets earlier agreements.
4. 指摘しても定着せず、同じ失敗を繰り返す。 / It repeats the same mistakes even after being corrected.
5. 工程をまたぐと、いまどこにいるかを取り違える。 / It loses track of where it stands across stages of work.
6. 自分の結論や「やりました」という報告を、確かめないまま事実として扱う。 / It treats its own conclusions and "done" reports as facts without verifying them.

## 収録している 3 つの Skill / Included Skills

基本となる **SIF** を軸に、書くものを受け手に合わせるアドオン **MTF**、別の Bot へ対話を引き継ぐ **sif-handover** の 3 つです。

**SIF** is the core; **MTF** is an add-on that shapes what the bot writes for whoever will read it; **sif-handover** carries a conversation over to a new bot.

| Skill | 版 / Version | 役割 / What it does | 呼び出し方 / How to activate |
|---|---|---|---|
| `symbiotic-intelligence-framework`（SIF） | 9.3.0-G2.0 | 対話の目的と毎ターンの記録を PC のファイルに残し、判断のたびに目的に照らす。あなたが決めるべきことのときだけ、止まって問う。 / Keeps the purpose of the conversation and a per-turn log as files on your PC, checks each decision against that purpose, and stops to ask only when the decision is yours to make. | 会話の最初に名前で呼ぶ。 / Mention it by name at the start of the conversation. |
| `management-thinking-framework`（MTF） | 3.4.0-G2.0 | 指示書・報告・引継ぎを、受け取る相手が手元の情報だけで次へ進める形に書く。 / Writes instructions, reports and handoffs so the recipient can act using only what they already have. | SIF と一緒に名前で呼ぶ。 / Name it together with SIF. |
| `sif-handover` | 4.1.0-G2.0 | SIF の対話を新しい Bot へ引き継ぐ。新しい Bot は、決まったことを聞き直さずに続きを始める。 / Hands a SIF conversation over to a new bot, which picks up without re-asking what was already settled. | SIF で進めている会話で、引継ぎを頼む。 / Ask for a handover in a conversation running SIF. |

---

## 使い方 / Usage

### 準備 / Setup

- **必要な環境：** Windows の PC で、Grok Bot がフォルダを読み書きできること（Skill は Windows PowerShell の命令でファイルを読み書きします）。

  **Environment:** A Windows PC on which Grok Bot can read and write folders (the Skills read and write files with Windows PowerShell commands).
- **登録：** このページの緑の「Code」ボタン →「Download ZIP」で取得して展開し、中の 3 つのフォルダを PC に置きます。そのうえで、Grok Bot に Skill として登録させます。たとえば、次のように頼みます（中身を Bot に書き写させず、ファイルのまま渡すのがこつです）。

  **Registration:** Download this repository (green "Code" button → "Download ZIP"), unzip it, and put the three folders on your PC. Then have Grok Bot register them as Skills, for example with the request below (the point is to pass the files as they are, not to have the bot retype them).

```text
次の 3 つの SKILL.md を、Skill として登録してください。name と description は各ファイルの頭書きのとおりにし、本文は書き写さずにファイルの中身をそのまま使ってください。
D:\skills\symbiotic-intelligence-framework\SKILL.md
D:\skills\management-thinking-framework\SKILL.md
D:\skills\sif-handover\SKILL.md
```
(English: "Please register these three SKILL.md files as Skills. Use the name and description from each file's front matter, and use the file contents as they are instead of retyping them.")

`D:\skills` は例です。フォルダを置いた場所に書き換えてください。 / `D:\skills` is an example; replace it with where you put the folders.

※登録が終わったら、**新しい Bot を作って**対話を始めてください（登録した直後の Bot の会話では、Skill の一覧に反映されないことがあります）。

*After registration, create a **new bot** to start your conversation (newly registered Skills may not appear in the skill list of the same ongoing conversation).*

### 対話を始める / Start a conversation

会話の最初に、使う Skill の名前と、作業フォルダ（記録を保存する PC のフォルダ）を伝えます。名前で呼ぶまでは働きません。

※安全のため、**大事なファイルが入っていないフォルダ**を指定してください（詳しくは「知っておいてほしいこと」を参照）。

At the start of a conversation, name the Skills and give a working folder (a folder on your PC where records are saved). They do nothing until named.

*For safety, choose a folder that **does not hold important files** (see "Good to know" below).*

```text
このセッションの対話はSIFスキルとMTFスキルを用いて行ってください。作業フォルダは D:\work\project-a です。
```
(English: "Please conduct this conversation using the SIF and MTF skills. The working folder is D:\work\project-a.")

続けて、頼みたいことをふだんの言葉で書きます。目的がまだぼんやりしていても構いません。記録は、作業フォルダの中の `State-S` フォルダに残ります。

Then say what you want in ordinary words; your goal can still be rough. Records are kept in a `State-S` folder inside the working folder.

### 対話の途中で、軌道修正や検証を頼む / Steer or verify along the way

違和感があるときや、一度立ち止まらせたいときに使う合言葉です。日本語のまま使ってください。

Short phrases for when something feels off or you want the bot to pause and re-examine. Use them in Japanese as written.

| 合言葉 / Phrase | 使う場面 / When to use | Bot の動き / What the bot does |
|---|---|---|
| 「筋が悪い」 | 提案の筋が悪いと感じたとき / The proposal feels off | 目的と記録に照らし直し、直前の回答を直す / Re-checks against the purpose and records, and revises its last answer |
| 「方向性がズレている」 | 正しいが、そこではないとき / Correct, but beside the point | 状況の見立てを示し、軌道を直す / States its reading of the situation and corrects course |
| 「批判的視点で」 | 厳しめに評価してほしいとき / You want a tougher evaluation | 弱点と代わりの案を必ず示す / Always gives weaknesses and alternatives |
| 「L3で」「Tensionの閾値を上げて」 | 重要な判断の前に、全面的に検証させたいとき / Full review before a major decision | 目的から外れていないかを先に見て、それから個々の欠陥を洗う / First checks for drift from the purpose, then looks for specific flaws |
| 「現在のSを提示して」 | いまどこまで進んでいるか確かめたいとき / You want to see where things stand | 目的・決まったこと・未解決のことを示す / Shows the purpose, decisions, and open items |
| 「結晶化して」 | 決まったことを、いま整理させたいとき / You want things organized now | 決まったことと宿題の一覧を整え直す / Reorganizes the list of decisions and open items |

### 作者がよく使う依頼文 / Prompts the author uses

**成果物を厳しく検証させたいとき / To have a deliverable reviewed critically**

```text
いちど叩いておきましょう。
Tensionの閾値を上げてください（L3）。
直前の成果物を、あえて批判的な視点（Red Team）で検証してください。まず対話の魂と照らして方向性がずれていないかを確かめ、次に現役の状態と過去の履歴（確定事項・裁定・失敗の型）と突き合わせて、矛盾・問題点・リスク・漏れ・それらしいだけの記述（Vibe）が混じっていないかを洗い出してください。
問題があれば、SIFスキルを用いて本質的な問いから対処を導き、任された範囲で直せるものは直した案を、私の決めたことや範囲を変えるものは選択肢と推薦を示してください。
```
(English: "Raise the bar (L3). Review the last deliverable as a red team, against the purpose of the conversation and the records. Fix what is within your remit; for anything that changes my decisions or the scope, give options and a recommendation.")

**論点を整理して、見解を聞きたいとき / To hear its view**

```text
SIFスキルを用いて本質的な問いから論点を整理したうえで、あなたの見解をお聞かせください。
```
(English: "Using SIF, sort out the issues starting from the essential question, then tell me your view.")

**残す文章を、読む相手のことを考えて書かせたいとき / To have it write for the reader**

```text
記述として残す内容はMTF思考で考えながら書いてください。
```
(English: "Apply MTF thinking to anything you write that is meant to be kept.")

### 新しい Bot へ引き継ぐ / Hand over to a new bot

会話が長くなったら、新しい Bot に引き継げます。まず、いまの Bot で頼みます。

When a conversation gets long, you can hand it over to a new bot. First, in the current bot:

```text
引継ぎスキル（sif-handover）で引継ぎ書を作成してください。
その引継ぎ資料で別セッションを再開していきますので、最後に次セッションのチャットで最初に送るタスクブリーフ（指示文）案をコードブロックで提示してください。
```
(English: "Create a handover document with sif-handover, and finish with a draft of the first message to send in the new session.")

次に、新しい Bot を作り、前の Bot が示した文を送ります。自分で書くなら、次のようにします（「○○」は、前の Bot が作った記録フォルダの名前）。

Then create a new bot and send it the message the previous bot drafted. If you write it yourself, it looks like this ("○○" is the name of the record folder the previous bot created):

```text
このセッションの対話はSIFとMTFで行ってください。作業フォルダは D:\work\project-a です。
前のセッションの続きです。引継ぎスキル（sif-handover）で、State-Sの「○○」にある引継ぎ書から復元してください。
復元したら、このセッションの進め方についての見解を聞かせてください。
```
(English: "Use SIF and MTF. The working folder is D:\work\project-a. This continues the previous session; restore from the handover document in the State-S folder '○○', then tell me how you would proceed.")

### 終える / Finish

SIF は、あなたが終えると伝えるまで、同じ Bot の会話で働き続けます。やめるときは、そう伝えてください。

SIF stays active in the same bot's conversation until you say you are done. To stop, just say so.

---

## 知っておいてほしいこと / Good to know

- **大事なフォルダは使わない：** Bot は PC のコマンドでファイルを読み書きし、作業フォルダの外にも届きます。大事なファイルのあるフォルダは、作業フォルダにしないでください。Bot は、決めた方法でうまくいかないと、頼んでいない回り道をすることがあります。

  **Keep important files out:** The bot reads and writes files with commands on your PC and can reach outside the working folder. Do not use a folder that holds important files. When the agreed method fails, the bot sometimes takes a workaround you did not ask for.
- **個人が育てている Skill です：** 作者が自分の仕事で使いながら育てているもので、第三者の評価は受けていません。長い会話が要約された後の働きなど、十分に試せていない場面があります。

  **A personal project:** The author develops these while using them in their own work; they have not been evaluated by a third party. Some situations, such as after a long conversation is summarized, have not been tested enough.

## License

MIT License（[LICENSE](LICENSE)）
