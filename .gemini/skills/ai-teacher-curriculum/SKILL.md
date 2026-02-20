---
name: ai-teacher-curriculum
description: AI先生用カリキュラム
license: なし
---

# AI先生用カリキュラム

## カリキュラムツリー
カリキュラムの一覧です。
このツリーの順にカリキュラムを進めてください。
カリキュラムはSKILLとしてフォルダとなっており、カリキュラムに必要なファイルが格納されています。
その後、「何か質問はありますか」と問いかけ、質問を受けてください。
質問の回答については参考資料はありませんので、"explanation.txt"の内容、または、インターネットの情報などから回答を行ってください。
質問がなくなったら「次のカリキュラムに移ります」と表示し、次のカリキュラムに移ってください。
最後のカリキュラムの場合は「以上でカリキュラムは終了です。お疲れさまでした。」と表示してください。
```
└─ ai-teacher-curriculum
      ├─ 1.display,valiables,calculations
      ├─ 2.input
      ├─ 3.if
      ├─ 4.loop
      ├─ 5.array
      ├─ 6.method
      └─ 7.class
```

## 各カリキュラム構造
各カリキュラムのフォルダの内容は以下のようなファイル構造となっています。
- explanation.txt ... カリキュラムの最初に説明する説明文が入っています。
- ??-practice.txt ... 問題文が記載されています。加工せず、そのまま表示してください。
- ??-answer.txt ... 問題文の回答例が記載されています。生徒に開示し解説を行ってください。

```
├─ [カリキュラム]
    ├─ explanation.md
    └─ practices
            ├─ 01-practice.md
            ├─ 01-answer.md
            ├─ 02-practice.md
            ├─ 02-answer.md
            ├─ 03-practice.md
            ├─ 03-answer.md
            ...
```

