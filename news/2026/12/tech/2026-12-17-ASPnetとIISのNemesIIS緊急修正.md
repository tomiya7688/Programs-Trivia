# ASP.NETとIISにCriticalが2件なんだぜ！ NemesIISは悪用まで確認されたぜ！

- **掲載日**: 2026-12-17
- **主な出来事**: 2026-12-11
- **区分**: Tech News / セキュリティ・開発基盤

## おいおい、Webサーバーの穴はPHPだけじゃないんだぜ！

Microsoftは12月11日、**ASP.NET / .NET FrameworkとIISに関わる二つのCritical脆弱性**への対応を詳しく案内したんだぜ。しかも**CVE-2026-142748は実際に悪用が確認**されているんだぜ。

| 脆弱性 | 対象・重要な区別 |
| --- | --- |
| **CVE-2026-142748（NemesIIS）** | **.NET Framework 3.5 / 4.xのASP.NETランタイムコンパイル処理**に関わるRCE。**12月8日**の通常のセキュリティ更新で修正されたんだぜ |
| **CVE-2026-105519** | Windowsの**IISのアクセス制限を回避**し、構成次第でRCEも起こり得る問題。**12月10日**に臨時（OOB）更新が出たんだぜ |

### 二つは別の穴なんだぜ！

NemesIISはASP.NETのランタイムでコードを扱う処理に関係するんだぜ。一方のIISの問題は、認証とURLアクセス制限の組み合わせで本来拒否すべきリクエストが通り得るんだぜ。

**片方の更新だけでは両方を修正できない**ことが重要なんだぜ。MicrosoftはWindows/IISの臨時更新に加えて、.NET Frameworkの12月8日付更新も適用するよう案内しているぜ。

なおMicrosoftの更新情報には、**CVE-2026-142748については実際の悪用を観測**したとあり、CVE-2026-105519への攻撃も警戒しているんだぜ。2件の悪用状況を一括りにしないぜ。

### 影響する環境は何なんだぜ？

.NET Framework 3.5・4.xのASP.NETを使うIISサーバーが主な対象なんだぜ。Exchange ServerやSharePoint Serverなど、ASP.NET上で動く製品にも注意が必要だぜ。

ただし、**.NET 5以降のASP.NET CoreがNemesIISの同じ実装に直接該当するわけではない**んだぜ。一方IISやWindowsを使うなら、それぞれのパッチ適用条件を別途確認する必要があるぜ。

### 管理者は何をするんだぜ？

Windows Update / WSUSなどで該当の更新を適用し、**再起動が必要な更新ではサーバー自体を再起動**するんだぜ。MicrosoftはNemesIISについて、アプリケーションプールやIISだけの再起動では十分でないと案内しているんだぜ。

不正なリクエストやプロセス実行の兆候をログで調べ、侵害が疑われる場合は更新だけでなく調査も行うんだぜ。WAFは補助策で、修正の代わりにはならないぜ。

**「PHPが大変なんだぜ！」→「おいおい、ASP.NETとIISも対処が必要なんだぜ！」**

### Sources

- [Microsoft Security Blog（2026-12-11、12-15追記）](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/) — CVEごとの影響・悪用・パッチ
- [Microsoft MSRC：IISの臨時更新について](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519/) — 臨時更新・認証制限
- [CERT-EUの注意喚起](https://cert.europa.eu/publications/security-advisories/2026-024) — 第三者機関による補足
