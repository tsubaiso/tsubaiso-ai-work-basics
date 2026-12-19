# 会社の設定

プラグイン「TIエージェントスキル 基本ルール」のスキルが、作業のたびに読み込む会社の設定の値を記載する。会社がプラグインを自社用に複製して社員へ配布するときに、下の「設定の値」に値を記載する。記載して配布すると、配布を受けた全社員のAIに同じ値が適用される。

値が空欄のキーは、各スキルの既定の作法のまま進める。同じキーが個人の設定にも記載されているときは、この会社の設定に従う。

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
3. 値を記載した `company-settings.md` の全文を利用者に示し、確認を得てから保存する。配布の前に、配布を受ける社員の範囲を利用者に確かめる

公開されているプラグインをそのまま導入した利用者は、このファイルを変更しない。プラグインを新しい版に更新すると、このファイルが上書きされ、変更した値が失われる。会社として決めた値は、AIが毎回読み込む指示（Claudeのプロジェクトの指示、`CLAUDE.md` など）に記載する（記載例は、Knowledgeの記事「AIエージェントの使い方：基本の設定と外部のサービスとの連携」の「指示の記載例」）。
