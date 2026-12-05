---
title: 論文
date: 2026-12-05
type: landing
sections:
  - block: markdown
    content:
      title: '論文'
      text: |-
        2010年以降の査読付き論文・総説・著書を掲載しています。
        これ以前の論文や学会発表を含む全業績は、
        [研究者総覧 TRIOS](https://trios.tsukuba.ac.jp/researcher/0000000673)および
        [研究室の業績ページ](https://dora.bk.tsukuba.ac.jp/results.html)をご覧ください。
    design:
      columns: '1'
  - block: collection
    content:
      title: 著書
      filters:
        folders:
          - publications
        publication_type: 'book'
      count: 0
    design:
      view: citation
  - block: collection
    content:
      title: 学術論文
      filters:
        folders:
          - publications
        publication_type: 'article-journal'
      count: 0
    design:
      view: citation
  - block: collection
    content:
      title: 国際会議プロシーディングス
      filters:
        folders:
          - publications
        publication_type: 'paper-conference'
      count: 0
    design:
      view: citation
---
