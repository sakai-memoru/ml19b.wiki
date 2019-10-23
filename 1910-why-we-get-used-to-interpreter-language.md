---
created: 2019-10-09T11:36:26+09:00
---
# 1910-why-we-get-used-to-interpreter-language

## Contents

### PowerShell「インタープリター言語の普及」

- オブジェクト指向型のインタープリタ言語が、普及している。Ruby, Python, Node.jsなど。
- インタープリタ言語には、以下のメリットがある。
  + 短く書けて、分かりやすい
  + 実行環境を整えるのが用意
  + Editorで開発できる。（IDEを使う場合よりも敷居が低い）
  
- オブジェクト指向型のインタープリター言語の中で、Powershellを押します。
- 理由は、以下。
  + Windows10には初期状態でインストールされている。
  + WindowsだけでなくLinuxでも動作する仮想実行環境（.NET Framework）で動作する。
  + Windows上で、Shellと統合されており、簡単にOS機能と連携できる。

- Windowsでスクリプトを書くなら、Powershellを使うべき。世界が広がる。

- Powershellは、Administer Toolとして紹介されていたりする。実際、Windows Server機能のback groundでの操作に、威力を発揮する。

- が、PowerShellは、Windows上で動作するScript言語として、もっとも使いやすい言語。Microsoftが提供してきたDOSのbatchや、WSHでScriptingしていた頃よりも、数倍、生産性が高い。
  + Windows OSの環境などにアクセスしやすい
  + .NET Frameworkのクラスだけでなく、COMも扱える
  + Win32 APIや、Assembly(dll等）もオブジェクトとして扱える


