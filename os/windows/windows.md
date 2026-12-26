- Table of Content  
{:toc}

# Windows


## Windows キーショートカット

| キー | 動作 |
|:-:|---|
| Win + A | クイック設定(ネットワーク/Bluetooth/音量など) |
| Win + B | タスクトレイ |
| Win+ Ctrl + Shift + B | GPU リセット |
| Win + C | Copilot |
| Win + D | デスクトップ |
| Win + E | エクスプローラー |
| Win + F | フィードバックHUB |
| Win + G | キャプチャ/音声/パフォーマンス |
| Win + H | 音声認識サービス |
| Win + I | 設定 |
| Win + J | リコール(プレビュー) |
| Win + K | キャスト |
| Win + L | ロック |
| Win + M | 最小化 |
| Win + Shift + M | 最小化したウィンドウの最大化 |
| Win + N | 通知 |
| Win + O | なし |
| Win + P | 画面(マルチディスプレイ?) |
| Win + Q | Click Todo ? |
| Win + R | ファイル名を指定して実行 |
| Win + S | 最近実行したもの ? |
| Win + T | タスクバー |
| Win + U | アクセシビリティ設定 |
| Win + V | クリップボード |
| Win + W | ニュース ? |
| Win + X | 管理メニュー ? |
| Win + Y | なし |
| Win + Z | なし |
| Win + 1～9 | タスクトレイのアプリを前面に表示 |
| Win + ;(+) | 拡大鏡 |
| Win + : | 絵文字 |
| Win + , | デスクトップを一時的に表示 |
| Win + . | 絵文字 |
| Win + F1 | Windows ヘルプ ? |
| Win + Ctrl + D  | 新しい仮想デスクトップ |
| Win + Ctrl + O  | スクリーンキーボード |
| Win + Ctrl + P  | 外付けディスクプレイ設定 |
| Win + Ctrl + Q  | クイックアシスト |
| Win + Ctrl + T  | 音声アクセス |
| Win + Ctrl + V  | 音声出力設定 |
| Win + Ctrl + F4 | 現在の仮想デスクトップを閉じる |
| Win + Home | 他のウィンドウを最小化 |
| Win + PrintScreen | デスクトップのスクリーンショット |
| Win + Pause | システム設定 |


## ファイル検索

* *.txt を検索
  ```
  Get-ChildItem -Recurse -Filter "*.txt"
  ```
  または
  ```
  gci -r *.log
  ```
* ファイルだけを検索
  ```
  Get-ChildItem -Recurse -File -Filter "hoge"
  ```
* ディレクトリだけを検索
  ```
  Get-ChildItem -Recurse -Directory -Filter "hoge"
  ```
* 日付範囲を指定して検索
  ```
  Get-ChildItem -Recurse | Where-Object LastWriteTime -gt (Get-Date).AddDays(-7)
  ```
* 見つかったファイルを削除: find . -name .DS_Store -delete を PowerShell で(例: .DS_Store)
  ```
  Get-ChildItem -Recurse -Force -Filter ".DS_Store" | Remove-Item -Force
  ```
  カレントディレクトリ以下から削除
  * 直接削除ではなく、ごみ箱に入れる(ワンライナー版)
    ```
    Add-Type -AssemblyName Microsoft.VisualBasic; Get-ChildItem -Recurse -Force -Filter ".DS_Store" | ForEach-Object { [Microsoft.VisualBasic.FileIO.FileSystem]::DeleteFile($_.FullName,'OnlyErrorDialogs','SendToRecycleBin') }
    ```
* 見つかったファイルを移動  
  `find . -name "*.png" -exec mv ~/tmp \;` を Power Shell で。
  ```
  Get-ChildItem -Filter "*.png" -Recurse | ForEach-Object { Move-Item $_.FullName "$HOME/tmp" }
  ```
  Get-ChildItem を短縮
  ```
  gci -r "*.png" | ForEach-Object { Move-Item $_.FullName "$HOME/tmp" }
  ```
  ForEach-Object も短縮
  ```
  gci -r "*.png" | % { Move-Item $_ "$HOME/tmp" }
  ```
  Move-Item も短縮
  ```
  gci -r "*.png" | % { mv $_ "$HOME/tmp" }
  ```

## ファイル内を検索(grep)

* findstr を使う  
  ※findstr の出力結果に日本語が含まれている場合、PowerShell 環境では文字化けするため、その場合は後述の Get-ChildItem + Select-String を使用。
  ```
  findstr /i search_text c:\xxx\xxx.txt
  ```
  * /i: 大文字・小文字を区別しない
  * /n: 行番号表示
  * /r: 正規表現
  * /s: サブディレクトリも検索
    ```
    findstr /i /s search_text *.log
    ```
* Select-String を使う
  ```
  sls find_text xxx.log
  ```
  * 正規表現
    ```
    sls -Pattern "^hoge" -Path xxx.log
    ```
  * 大文字・小文字を区別
    ```
    sls -CaseSensitive "hoge" -Path xxx.log
    ```
  * サブディレクトリも検索
    ```
    Get-ChildItem -Recurse -Filter "*.txt" | Select-String "hoge"
    ```
    ↑の省略形
    ```
    gci -r -Filter "*.txt" | sls "hoge"
    ```  
    または
    ```
    gci -r . "*.txt" | sls "hoge"
    ```  
    ↑Get-ChildItem は、1番目の引数を -Path、2番目の引数を -Filter として受け取るため、カレントディレクトリ（.）を明示して書く。
  * grep -v 相当のアンマッチは -NotMatch パラメーターを指定
    ```
    sls unmatch_text xxx.log -NotMatch
    ```

    
## その他コマンド

### ファイル系

* tail -f
  ```
  Get-Content -Path hoge.log -Encoding UTF8 -wait -tail 10
  ```
  * -wait: ファイルを閉じずに開き続け、新しい行が追記されるのをリアルタイムで待ち受けます。
  * -tail: ファイルの最初からではなく、最後の 10 行だけを読み取ります。巨大なログファイルを開く際に非常に高速です。
  * 標準入力から受け取った結果の最後 10行を表示する場合
    ```
    Get-Content -Path hoge.log -Encoding UTF8 | Select-Object -Last 10
    ```
* ディレクトリ作成
  ```
  New-Item -ItemType Directory -Force -Path c:\tmp
  ```
  カンマで複数指定可能
  ```
  New-Item -ItemType Directory -Force -Path c:\tmp,c:\Users\hoge\tmp
  ```
* ディレクトリ配下を削除
  ```
  Remove-Item -Path <directory> -Recurse -Force
  ```
  * ディレクトリが存在する場合だけ削除
    ```
    if (Test-Path <directory> -PathType Container) {
        Remove-Item -Path <directory> -Recurse -Force
    }
    ```
* ファイル結合(cat a b c > d)
  ```
  Get-Content a,b,c,d | Set-Content e
  ```
  または
  ```
  gc a,b,c,d | Set-Content e
  ```
  (sc は sc.exe(サービスコントローラー)を拾ってしまうので、Get-Alias sc で Set-Content の別名がセットされていなければ Set-Content を使用)
  * バイナリ形式の場合 -AsByteStream を指定
    ```
    Get-Content a,b,c,d -AsByteStream | Set-Content e -AsByteStream
    ```
* ディレクトリ配下の使用量(ファイルサイズの合計)(du)
  ```
  Get-ChildItem -Recurse -File | Measure-Object -Property Length -Sum
  ```
* 指定したフォルダ配下にあるファイルの数を 3分間隔で表示
  ```
  while ($true) { (Get-ChildItem "C:\Doc" -Recurse -File).Count; Start-Sleep -Seconds 180 }
  ```
* 指定したドライブの情報(クラスタサイズなど)を表示
  ```
  fsutil fsinfo ntfsinfo D:
  ```
* PowerShell からファイルのパスを指定して、デフォルトのアプリで開く。  
  Mac の open に相当。
  ```
  Invoke-Item <path>
  ```
  または
  ```
  ii <path>
  ```

#### リンク

* ハードリンク
  ```
  New-Item -ItemType HardLink -Path link.txt -Target original.txt
  ```
  * -Target: リンク元
  * -Path: リンク先
* シンボリックリンク
  ```
  New-Item -ItemType SymbolicLink -Path link.txt -Target original.txt
  New-Item -ItemType SymbolicLink -Path linkdir -Target originaldir
  ```
* ジャンクション(ディレクトリのみ)
  ```
  New-Item -ItemType Junction -Path linkdir -Target originaldir
  ```


### その他


* コマンド検索(which)
  ```
  Get-Command <command>
  ```
* コマンドエイリアス(alias)
  * 設定  
    (例)  g を叩くと git コマンドを実行
    ```
    Set-Alias g git
    ```
    パラメーターありの例: gs を叩くと git status を実行
    ```
    function gs { git status @args }
    ```
    * コマンドによる設定はそのセッション限りなので、永続的に有効にする場合は $PROFILE に記述。
      ```
      notepad $PROFILE
      ```
  * 設定削除
    ```
    Remove-Alias g
    ```
  * 設定一覧表示
    ```
    Get-Alias
    ```
* 定期的にコマンド実行して監視(watch)
  ```
  while ($true) { date; <command>; Start-Sleep 300 }
  ```
* 実行時間を計測(time)
  ```
  Measure-Command { <command> | Out-Host }
  ```
  実行結果をファイルに保存したい場合は
  ```
  Measure-Command { <command> | Tee-Object output.txt }
  ```
* PowerShell から音を鳴らす
  ```
  (New-Object System.Media.SoundPlayer "xxx.wav").Play()
  ```
  (例)
  ```
  (New-Object System.Media.SoundPlayer "C:\Windows\Media\Alarm01.wav").Play()
  ```
* トースターを表示
  ```
  New-BurntToastNotification -Text "Title", "Message"
  ```
  事前に BurntToast のインストールが必要
  ```
  Install-Module -Name BurntToast -Scope CurrentUser -Force
  ```
  

## WSL2

* WSL2 の制限事項
  * ブリッジネットワークが使えない。基本 NAT のみ。
  * ZFS, btrfs が使えない。
    * btrfs は `wsl --update` で解消。ZFS は引き続き使えない。
    * ZFS は Hyper-V でも安定しない可能性ありとの情報あり。btrfs は Hyper-V では OK。
  * firewalld が使えない。
    * `wsl --update` で解消。
* Ubuntu 24.04 を更新イメージから WSL2 にインストール
  * https://releases.ubuntu.com/24.04/ の WSL Image から ubuntu-24.04.4-wsl-amd64.wsl をダウンロード。
  * WSL イメージからインストール。
    ```
    wsl --install --from-file C:\Downloads\ubuntu-24.04.4-wsl-amd64.wsl --name Ubuntu-24.04
    ```
  * 作成された ext4.vhdx を別のドライブに移す場合
    * まず WSL2 を停止。
      ```
      wsl --shutdown
      ```
    * 管理者の Power Shell で次のコマンドを実行して移動。
      ```
      wsl --manage Ubuntu-24.04 --move U:\ReFS\WSL\Ubuntu-24.04
      ```
      移動先のフォルダはあらかじめ作成しておく。
  * Power Shell にプロファイル新規登録する場合のコマンドライン
    ```
    wsl.exe -d Ubuntu-24.04
    ```

### WSL2 Tips

* WSL2 に Ubuntu 26.04 をインストールすると「wsl: Failed to start the systemd user session for 'ubuntu'. See journalctl for more details.」というメッセージが表示される。  
  AppArmor を無効にすると解消する。
  ```
  sudo systemctl disable --now apparmor
  ```
  その前に WSL2 を更新していおいてもよさそう(これで解消する訳ではないが一応)。  
  (管理者権限の PowerShell で実行)
  ```
  wsl --update
  ```

## Hyper-V

* Hyper-V では WSL2 のような /mnt/c や VirtualBox のような共有フォルダは使えない。
  SMB を使う。
* 仮想マシンコンソールからキーボードキャプチャを解除  
  Ctrl + Alt + ←(左矢印)
* スリープすると、Hyper-V のゲスト OS の時刻がずれる  
  /etc/chrony.conf に次の設定を追加
  ```
  makestep 1 -1
  refclock PHC /dev/ptp0 poll 3 trust
  ```
  sudo systemctl restart chronyd

### 仮想スイッチ

Internal Fixed(内部ネットワーク)を作成し、Linux の eth1 に割り当てる。
* Internal Fixed の仮想スイッチを作成
  * Hyper-V マネージャの「仮想スイッチマネージャー」を選択
  * 「新しい仮想ネットワークスイッチ」をクリック
  * 「内部」を選択し、「仮想スイッチの作成」をクリック
* **Windows 側でネットワークの設定**
  * コントロールパネルを開く
  * 「ネットワークとインターネット」をクリック
  * 「ネットワークと共有センター」をクリック
  * 「vEhternet (Internal-Fixed」といった名前のネットワークが表示されるのでクリック
  * 「プロパティ」をクリック
  * 「インターネットプロトコル バージョン4(TCP/IPv4)」を選択し、「プロパティ」をクリック
  * IPアドレスに割り当てたいサブネットの先頭の IP を指定(例: 192.168.1.1)
  * サブネットマスクを指定(例: 255.255.255.0)
  * 「OK」をクリックして保存
* Linux 側の設定
  * Linux をインストールする時、eth1 を有効化し、Windows 側で割り当てたネットワーク範囲内の IP を指定

## Power Shell

* ウィンドウを分割
  | 動作 | キー |
  |---|:-:|
  |右に新しいペインを追加|Alt + Shift + +|
  |下に新しいペインを追加|Alt + Shift + -|
  |ペインを閉じる|Ctrl + Shift + W|
  |ペイン間でフォーカス移動|Alt + 矢印|
  |ペインのサイズ変更|Alt + Shift + 矢印|

* タブを開くときのショートカットの ctrl + Shift + (1|2|3...)  の順序を変更  
  [設定] を開き、サイドバーの一番下にある「JSONファイルを開く」をクリック。  
  エディタで JSON ファイルが開くので、profiles - list 配下のタブ項目の順序を入れ替える。  

* PowerShell を Ctrl + D で抜けれるようにする。
  * プロファイルを開く
    ```
    notepad $PROFILE
    ```
  * 次の設定を追記して保存
    ```
    Set-PSReadLineKeyHandler -Chord 'Ctrl+d' -ScriptBlock {
    [Microsoft.PowerShell.PSConsoleReadLine]::RevertLine()
    [Microsoft.PowerShell.PSConsoleReadLine]::Insert('exit')
    [Microsoft.PowerShell.PSConsoleReadLine]::AcceptLine()
    }
    ```

## DNS

nslookup の代わりに Resolve-DnsName を使用  
(例) DNS サーバー 192.168.1.1 を使って www.example.com の IP を確認  
* nslookup
  ```
  nslookup www.example.com 192.168.1.1
  ```
* Resolve-DnsName
  ```
  Resolve-DnsName www.example.com -Server 192.168.1.1 -Type A
  ```

## その他

* batファイルで日付をファイル名にして出力する
  ```
  set today=%date:~0,4%%date:~5,2%%date:~8,2%
  hoge.exe > hoge_%today%.log
  ```
* batファイルで時刻をファイル名にして出力する
  ```
  set time2=%time: =0%
  set now=%time2:~0,2%%time2:~3,2%%time2:~6,2%
  hoge.exe > hoge_%now%.log
  ```
* tail の代わり
  ```
  Get-Content -Path logfile.log -wait -tail 0 -Encoding UTF8
  ```
* 継続行  
  Unix系では「\」(バックスラッシュだが、Windows(PowerShell)では「`」(バッククォート)
* 電源管理のレポートを HTML で作成(スリープ、スタンバイ状態など)
  ```
  powercfg /sleepstudy /output "$env:USERPROFILE\sleepstudy.html"
  ```

## robocopy

* パラメーター  
  |パラメーター|説明|
  |---|---|
  |/J|バッファリングされないI/Oを使用してコピー(大きいファイルのコピー時に推奨)|
  |/E|空のフォルダを含め、すべてのサブフォルダをコピー。|
  |/S|空ではないサブフォルダをコピー。|
  |/XO|コピー元のタイムスタンプがコピー先より古い場合はコピーしない(eXclude Older)。|
  |/XN|コピー元のタイムスタンプがコピー先より新しい場合はコピーしない(eXclude Newer)。|
  |/MIR|ミラーリング（/E + /PURGE）。コピー元の状態を完全同期。古いファイルは削除。|
  |/MOVE|ファイルとディレクトリを移動し、コピーした後に、ソースから削除。|
  |/MOV|ファイルを移動し、コピーした後に、ソースから削除。|
  |/R:n|コピー失敗時の再試行回数（デフォルトは1,000回、/R:0推奨）。|
  |/W:n|再試行間の待機時間（デフォルトは30秒、/W:0推奨）。|
  |/MT:n|マルチスレッドによる高速化（nは1〜128、デフォルトは8）。|
  |/IPG:n|パケット間の待ち時間(ミリ秒、帯域の占有を防ぐ)。/MT との併用不可。|
  |/XJ|ジャンクションポイント（リンク）をスキップ。|
  |/SL|シンボリックリンくをシンボリックリンクのままコピー(実体をコピーしない)。|
  |/NFL|ファイル名のリストを表示しない|
  |/NDL|ディレクトリのリストを表示しない|
  |/ETA|全体の進捗率を表示(/NFL, /NDL と併用すると良い?)|
  |/NP|進捗率の % を表示しない|
  |/FFT|FAT/exFAT の2秒の丸目の誤差を無視する|
  |/LOG:xxx.log|画面に表示せずログ出力する|
  |/Z|再起動可能モードでコピー(ファイルコピーが中断された場合、最初からコピーではなく中断したところから再開)|
* サブディレクトリまで含めて存在しないか更新されたファイルだけをコピー  
  まず /L を指定して dry run して、表示された結果の Files の行の Extras が 0 になっていることを確認できたら(コピー先で削除対象のファイルがないことを確認してから)、/L をはずして本コピー
  ```
  robocopy d:\hoge\fuga c:\hoge\fuga /E /XO /L
  ```
* サブディレクトリまで含めて存在しないか更新されたファイルだけをコピーし、コピー元にないファイルはコピー先からも削除
  ```
  robocopy d:\hoge\fuga c:\hoge\fuga /E /XO /MIR /L
  ```
* /COPY パラメーターに指定可能な値  
  デフォルト値は DAT
  * D: Data（ファイル内容）
  * A: Attributes（読み取り専用などの属性）
  * T: Timestamps（作成/更新/アクセス日時）
  * S: Security（ACL：アクセス権）
  * O: Owner（所有者）
  * U: aUdit（監査情報）

* 大量の小さなファイルのコピーで動作が不安定になる場合は /MT:1(同時 1スレッドで実行)を試してみる。
  ```
  robocopy d:\hoge\fuga c:\hoge\fuga /E /XO /MT:1 /L
  ```

* robocopy でフォルダ差分比較
  robocopy で dry run して確認。
  ```
  robocopy src dest /E /FP /NDL /L
  robocopy dest src /E /FP /NDL /L
  ```
  双方向で比較して Copied が 0 であればほぼ差分なし(サイズ、タイムスタンプが同じで中身が違う場合は検出されない)  
  または /MIR を付けて確認
  ```
  robocopy 9.6 src dest /E /FP /NDL /MIR /L
  ```

## ディスク・ドライブ

* ドライブの情報を確認
  ```
  Get-Volume -DriveLetter X
  ```
  * ドライブのクラスターサイズを確認
  ```
  (Get-Volume -DriveLetter X).AllocationUnitSize
  ```
  * ドライブのクラスターサイズを指定してフォーマット
  ```
  Format-Volume -DriveLetter X -FileSystem NTFS -AllocationUnitSize 65536 -NewFileSystemLabel "Label" -Force
  ```
* ドライブのフォーマット情報を確認
  ```
  fsutil fsinfo ntfsinfo x:
  ```
* RefS で初期化(PowerShell)
  ドライブの一覧を表示して目的のドライブレターを確認
  ```
  Get-Volume
  ```
  ReFS で初期化
  ```
  Format-Volume -DriveLetter X -FileSystem ReFS -NewFileSystemLabel "XXX-ReFS" -Full -Force
  ```
* Dev Drive(ReFS)の容量を拡張
  * Dev Drive 用 VHD のパスを取得
    ```
    $vhd = (Get-Partition -DriveLetter X | Get-Disk).Location
    ```
  * 取得した Dev Drive 用 VHD のパスを表示
    ```
    $vhd
    ```
    結果
    ```
    C:\Users\me\Documents\VHD\DevDrive.vhdx
    ```
  * VHD の容量を表示
    ```
    Get-DiskImage -ImagePath $vhd | Select-Object @{n='FileGB';e={[math]::Round($_.FileSize/1GB)}}, @{n='MaxGB';e={[math]::Round($_.Size/1GB)}}
    ```
    結果
    ```
    FileGB  MaxGB
    ------  -----
    492.00 500.00
    ```
  * ドライブごとの空き容量を表示
    ```
    Get-Volume | Format-Table DriveLetter, FileSystem, @{n='FreeGB';e={[math]::Round($_.SizeRemaining/1GB)}}
    ```
    結果
    ```
    DriveLetter FileSystem  FreeGB
    ----------- ----------  ------
              X ReFS        380.00
                NTFS          0.00
              C NTFS       2060.00
                FAT32         0.00
    ```
  * VHD をアンマウント
    ```
    Dismount-DiskImage -ImagePath $vhd
    結果
    Attached          : False
    BlockSize         : 33554432
    DevicePath        :
    FileSize          : 528452943872
    ImagePath         : C:\Users\me\Documents\VHD\DevDrive.vhdx
    LogicalSectorSize : 512
    Number            :
    Size              : 536870912000
    StorageType       : 3
    PSComputerName    :
    ```
  * diskpart を起動
    ```
    diskpart
    ```
  * 拡張する VHD を選択
    ```
    DISKPART> select vdisk file="C:\Users\me\Documents\VHD\DevDrive.vhdx"
    ```
    結果
    ```
    DiskPart successfully selected the virtual disk file.
    ```
  * 拡張後のサイズを指定(単位: MB)
    ```
    DISKPART> expand vdisk maximum=819200
    ```
    結果
    ```
      100 percent completed
    DiskPart successfully expanded the virtual disk file.
    ```
  * VHD をアタッチ
    ```
    DISKPART> attach vdisk
    ```
    結果
    ```
      100 percent completed
    DiskPart successfully attached the virtual disk file.
    ```
  * diskpart を終了
    ```
    DISKPART> exit
    ```
  * 拡張可能なパーティションサイズを取得
    ```
    $max = (Get-PartitionSupportedSize -DriveLetter X).SizeMax
    ```
  * パーティションを拡張
    ```
    Resize-Partition -DriveLetter X -Size $max
    ```
  * Dev Drive の情報を表示
    ```
    Get-Volume -DriveLetter X
    ```
    結果
    ```
    DriveLetter FriendlyName FileSystemType DriveType HealthStatus OperationalStatus SizeRemaining      Size
    ----------- ------------ -------------- --------- ------------ ----------------- -------------      ----
    X           ReFS         ReFS           Fixed     Healthy      OK                    678.57 GB 799.94 GB
    
    fsutil devdrv query X:
    This is a trusted developer volume.
    
    Developer volumes are protected by antivirus filter.
    
    Filters currently attached to this developer volume:
        eamonm, WdFilter
    ```

### BitLocker

* 外付けドライブ接続時の自動ロック解除を有効にする。
  ```
  Enable-BitLockerAutoUnlock -MountPoint "X:"
  ```
* 外付けドライブ接続時の自動ロック解除を無効にする。
  ```
  Disable-BitLockerAutoUnlock -MountPoint "X:"
  ```

## トラブルシューティング

* Power Shell 7 で vim を開いて矩形選択するのに Ctrl + V を押すと、クリップボードの内容がペーストされてしまう。  
  [設定] - [操作] で「貼り付け」のキー割り当てを Ctrl + Shift + V にする。  
  settings.json を編集する場合は次のようにする。  
  ```
  "keybindings": 
  [
      {
          "id": "Terminal.CopyToClipboard",
          "keys": "ctrl+c"
      },
      {
          "id": "Terminal.PasteFromClipboard",
          "keys": "ctrl+shift+v"
      },
      {
          その他の設定 ...
          ...
      }
  ],
  ```
  この設定によりクリップボードツールからペーストすると、クリップボードツールから疑似入力された Ctrl + V が効かなくなる。  
  Ditto の場合はレジストリ設定により、Shift + Insert を送信することでそのままペーストできるようになる。
  ```
  Windows Registry Editor Version 5.00

  [HKEY_CURRENT_USER\Software\Ditto\PasteStrings]
  "gvim.exe"="\"{PLUS}gP"
  "pwsh.exe"="+{INS}"
  "ssh.exe"="+{INS}"
  "OpenConsole.exe"="+{INS}"
  "conhost.exe"="+{INS}"
  "WindowsTerminal.exe"="+{INS}
  ```
  どのコマンドが実行されているかは、Windows Poershell を 1つだけ起動して(Powershell がいくつも開いていると、タスクマネージャーでどれかわからなくなるため)、タスクマネージャーでそれらしきプロセスを右クリックし、「ファイルの場所を開く」で確認。  
  (参考) https://github.com/sabrogden/Ditto/wiki/Custom-Key-Strokes

* C:\Users を日別にバックアップして、バックアップ先をエクスプローラー表示すると、すべての日付のフォルダ名が「ユーザー」と表示されてしまって、どのフォルダがどの日の分かわからない。  
  「ユーザー」と表示されているフォルダ直下に desktop.ini ファイルがあり、このファイルにエクスプローラーでの表示方法が記されている。  
  実際のフォルダ名がエクスプローラーで表示されるようにする場合は、管理者の PowerShell で次のコマンドを実行して desktop.ini を削除。  
  ```
  dir x:\backup\2026-01-05\ -Force
  attrib -s -h x:\backup\2026-01-05\desktop.ini
  del x:\backup\2026-01-05\desktop.ini
  ```
  -Force: 隠しファイルやシステムファイルを表示。desktop.ini はエクスプローラーで「隠しファイルを表示」に設定しても表示されない。  
  -s: System 属性をはずす  
  -h: Hidden 属性をはずす  
  (バックアップ対象からも desktop.ini をはずしておく)


## Google スプレッドシート

* 行挿入: Ctrl + Alt + Shift + ;
* 行削除: Ctrl + Alt + -
