# 個人の設定（ひな形）

プラグイン「TIエージェントスキル 基本ルール」のスキルが、作業のたびに読み込む利用者ごとの値を記載する。このひな形を複製し、ファイル名を `personal-settings.md` にして値を記載する。記載したファイルは、AIが作業するフォルダ（Coworkで選んだフォルダ、Claude Codeを起動したフォルダなど）に置くか、内容を、AIが毎回読み込む指示（Claudeのプロジェクトの指示、`CLAUDE.md` など）に記載する。

値が空欄のキーは、値が必要になった時点でAIが利用者に尋ねる。同じキーが会社の設定（`company-settings.md`）にも記載されているときは、会社の設定に従う。

## 設定の値

```yaml
role: ""
preferred_name: ""
stakeholders: []
work_records_dir: ""
preferences: []
connections: []
```

## キーの説明

| キー | 記載する値 | 値を使う場面 |
|---|---|---|
| `role` | 利用者の役職（役員・管理職・一般の社員のいずれかと、役職名） | 社内向けの文書の敬語の水準を、書き手の役職に合わせる（`document-review`） |
| `preferred_name` | AIが利用者を呼ぶときの名前 | 利用者への呼びかけ（`work-process`） |
| `stakeholders` | 業務で文書を送る相手の名前・社内と社外の別・部署または役割 | 文書の宛先が社内か社外かを判断し、敬語の水準と主語の単位を決める（`document-review`） |
| `work_records_dir` | 作業の記録を保存するフォルダ | 作業ごとのフォルダを、このフォルダの中に作成する（`work-records-and-handoff`） |
| `preferences` | 利用者が決めた進め方（報告の書き方・言い換えの追加など） | 各スキルの作法とあわせて適用する |
| `connections` | 利用者が自分で登録したコネクタのうち、名前から組織と環境（本番・サンドボックスなど）が分からないコネクタの名前・組織・環境 | 作業の接続先を決め、確定した接続先のほかの組織のコネクタを使わない（`work-process`。記事 `helpdesk/skill-procedure/ai-work-basics_work-process_connection-targets.md`） |

記載の例を次に示す。

```yaml
role: "管理職（営業部長）"
preferred_name: "山田さん"
stakeholders:
  - name: "佐藤"
    affiliation: "社内"
    department: "営業部"
  - name: "株式会社サンプル商事 鈴木様"
    affiliation: "社外"
    department: "購買部"
work_records_dir: "~/Documents/AIの作業"
preferences:
  - "報告は、結論を先に書く"
connections:
  - connector: "Salesforce (2)"
    organization: "株式会社サンプル"
    environment: "サンドボックス"
```
