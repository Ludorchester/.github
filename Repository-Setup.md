# 新しいリポジトリのセキュリティ設定手順

Ludorchester にリポジトリを作ったら、依存関係の警告、API キーなどの検知、デフォルトブランチの保護を確認します。作業する人は、対象リポジトリの管理者権限があるアカウントで GitHub にログインしてください。

## 1. 対象リポジトリを確認する

1. [Ludorchester のリポジトリ一覧](https://github.com/orgs/Ludorchester/repositories)から、設定したいリポジトリを開きます。画面上部に `Ludorchester / リポジトリ名` と表示されていることを確認します。
2. リポジトリ名の近くで、**Public（公開）** か **Private（非公開）** かを確認します。
3. **Code（コード）** タブのブランチ名を押し、一覧で **default** と表示される名前を控えます。例は `main` や `master` です。空のリポジトリでブランチがまだない場合は、最初のコミットを作ったあとに確認します。
4. リポジトリ上部の **Settings（設定）** を開きます。画面幅によっては、タブの右端のメニューに入っています。見つからない場合は、ログイン先と対象リポジトリを確認し、管理者に設定を依頼します。

## 2. 依存関係と脆弱性の通知を設定する

1. 対象リポジトリの **Settings（設定）** を開きます。
2. 左側の **Security and quality（セキュリティと品質）** にある **Advanced Security（高度なセキュリティ）** を開きます。
3. 下の表の上から順に探し、**Enable（有効にする）** が表示されたら押します。**Disable（無効にする）** が表示されている項目は有効です。組織が管理していて操作できない場合は、画面に表示された状態を記録します。

| 画面の項目 | 何ができるか |
| --- | --- |
| **Dependency graph（依存関係グラフ）** | GitHub が認識できるライブラリやパッケージを一覧にします。 |
| **Dependabot alerts（Dependabot アラート）** | GitHub が把握した依存関係に既知の脆弱性が見つかると警告を表示します。 |
| **Dependabot security updates（Dependabot セキュリティ更新）** | 対応する依存関係に修正版があり、更新できる場合に、修正を提案する Pull Request（PR）を作成します。PR の内容を確認してから取り込みます。 |

Unity を使っていても、すべてのパッケージが GitHub に認識されるとは限りません。実際に認識された依存関係は、リポジトリの **Insights（インサイト） → Dependency graph（依存関係グラフ）** で確認します。

[依存関係の確認とセキュリティ更新の手順（GitHub Docs）](https://docs.github.com/en/code-security/getting-started/quickstart-for-securing-your-repository)

## 3. API キーなどの秘密情報を検知する

1. 同じ **Settings → Advanced Security** の画面で、**Secret Protection** の欄を探します。
2. **Secret scanning（シークレットの検出）** の状態を確認します。無効で、追加契約なしで使える場合は有効にします。対応する API キーやトークンなどが見つかると、GitHub に警告が表示されます。
3. **Push protection（プッシュ保護）** が無効で利用できる場合は、横の **Enable（有効にする）** を押します。GitHub が対応する秘密情報を検知した場合、変更を送信する push がブロックされます。

公開リポジトリではこれらの機能を無料で使えます。組織の非公開リポジトリで使うには GitHub Secret Protection のライセンスが必要です。有効化ボタンが押せない、項目が見つからない、または追加契約が表示される場合は、リポジトリ名と画面の表示を Organization の Owner（組織管理者）に共有してください。

[公開・非公開リポジトリのセキュリティ設定（GitHub Docs）](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-security-and-analysis-settings-for-your-repository)

## 4. デフォルトブランチへの強制 push と削除を防ぐ

強制 push はブランチの履歴を上書きできる操作です。デフォルトブランチに対して、強制 push とブランチの削除を制限します。

1. 対象リポジトリの **Settings（設定）** を開きます。
2. 左側の **Code, planning, and automation（コード、計画、自動化）** にある **Rulesets（ルールセット）** を開きます。既存のルールセットでデフォルトブランチに同じ制限が適用されていれば、手順 5 の確認へ進みます。
3. **New ruleset（新しいルールセット） → New branch ruleset（新しいブランチ用ルールセット）** を選びます。
4. 下の項目を設定し、画面下の **Create（作成）** を押します。

| 入力欄 | 設定内容 |
| --- | --- |
| **Ruleset name（名前）** | `Protect default branch` |
| **Enforcement status（適用状態）** | **Active（有効）** |
| **Bypass list（ルールの適用を免除する対象）** | 新規作成時は空欄 |
| **Target branches（対象ブランチ）** | **Add a target（対象を追加） → Include default branch（デフォルトブランチを含める）** |
| **Branch protections / Branch rules（ブランチのルール）** | **Restrict deletions（削除を制限）** と **Block force pushes（強制 push をブロック）** を選びます。最初から選ばれていればそのままにします。 |

GitHub Free の Organization では、公開リポジトリでブランチのルールセットを使えます。組織の非公開リポジトリで使うには GitHub Team 以上が必要です。設定できない場合は理由を記録し、Owner に共有します。

[ルールセットの作成方法と利用条件（GitHub Docs）](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/creating-rulesets-for-a-repository)

## 5. 保存された設定を確認する

1. **Settings → Advanced Security** を開き直し、依存関係グラフ、Dependabot の警告とセキュリティ更新、秘密情報の検出とプッシュ保護の状態を確認します。
2. **Settings → Rulesets** を開き直します。ルールが **Active** で、デフォルトブランチに **Restrict deletions** と **Block force pushes** が適用されていることを確認します。確認は画面表示で行います。
3. 作業を依頼された Issue などに、リポジトリ名、公開範囲、デフォルトブランチ名、確認日、設定できなかった項目と画面に表示された理由を記録します。

Ludorchester の設定例は、[Roll-a-Ball の master を保護するルールセット](https://github.com/Ludorchester/Roll-a-Ball/settings/rules/29104463)です。
