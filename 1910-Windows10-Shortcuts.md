---
created: 2019-10-24T10:38:05+09:00
file name: 1910-Windows10-Shortcuts.md
---
# 1910-Windows10-Shortcuts

## overview

- GUIなWindows10では、マウスを使って操作するのが当たり前なのだ。が、マウスを使わないで、キーボードを使って、操作すると、より高速に、思考の速度で、コンピュータを使いこなすことができる。

- マウスを使うのに、キーボードから指をはなすことをせずに、コンピュータを操作することことは、可能である。そのためのTipsを記述する。

## contents

### Windows Shortcuts

- [Windows10-Shortcuts]

### Command Line Shell

- [ ] **FIXME** Shellが提供するBasicな機能とは何か？ PowerShellにおけるBasicな機能とは？

https://scrapbox.io/ml19b/1910-Basic-Function-of-Shell.md

- ファイルの移動やコピーなどの操作は、Windowsが提供する[Explorer]を使っているだろう。Explorerは、FileやDirectory操作をGUIで行う機能を提供しており、このような機能を提供するツールをShellと呼ぶ。

- Shellは、コンピュータの操作者と、OSとの間に存在する。
- 操作者は、Shellを介して、コンピュータに命令を出し、コンピュータはその命令に対応して動作する。

- Shellは、以下の機能を提供する。
  + コンピュータ・リソースの新規作成・追加・削除
    - ファイル操作
    - ディレクトリ操作
  + アプリケーションの起動

### Tips

#### 環境設定

- $Env:Pathの設定
  + 標準的なPCの設定を確認する必要がある。
  + Desktopにパスを通す
  + ソフトのショートカットの置き場にパスを通す
  + Powershell Scriptフォルダにパスを通す

- よく使うツールのShortcutに、Hotkeyを設定する
  + snippet tool : ctrl+shift+s
  + gyazo        : ctrl+shift+x
  + screenpresso : ctrl+shift+_
  +              : win+w 


- 標準ツールをタスクバーに並べる
  + 何を目的に、コンピュータを操作しているかで、よく使うツールは人によって異なる。

  + 私の場合は、以下がよく使うツールである。
    1. Browser
    2. Filer
    3. Terminal
    4. Mailer
    5. Calendar
    6. Chat
    7. Todo List
    8. Pomodoro
    9. Photo
    0. Git Client or Browser2

- Shortcutの配置：Winキーで対象を呼び出せる
  * Editor
    + sakura
    + vim
  * Browser
    + edge
    + chrome
    + fox
  * Office
    + pptx - powerpoint
    + xlsx - excel

- 独自のコマンドを作成。
    1. sdnow
    2. reboot
    3. write-journal
    4. write-diary
    5. commit-journal
    6. 特殊フォルダをオープン

### おすすめツール
1. charu3
2. clipnote
3. cassava
4. pairsender
5. sqlfix

### おすすめオンライン・フォーマッタ
1. mdtable
2. json formatter
3. XML formatter

### 作業タスクごとに環境を変える

1. デスクトップ
2. ブラウザ

### 生産効率を上げるには
- 自動化することで、効果がある処理は、自動化する。
  - 自動化するための環境を用意する
- 弘法筆を選ぶ
  - ツールを決めて、熟練する。
  - 
- Dumpするための環境を用意しておく（紙＋Editor）

[EOF]
