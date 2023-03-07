# `node` のバージョン

```
Gatsby requires Node.js 18.0.0 or higher (you have v14.19.3).
Upgrade Node to the latest stable release: https://gatsby.dev/upgrading-node-js
```

```
nodebrew install-binary v19.4.0
nodebrew use v19.4.0
nodebrew ls
```

# `gatsby` バージョンアップ

2.26.1->5.7.0

バージョンが違いすぎるので、
空で作って記事をコピーすることにする。

https://www.gatsbyjs.com/starters/gatsbyjs/gatsby-starter-blog

```
npm install -g gatsby-cli    
npx gatsby new gatsby-starter-blog https://github.com/gatsbyjs/gatsby-starter-blog
```

`content` ディレクトリは変わってないのでそのまま動きそう

# バージョン2で加えた変更

- src
  - components
    - bio.js
      - プロフィールを変更している
  - pages
    - 404.js
      - 文言の変更をしている
- LICENSE
  - 変えてない
- gatsby-browser.js
  - 変えてない
- gatsby-config.js
  - blogの説明など
  - pathPrefix
    - 14d35c5afbc8c3b1358144b7686d614cafa76988
  - gatsby-remark-code-titles
    - f483ffcd9a3e13f429d2ab427bf2056aa07f8acb
- gatsby-node.js
  - 変えてない
- gatsby-ssr.js
  - 新規ファイル
- package.json
  - pathPrefix
  - gatsby-remark-code-titles
  - gh-pages
- package-lock.json
  - 触らない
- README.md
  - そのままコピーする
- static
  - 変えてない
