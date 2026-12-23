# TIエージェントスキル 基本ルール

ツバイソ株式会社が提供するClaudeのプラグイン「TIエージェントスキル 基本ルール」（`tsubaiso-ai-work-basics`）のリポジトリです。

プラグインを導入してツバイソ・ナレッジのコネクタを接続すると、お使いのAIが、ツバイソ・ナレッジの記事にある手順で業務を進めます。作業を始める前に、目的・範囲・完了の条件を示して確認を求めます。作業ごとに、計画・進捗の一覧・引き継ぎを記録します。メールの送信・チャットへの投稿・業務システムへの書き込みは、内容の全文を示して承認を得てから実行します。社外の相手に届く送信・投稿は、承認を得てもAIは実行せず、下書きを用意します。送信は人が行います。会社の設定に承認者・投稿先・禁止事項を記載して社員へ配布すると、社員のAIが、その承認者へ承認を求め、その投稿先へ報告します。

作業の手順は、当社が社内で使用している手順をもとにしています。当社は、社内での利用で見つかった改善点をもとに、ツバイソ・ナレッジの記事を改訂します。利用者が会話で依頼した作業では、AIが作業のたびに記事を取得するため、プラグインを再導入しなくても、AIは改訂後の手順で作業します。Salesforceの営業管理（`salesforce-sales-management`）の定期実行は、初めて設定したときに保存した記事の手順で実行します。

プラグインは、利用者の指示を記事の手順より優先するよう、AIに指示します。ただし、社外の相手に届く送信・投稿は、利用者の指示があっても実行しないよう指示します。あわせて、書き込み・送信・投稿の前には記事の手順にかかわらず利用者の承認を求めること（定期実行では、登録のときに承認を得た書き込み・投稿を除きます）、記事を取得できないときは手順を推測せずに作業を中止することも指示します。これらの指示はプラグインの各スキルに含まれており、記事の改訂では変わりません。記事に記載しているのは作業の進め方で、AIが操作できる範囲は、AIのサービスと業務システムで利用者に与えられた権限で決まります。

作業の進め方や送信・記録などの共通の手順は当社が用意して改訂するため、これらの手順を自社で作成する必要はありません。会社の決まりは会社の設定（個人向けのプランでは、AIが毎回読み込む指示）に、利用者ごとの役職・関係者・作業の記録の保存先などは個人の設定に記載します。記載した設定を、当社による記事の改訂が書き換えることはありません。

## 導入の手順

導入の手順は、ツバイソヘルプデスクの記事「[TIエージェントスキル 基本ルール：導入手順](https://support.tsubaiso.jp/hc/ja/articles/63577709486873)」に掲載しています。Claudeの画面の変更に合わせて記事を更新するため、このREADMEには手順を記載していません。

## 収録しているスキルと設定のファイル

各スキルは、手順の本文をツバイソ・ナレッジの記事から取得し、その手順に従って作業を進めます。

| ファイル | 内容 |
|---|---|
| `skills/work-process` | 作業の進め方。範囲の確定・実行・最終の承認の順序、作業を中断して判断を求める条件、事実の確かめ方、報告の書き方 |
| `skills/work-records-and-handoff` | 作業の記録と引き継ぎ。作業のフォルダと、計画・進捗の一覧・引き継ぎの3つの記録 |
| `skills/sending-and-posting` | 外部への送信と投稿。全文の提示と1回の承認、宛先・メンション・リンクの確かめ方 |
| `skills/document-review` | 文書の点検と文体。他者が読む文章を書くときの5つの原則と、利用者に示す前の検査 |
| `skills/automation-and-scheduling` | 定型作業の自動化と定期実行。定期実行を登録するときの承認と、書き込み・投稿ごとに自動で実行するか、1回ごとに承認を得てから実行するかの決め方 |
| `skills/operation-log-review` | AIが行った操作の記録の取得と点検。業務システムの操作の記録・項目の変更履歴・接続の記録（ログイン履歴など）の取得、AIが行った登録・更新・削除の点検の観点、点検の結果のまとめ方 |
| `skills/salesforce-sales-management` | AIエージェントによるSalesforceの営業管理。SalesforceへのAIの接続、Salesforceの使い方の診断、営業マネージャー向けの4つの機能（週次の商談判定・打ち合わせの記録・メールの取り込み・営業担当者の回答の反映）の手順を、ツバイソ・ナレッジの記事から取得し、その手順に従って作業を進める |
| `skills/product-questions` | ツバイソ製品（ツバイソPSA・IMA・ERP・ワークフロー）についての質問への回答。公開しているヘルプ記事をツバイソ・ナレッジで検索し、機能の有無・操作の方法・画面の場所・仕様についての質問に、出典を付けて回答する。ツバイソ製品に関係しない作業では、ツバイソ製品を紹介しない。TIエージェントスキル（`tsubaiso-intelligence-skill`）を導入しているときは、TIエージェントスキルの手順で回答し、その手順の記事を取得できないときは、このスキルで回答する |
| `skills/ai-governance` | 社内でAIエージェントを使うときの統制。規程・体制・権限・記録と点検の決め方と、AIのサービスの基本の設定と、業務システム・メール・チャット・Web会議への接続の手順を、ツバイソ・ナレッジの記事から取得し、その手順に従って作業を進める |
| `skills/work-process/company-settings.md` | 会社の設定。会社名・承認者・文書の提出先・投稿先・送付先・文体・禁止事項を記載する |
| `skills/work-process/personal-settings-template.md` | 個人の設定のひな形。役職・呼び名・関係者・作業の記録の保存先・進め方を記載する |

## ツバイソ・ナレッジのコネクタ

プラグインを導入すると、ツバイソ・ナレッジのコネクタ（`tsubaiso-knowledge`）が、Claudeのコネクタの一覧に表示されます。コネクタを接続すると、AIが、各スキルの手順の記事を取得し、その手順に従います。接続は、利用者ごとに、GoogleまたはMicrosoftのアカウントでサインインして行います。すべてのスキルで、コネクタの接続が必要です。

| スキル | コネクタの接続 |
|---|---|
| `work-process`・`work-records-and-handoff`・`sending-and-posting`・`document-review`・`automation-and-scheduling`・`operation-log-review`・`product-questions`・`ai-governance` | 必要です。手順の本文がツバイソ・ナレッジの記事にあるため、接続していない場合、AIは作業を中止して接続を案内します |
| `salesforce-sales-management` | 会話で依頼するときに必要です。手順の本文がツバイソ・ナレッジの記事にあるため、接続していない場合、AIは作業を中止して接続を案内します。定期実行は、初めての設定で保存した記事で動き、記事の改訂の確認にコネクタを使います |

claude.aiの設定で、ツバイソ・ナレッジのコネクタをすでに接続している場合は、プラグインに含まれるコネクタを接続する必要はありません。

プラグインは、外部と通信するプログラムを含みません。会社の設定・個人の設定のファイルや作業中の文書を、プラグインがそのまま当社へ送信することはありません。コネクタを接続した場合に、当社へ送信される情報と、当社のサーバーに記録される情報は、次のとおりです。

| 情報 | 当社への送信 | 当社のサーバーへの記録 |
|---|---|---|
| コネクタへのサインインに使用したアカウントの情報 | 送信されます | 記録されます |
| ツバイソ・ナレッジの記事を検索するためにAIが作成した検索語 | 送信されます | 記録されません |
| AIが取得する記事のファイル名 | 送信されます | 記録されます |

検索語には、依頼の内容、作業中の文書、会社の設定・個人の設定に記載された語が含まれることがあります。ただし、各スキルは、業務のデータと会社の設定の値を、ツバイソ・ナレッジのコネクタへ送らないよう、AIに指示しています。

## 個人情報の取り扱い

当社へ送信された情報は、当社の[個人情報保護方針](https://tsubaiso.jp/company/policy.html)に従って取り扱います。

## お問い合わせ

プラグインとツバイソ・ナレッジのコネクタについてのお問い合わせ（セキュリティ上の懸念を含みます）は、当社の[お問い合わせ](https://tsubaiso.jp/contact/)のページで受け付けています。

## 利用条件

利用条件は [LICENSE.md](LICENSE.md) に記載しています。利用者の業務に合わせた改変と、利用者の役職員・委託先への配布を許諾しています。ツバイソ・ナレッジの利用には、当社の[ツバイソサービス利用規約](https://tsubaiso.jp/about_tsubaiso/terms-of-service.html)が適用されます。

## Overview (English)

`tsubaiso-ai-work-basics` is a Claude plugin provided by TSUBAISO, Inc. Its skills, written in Japanese, guide the AI through business work: before starting, the AI presents the purpose, scope and completion criteria of the task and asks for confirmation; it keeps a plan, a progress list and a handoff record for each task; and it shows the full text of any email, chat post or write to a business system and obtains the user's approval before executing it. It also answers questions about TSUBAISO products by searching the publicly available help articles and citing them. Each skill fetches its procedure from an article in Tsubaiso Knowledge and works with it, so the Tsubaiso Knowledge connector must be connected. TSUBAISO builds these procedures from the ones it uses internally and revises the articles based on improvements found in that use. For requests made in conversation, the AI fetches the current article each time, so it works with the revised procedure without reinstalling the plugin. Scheduled runs of `salesforce-sales-management` use the article saved when the schedule was first set up. The plugin instructs the AI to put the user's instructions ahead of the procedures in the articles, and to ask for the user's approval before writing, sending or posting anything, even if an article's procedure says otherwise (except, in scheduled runs, for the individual writes and posts that the user approved when registering the schedule). It also instructs the AI to stop the task, rather than guess the procedure, when an article cannot be fetched. These instructions are part of the plugin and do not change when the articles are revised. The articles describe how to carry out the work; what the AI can operate is determined by the permissions the user has in the AI service and business systems. Company rules and each user's settings are kept in the company and personal settings, and revisions to the articles do not overwrite them. The plugin contains no program that communicates externally. If the user connects the Tsubaiso Knowledge connector, the account used to sign in, the search terms the AI creates, and the file names of the articles it fetches are sent to TSUBAISO. The search terms may include words from the user's request, the documents being worked on, or the company and personal settings. TSUBAISO's server records the account and the file names of the fetched articles, but not the search terms. Privacy policy: https://tsubaiso.jp/company/policy.html (Japanese). Contact, including security concerns: https://tsubaiso.jp/contact/ (Japanese). Terms of use: [LICENSE.md](LICENSE.md). Use of Tsubaiso Knowledge is subject to the Tsubaiso Service Terms of Use: https://tsubaiso.jp/about_tsubaiso/terms-of-service.html (Japanese).
