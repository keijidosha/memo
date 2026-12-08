# dnf


## パッケージ

* パッケージの一覧  
  `dnf list ansible`  
  または探したいパッケージ名をワイルドカード指定  
  `dnf list "python3*`
* 依存パッケージを表示  
  `dnf deplist xxx`
* インストール済み RPM の一覧  
  `dnf list --installed`  
  RPM 名を指定  
  `dnf list --installed "java*"`  
* パッケージの削除  
  `dnf erase <packagename>`

## モジュール

* モジュールの一覧  
`dnf module list`
* AppStream からインストールするモジュールで指定可能なバージョンの一覧  
`dnf module list nginx`
* AppStream からインストールするモジュールのバージョンを設定  
`dnf module enable nginx:1.18`
* モジュールのバージョン設定をリセット  
`dnf module reset nginx`
* モジュール削除  
  `dnf erase xxx`

## インストール

* xxx- で始まる yum リポジトリだけを有効にする
  ```
  dnf --disablerepo=* --enablerepo=xxx-* install hoge
  ```
* 弱い依存関係(weak dependencies)のパッケージをインストールしない
  ```
  dnf --setopt=install_weak_deps=False install hoge
  ```
* ローカルにある RPM ファイルを dnf でインストール
  ```
  sudo dnf install --disablerepo=* ./xxx.rpm
  ```

## 履歴

* dnf のインストール履歴を参照
  ```
  dnf history
  ```
* 履歴の内容を表示  
  ansible で実行した dnf install は、履歴の一覧に内容が表示されないので、トランザクションID を指定して内容の確認が必要
  ```
  dnf history info <transactionid>
  ```
* dnf install をロールバック  
  トランザクションID を指定して、インストールをなかったことにする。
  ```
  sudo dnf history undo <transactionid>
  ```
  途中の(最後のではなく)履歴をアンインストールできるかどうかは不明(要確認)。
* RPM がインストールされた時の履歴を確認
  ```
  sudo dnf history list <RPM名>
  ```

## リポジトリ

* リポジトリ同期(ダウンロード)
  ```
  dnf [-c xxx.conf] reposync --repo=<repo_name> -p <download directory> --download-metadata [--setopt=max_parallel_downloads=1]
  ```
  * 1個ずつダウンロードする場合は「--setopt=max_parallel_downloads=1」を指定。
  * 途中で止めた場合、次回実行時にダウンロード済みのものはスキップしてくれる。
  * ダウンロード済みかどうかの判定にハッシュ値チェックをしているのか、RPM ファイルのサイズが大きいと、チェックにそれなりの時間がかかる。
  * 再実行して「No more mirrors to try - All mirrors were already tried without success」というメッセージが表示された場合は `sudo dnf clean all` を実行してみる。

## Tips

* キャッシュクリア
  ```
  dnf clean all
  rm -rf /var/cache/dnf/
  ```
* dnf install を実行すると yes/no を聞いてこないままインストールまで実行されてしまう。  
  /etc/dnf/dnf.conf で「assumeyes=True」になっていないか確認する。

## CVE(脆弱性対策)

(例) cve-2026-109618(PHP2shell) の場合
* RHEL のサイトで対応状況を確認  
  https://access.redhat.com/security/cve/cve-2026-109618
* Oralce Linux の場合  
  https://linux.oracle.com/cve/CVE-2026-109618.html
* dnf で更新状況を確認
  ```
  sudo dnf updateinfo list --cve CVE-2026-109618
  ```
* dnf で更新モジュールを確認
  ```
  sudo dnf check-update 'php*'
  ```
* dnf で更新モジュールを適用
  ```
  sudo dnf update "php-*"
  ```
* CVE 番号を指定して更新モジュールを確認
  ```
  sudo dnf update --cve CVE-2026-109618 --assumeno
  ```
* ★RHSA/ELSA 番号を指定して更新モジュールを確認(これが一番必要最小限の RPM を確認できそう)  
  RHEL の場合
  ```
  sudo dnf update --advisory=RHSA-2026:90495 --setopt=install_weak_deps=False
  ```
  Oracle Linux の場合
  ```
  sudo dnf update --advisory=ELSA-2026-90495 --setopt=install_weak_deps=False
  ```
* RPM 名から更新履歴を確認
  ```
  sudo dnf updateinfo list --all nodejs
  ```
  ↑ 実行結果の左端に `i` が付いているのは、そのマシンにインストール済みの脆弱性対応
    
  (別の例) nodejs を含む勧告/メタデータを検索
  ```
  sudo dnf updateinfo list --security nodejs
  ```
