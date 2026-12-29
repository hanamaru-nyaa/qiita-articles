---
title: Markdownの表は標準の仕様じゃなかった？
tags:
  - Markdown
  - GitHub
  - Qiita
  - 初心者
private: false
updated_at: '2026-12-29T11:23:14+09:00'
id: 2764a5c8d45bd3dea446
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---
## はじめに

こんにちは、エンジニア2年目のはなまるです！

研修資料を書いていたところ、Markdown記法には「拡張仕様」があることを知りました。
それまでは、拡張仕様というものがあることすら知りませんでした:scream_cat:

たとえば、よく使うこの表は……

```md
| 名前 | 役割 |
|---|---|
| はなまる | エンジニア |
```

実はこの書き方、Markdownの標準の仕様には入っていません。

この記事では、Markdownの拡張仕様とは何かと、なぜ標準の仕様に入っていないのかを、例を見ながらアウトプットしていきます！

## 1. 標準の仕様と拡張仕様

Markdownは、2004年にJohn Gruberさんが公開した書き方です。
ただ、最初の説明には細かい決まりが書かれておらず、同じ文章でもツールによって表示が変わることがありました。

そこで、あいまいだった部分をはっきり決めた「CommonMark」という仕様が作られました。
この記事では、CommonMarkを標準の仕様と呼びます。
見出し、リスト、リンク、太字、コードブロックなどは、ここに入っています。

拡張仕様は、この標準の仕様に、サービスやツールが独自に書き方を追加したものです。
有名なのが、GitHubが使っている「GitHub Flavored Markdown(GFM)」です。
GFMはCommonMarkの内容をすべて含んだうえで、表や取り消し線などを追加しています。

## 2. なぜ標準の仕様に入っていないの？

### もともと、書き方を少なくする方針だった

Gruberさんは[Markdownの説明](https://daringfireball.net/projects/markdown/syntax)で、MarkdownはHTMLの代わりになるものではないと書いています。
目指していたのは、文章を読みやすく、書きやすくすることでした。
そのため書き方の種類は少なく、足りないものはHTMLをそのまま書けばよい、という考え方です。

つまり、表を書きたいときは`<table>`タグを使えばよかったわけですね。

### 必要になったサービスが、それぞれ追加していった

とはいえ、表のたびにHTMLを書くのは大変です:pouting_cat:
Markdownが広まるにつれて、表や脚注などの書き方を追加したツールが出てきました。

GitHubは2017年に、CommonMarkに足りない分を「拡張」として定めたGFMの仕様を公開しました。

「標準の仕様は基本の書き方だけを決め、それ以外は必要なサービスが追加する」ということですね。

## 3. 拡張仕様の例

### GFMで追加された書き方

GFMの仕様で「extension(拡張)」と書かれているもののうち、よく使うのはこのあたりです。

| 書き方 | 拡張に対応していると | 対応していないと |
|---|---|---|
| `~~取り消し~~` | ~~取り消し~~ | `~~取り消し~~`のまま |
| `- [x] 終わった` | チェックボックスになる | `[x] 終わった`というリストの項目 |
| `https://example.com` | リンクになる | ただの文字 |

「はじめに」で書いた表も、対応していないツールでは次のように表示されます。

```text
| 名前 | 役割 | |---|---| | はなまる | エンジニア |
```

表にならないどころか、改行もなくなって1行につながってしまいます:crying_cat_face:

### サービスごとに違う書き方

GFMにも入っていない、サービス独自の書き方もあります。
たとえば、補足を目立たせる枠は、QiitaとGitHubで書き方が違います。

```md:Qiita
:::note info
ここに補足を書きます
:::
```

```md:GitHub
> [!NOTE]
> ここに補足を書きます
```

Qiitaの記事をGitHubのREADMEにそのまま貼ると、`:::note info`という文字が表示されてしまいます。

## まとめ

Markdownの標準の仕様は、基本の書き方だけを決めたものでした。
表や取り消し線は、必要になったサービスがあとから追加した拡張仕様です。

別のツールにMarkdownを貼って表示が崩れたら、そのツールが拡張仕様に対応しているかを確認してみてください！

## 参考

- [CommonMark Spec](https://spec.commonmark.org/0.31.2/)
- [GitHub Flavored Markdown Spec](https://github.github.com/gfm/)
- [A formal spec for GitHub Flavored Markdown](https://github.blog/engineering/user-experience/a-formal-spec-for-github-markdown/)
