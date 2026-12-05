---
title: 装置・手法
summary: 光波駆動STM装置と、研究室で利用できる解析ツール。
date: 2026-12-05
type: page
show_date: false
---

共同研究や試料提供をご検討いただく際の参考として、研究室で利用できる装置をまとめています。

<style>
.lab-gallery{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:1.25rem;margin:1.75rem 0;}
.lab-gallery figure{margin:0;}
.lab-gallery img{width:100%;height:230px;object-fit:cover;border-radius:.5rem;display:block;}
.lab-gallery figcaption{margin-top:.5rem;font-size:.875rem;line-height:1.5;opacity:.78;}
@media (max-width:640px){.lab-gallery img{height:200px;}}
</style>

<div class="lab-gallery">
  <figure>
    <img src="/img/instr-stm-system.jpg" loading="lazy"
         alt="防音ブース内のアクティブ除振台に設置された走査トンネル顕微鏡の超高真空チャンバー">
    <figcaption>UNISOKU USM1400。準備槽と顕微鏡槽を防音ブース内のアクティブ除振台上に設置しています。</figcaption>
  </figure>
  <figure>
    <img src="/img/instr-stm-head.jpg" loading="lazy"
         alt="2対のレンズステージを搭載した走査トンネル顕微鏡ヘッドの近接写真">
    <figcaption>顕微鏡ヘッド。トンネル接合への光学アクセスをもち、2対のレンズステージと <em>f</em> = 30 mm のTsurupicaレンズマウントを搭載しています。</figcaption>
  </figure>
  <figure>
    <img src="/img/instr-thz-optics.jpg" loading="lazy"
         alt="顕微鏡クライオスタット周辺に組まれたテラヘルツ光学系">
    <figcaption>顕微鏡に結合したテラヘルツ光学系。測定は80 Kから室温まで行えます。</figcaption>
  </figure>
  <figure>
    <img src="/img/instr-laser.jpg" loading="lazy"
         alt="光学定盤上のCoherent Monacoフェムト秒レーザー">
    <figcaption>励起光源のCoherent Monaco（1035 nm）。テラヘルツ発生とポンプ光の両方に用いています。</figcaption>
  </figure>
</div>

## 光波駆動STM装置

| | |
|---|---|
| 顕微鏡 | UNISOKU USM1400（トンネル接合への光学アクセスあり） |
| コントローラ | RHK R10 |
| 温度 | 80 K – 300 K |
| 除振 | アクティブ除振台、防音ブース内に設置 |
| ヘッド部の光学系 | 2対のレンズステージ、*f* = 30 mm Tsurupicaレンズマウント |

## テラヘルツ発生と検出

| | |
|---|---|
| 励起レーザー | Coherent Monaco — 基本波1035 nm、第二高調波517 nm、約300 fs |
| 繰り返し周波数 | 10 kHz – 50 MHz |
| テラヘルツ発生 | ニオブ酸リチウムによる光整流（傾斜パルス面方式） |
| 検出 | 駆動電流のロックイン検出、音響光学変調 |

## 制御・解析ソフトウェア

時間分解測定の装置制御は、遅延ステージ・ロックイン検出・顕微鏡コントローラを
統合した単一のPythonアプリケーションで行っています。データ解析にはIgor Proを用いており、
RHK SM4ファイルのブラウザを研究室内で開発しています。
