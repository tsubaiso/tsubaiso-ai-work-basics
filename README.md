# ツバイソのAIエージェント業務の基本

ツバイソ株式会社が提供するClaudeのプラグイン「ツバイソのAIエージェント業務の基本」（`tsubaiso-ai-work-basics`）のリポジトリです。

プラグインを導入すると、お使いのAIが、プラグインに含まれる手順（スキル）に従って業務を進めます。作業を始める前に、目的・範囲・完了の条件を示して確認を求めます。作業ごとに、計画・進捗の一覧・引き継ぎを記録します。メールの送信・チャットへの投稿・業務システムへの書き込みは、内容の全文を示して承認を得てから実行します。会社の設定に承認者・投稿先・禁止事項を記載して社員へ配布すると、社員のAIが、その承認者へ承認を求め、その投稿先へ報告します。

## 導入の手順

導入の手順は、ツバイソヘルプデスクの記事「[ツバイソのAIエージェント業務の基本：導入手順](https://support.tsubaiso.jp/hc/ja/articles/63577709486873)」に掲載しています。Claudeの画面の変更に合わせて記事を更新するため、このREADMEには手順を記載していません。

## 収録しているスキルと設定のファイル

| ファイル | 内容 |
|---|---|
| `skills/work-process` | 作業の進め方。範囲の確定・実行・最終の承認の順序、作業を中断して判断を求める条件、事実の確かめ方、報告の書き方 |
| `skills/work-records-and-handoff` | 作業の記録と引き継ぎ。作業のフォルダと、計画・進捗の一覧・引き継ぎの3つの記録 |
| `skills/sending-and-posting` | 外部への送信と投稿。全文の提示と1回の承認、宛先・メンション・リンクの確かめ方 |
| `skills/document-review` | 文書の点検と文体。敬語の水準・話し言葉・曖昧な語・根拠・呼び名の揺れの点検 |
| `skills/automation-and-scheduling` | 定型作業の自動化と定期実行。定期実行を登録するときの承認と、書き込み・投稿ごとに自動で実行するか、1回ごとに承認を得てから実行するかの決め方 |
| `skills/operation-log-review` | AIが行った操作の記録の取得と点検。業務システムの操作の記録・項目の変更履歴・接続の記録（ログイン履歴など）の取得、AIが行った登録・更新・削除の点検の観点、点検の結果のまとめ方 |
| `skills/work-process/company-settings.md` | 会社の設定。会社名・承認者・文書の提出先・投稿先・送付先・文体・禁止事項を記載する |
| `skills/work-process/personal-settings-template.md` | 個人の設定のひな形。役職・呼び名・関係者・作業の記録の保存先・進め方を記載する |

## ツバイソ・ナレッジのコネクタ

プラグインを導入すると、ツバイソ・ナレッジのコネクタ（`tsubaiso-knowledge`）が、Claudeのコネクタの一覧に表示されます。コネクタを接続すると、AIが、社内でAIエージェントを使うときの統制の進め方などの記事を検索して参照します。接続は、利用者ごとに、GoogleまたはMicrosoftのアカウントでサインインして行います。コネクタの接続は任意です。接続しない場合も、AIはスキルに従って作業を進めます。

プラグインは、外部と通信するプログラムを含みません。会社の設定・個人の設定のファイルや作業中の文書を、プラグインがそのまま当社へ送信することはありません。コネクタを接続した場合に、当社へ送信される情報と、当社のサーバーに記録される情報は、次のとおりです。

| 情報 | 当社への送信 | 当社のサーバーへの記録 |
|---|---|---|
| コネクタへのサインインに使用したアカウントの情報 | 送信されます | 記録されます |
| ツバイソ・ナレッジの記事を検索するためにAIが作成した検索語 | 送信されます | 記録されません |
| AIが取得する記事のファイル名 | 送信されます | 記録されます |

検索語には、依頼の内容、作業中の文書、会社の設定・個人の設定に記載された語が含まれることがあります。

## 個人情報の取り扱い

当社へ送信された情報は、当社の[個人情報保護方針](https://tsubaiso.jp/company/policy.html)に従って取り扱います。

## お問い合わせ

プラグインとツバイソ・ナレッジのコネクタについてのお問い合わせ（セキュリティ上の懸念を含みます）は、当社の[お問い合わせ](https://tsubaiso.jp/contact/)のページで受け付けています。

## 利用条件

利用条件は [LICENSE.md](LICENSE.md) に記載しています。利用者の業務に合わせた改変と、利用者の役職員・委託先への配布を許諾しています。ツバイソ・ナレッジの利用には、当社の[ツバイソサービス利用規約](https://tsubaiso.jp/about_tsubaiso/terms-of-service.html)が適用されます。

## Overview (English)

`tsubaiso-ai-work-basics` is a Claude plugin provided by TSUBAISO, Inc. Its skills, written in Japanese, guide the AI through business work: before starting, the AI presents the purpose, scope and completion criteria of the task and asks for confirmation; it keeps a plan, a progress list and a handoff record for each task; and it shows the full text of any email, chat post or write to a business system and obtains the user's approval before executing it. With the Tsubaiso Knowledge connector connected, the AI also searches and refers to its articles, such as how to govern the use of AI agents in a company. The plugin contains no program that communicates externally. If the user connects the Tsubaiso Knowledge connector, the account used to sign in, the search terms the AI creates, and the file names of the articles it fetches are sent to TSUBAISO. The search terms may include words from the user's request, the documents being worked on, or the company and personal settings. TSUBAISO's server records the account and the file names of the fetched articles, but not the search terms. Privacy policy: https://tsubaiso.jp/company/policy.html (Japanese). Contact, including security concerns: https://tsubaiso.jp/contact/ (Japanese). Terms of use: [LICENSE.md](LICENSE.md). Use of Tsubaiso Knowledge is subject to the Tsubaiso Service Terms of Use: https://tsubaiso.jp/about_tsubaiso/terms-of-service.html (Japanese).
