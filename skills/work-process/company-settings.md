# 会社の設定

プラグイン「TIエージェントスキル 基本ルール」のスキルが、作業のたびに読み込む会社の設定の値を記載する。会社は、このファイルを複製し、複製したファイルに値を記載する。値を記載したファイルを原本として、会社の共有フォルダに保存する。原本の値を社員のAIに適用する方法は、AIのサービスによって異なる（下の「値を記載する手順」の手順4）。

このファイルの値が空欄のキーは、AIが毎回読み込む指示（Claudeの「組織の指示」など）に記載された会社の設定の値を使う。その指示にも値が記載されていないキーは、各スキルの既定の作法のまま進める。同じキーが個人の設定にも記載されているときは、会社の設定の値に従う。

## 設定の値

```yaml
company_name: ""
approvers: []
submission_destinations: []
post_channels: []
send_destinations: []
writing_style: ""
prohibited_actions: []
connections: []
```

## キーの説明

| キー | 記載する値 | 値を使う場面 | 値の決め方 |
|---|---|---|---|
| `company_name` | 自社の正式な会社名 | 文書に書く自社の会社名を、この値と照合する（`work-process`） | 利用者に尋ねる |
| `approvers` | 操作の種類ごとの承認者（役職または氏名） | 次の承認を、この承認者から得る：最終の承認、定期実行の書き込み・投稿を自動で実行するかの決定（`work-process`・`automation-and-scheduling`） | Knowledgeの記事「社内でAIエージェントを使うときの統制の進め方」の節「承認の時点を決める」の推奨を元に、利用者が決める |
| `submission_destinations` | 文書の種類ごとの提出先（共有のフォルダ・業務システムのURLなど） | 他の社員に見せる文書をこの提出先に置き、置いた場所を相手に伝える（`work-process`） | 利用者に尋ねる |
| `post_channels` | 作業の種類ごとの、報告と承認の依頼を投稿するチャンネル（サービスの名前とチャンネルのID） | 投稿先を、この値に従って決める（`sending-and-posting`） | 同じ記事の節「任せる作業を決める」の推奨を元に、利用者が決める |
| `send_destinations` | 用途ごとのメールの送付先（アドレス） | メールの送付先を、この値に従って決める（`sending-and-posting`） | 利用者に尋ねる |
| `writing_style` | 文書の文体（です・ます調など）と、言い換えの追加・削除 | 他者が読む文書に、この文体を適用する（`document-review`） | 利用者に尋ねる |
| `prohibited_actions` | AIに行わせない操作 | 範囲内の作業であっても、この操作は実行しない。送信・投稿の前に、その内容に、禁止事項に当たる内容が含まれないことを確かめる（`work-process`・`sending-and-posting`） | 同じ記事の節「任せる作業を決める」の推奨を元に、利用者が決める |
| `connections` | 会社で登録したコネクタのうち、名前から組織と環境（本番・サンドボックスなど）が分からないコネクタの名前・組織・環境 | 作業の接続先を決め、確定した接続先のほかの組織のコネクタを使わない（`work-process`。記事 `helpdesk/skill-procedure/ai-work-basics_work-process_connection-targets.md`） | 利用者に尋ねる。コネクタの名前に組織と環境を含めて登録し直せば、記載は不要である |

記載の例を次に示す。

```yaml
company_name: "株式会社サンプル"
approvers:
  - operation: "社外への文書の送付"
    approver: "営業部長"
  - operation: "業務システムのレコードの一括の更新"
    approver: "管理部長"
submission_destinations:
  - document: "提案書"
    destination: "共有のフォルダ「営業/提案書」のURL"
post_channels:
  - work: "営業の報告"
    channel: "Slack #営業の報告（ID: C0123456789）"
send_destinations:
  - purpose: "請求書の送付"
    destination: "keiri@example.co.jp"
writing_style: "です・ます調"
prohibited_actions:
  - "顧客への直接の送信"
  - "業務システムのレコードの削除"
connections:
  - connector: "Salesforce"
    organization: "株式会社サンプル"
    environment: "本番"
  - connector: "会計システム"
    organization: "株式会社サンプル販売（子会社）"
    environment: "本番"
```

## 値を記載する手順

利用者が会社の設定の値の記載や変更を依頼したときは、次の順に進める。

1. `company_name`・`submission_destinations`・`send_destinations`・`writing_style`・`connections` は、利用者に値を尋ねる
2. `approvers`・`post_channels`・`prohibited_actions` は、会社の規程で決めた値があるかを利用者に尋ね、あればその値を記載する。決めた値が無いときは、上の表の「値の決め方」に挙げた記事の節を読み、その節の推奨を利用者に示す。値は利用者が決める
3. 値を記載した `company-settings.md` の全文を利用者に示し、確認を得てから、ファイルとして利用者に渡す。利用者は、そのファイルを原本として会社の共有フォルダに保存する。値を変更するときは、原本を変更する
4. 原本の値を社員のAIに適用する方法を、利用者に案内する。適用の前に、対象の社員の範囲を利用者に確かめる。操作の手順は、ツバイソヘルプデスクの記事「[TIエージェントスキル 基本ルール：導入手順](https://support.tsubaiso.jp/hc/ja/articles/63577709486873)」に掲載している

| AIのサービス | 適用する方法 |
|---|---|
| Claude（組織向けプラン） | 導入手順の記事の「手順5で貼り付ける文」と、原本の「設定の値」に記載した値を、「組織の指示」に貼り付ける |
| ChatGPT・Microsoft 365 Copilot（組織向けプラン） | 配布するZIPファイルの中の `company-settings.md` を、原本に置き換える。プラグインを新しい版に更新するときも、配布の前に置き換える |
| 個人向けプラン | プラグインの利用者それぞれが、AIが毎回読み込む指示（Claudeのプロジェクトの指示、`CLAUDE.md` など）に値を記載する（記載例は、Knowledgeの記事「AIエージェントの使い方：基本の設定と外部のサービスとの連携」の「指示の記載例」） |

配布用リポジトリからプラグインを配布している会社では、リポジトリの中の `company-settings.md` を原本とし、手順3で確認を得たあと、そのファイルを変更する。

導入済みのプラグインの中の `company-settings.md` は変更しない。プラグインを新しい版に更新すると、このファイルが上書きされ、変更した値が失われる。
