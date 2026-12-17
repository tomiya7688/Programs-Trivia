# GitHubのパッケージ防御がPyPIに来たんだぜ！ Pythonの依存関係も入口で止めるぜ！

- **掲載日**: 2026-12-17
- **主な出来事**: 2026-12-14
- **区分**: Tech News / セキュリティ・開発基盤

## おいおい、`pip install`の手前に防波堤を置くんだぜ！

2026年12月14日、GitHubは **Package firewallがPyPIのPythonパッケージに対応**したと発表したんだぜ。これまではnpm向けだった企業用ポリシーを、Pythonの依存パッケージにも適用できるようになったんだぜ。

これは**GitHub Enterprise Cloud向けのパブリックプレビュー**で、プレビュー中は無料なんだぜ。**一般のGitHub個人アカウントで自動的にすべてのpipが保護される機能ではない**んだぜ。

### 何をブロックできるんだぜ？

GitHubの公式発表では、次のポリシーを設定できるんだぜ。

- **既知のマルウェア**が報告されたパッケージ
- 設定した**重大度以上の脆弱性**を含むパッケージ
- 公開後の経過日数が足りない**新しすぎるパッケージ**
- **attestation（来歴証明）の格下げ**に該当するパッケージ

管理者は特定のパッケージを許可・拒否し、例外申請も管理できるんだぜ。

### どうやって動くんだぜ？

通常の`pip`はPyPIへパッケージを取得しに行くんだぜ。Package firewallでは、**会社ごとのファイアウォール用インデックスURLを指定**して、パッケージの取得を中継するんだぜ。

~~~text
pip / Poetry / uv
       ↓
企業用Package firewallのURL
       ↓
GitHubが企業ポリシーに照合
       ↓
許可ならパッケージ取得 / 違反ならブロック
~~~

GitHub Docsには**pip、Poetry、uv**の設定例が用意されているぜ。ただし、`extra-index-url`や直接のGit URLなど、**別の取得経路が残っているとファイアウォールを迂回できる**んだぜ。だから設定を統一する必要があるぜ。

### これで依存関係が全部安全なんだぜ？

**いや、そこは別問題なんだぜ！**

既知の脆弱性やマルウェア情報を使った防御だから、**未知の攻撃を100%見抜く保証はない**んだぜ。企業側で対象のリポジトリやCIをこのエンドポイントへ設定しない限り、そこでの取得を検査できないんだぜ。

認証用トークンは安全なCIシークレットなどで管理し、設定ファイルやリポジトリへ平文で書き込まないんだぜ。

**「Pythonのパッケージをインストールするんだぜ！」→「その前に危険な依存関係をチェックするんだぜ！」**

### Sources

- [GitHub Changelog（2026-12-14）：Package firewall now supports Python packages](https://github.blog/changelog/2026-12-14-package-firewall-now-supports-pypi-packages/) — 対象、ブロック条件、プレビュー提供
- [GitHub Docs：Protecting endpoints with GitHub package firewall](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/protecting-endpoints-with-package-firewall) — pip・Poetry・uvの設定と迂回に関する注意点
