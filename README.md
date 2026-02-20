# [ai-teacher] 教えて！AI先生（python編）


## overview
AI Agent と SKILLs を利用したPythonを教えてくれるAI先生です。
チャットで説明や帝大の提示などを行ってくれるので、ソースを書いて回答したり質問したりすることができます。
AIによるソースの実行確認などは行っていませんので、ご自身でvenvや拡張機能を追加して動作確認していただいたほうが勉強になると思います。

## setup
#### Gemini Code Assist
Geminiを利用しますので、"Gemini Code Assist"のインストールと利用できるように"GoogleAIStudio"などの設定をお願いします。

#### agentYoloMode
ファイルを参照するときに毎回確認ボタンを押さないといけないので、以下の設定を入れることをお勧めします。

ctrl + shift + p ⇒ 「基本設定：ユーザ設定を開く(json)」
```
{
    ...
    "geminicodeassist.agentYoloMode": true,
    "geminicodeassist.inlineSuggestions.enableAuto": false
}
```

#### MarkDown Viewer
それ以外にもMarkDownを表示するツールを入れておくとAGENT.mdなどの中を確認するときには便利です。
- Markdown Preview Enhanced
- Mermaid Markdown Syntax Highlighting

## how to start
以下のようにプロンプトに入力して開始してください。
```
@file:CONTRIBUTING.md のルールに従い、@file:AGENTS.md の手順でカリキュラムを開始してください。
```

## special thanks
例題は以下のサイトを参考に、AIで生成しました。
https://kitako.tokyo/lib/JavaExercise.aspx
