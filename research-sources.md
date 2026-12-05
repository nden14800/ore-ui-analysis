# 調査メモ（2026-12-05）

## UI本文・タイポグラフィの根拠

- W3C, WCAG 2.2: 通常サイズの文字は最低コントラスト比4.5:1、大きな文字は3:1。文字サイズ変更は最大200%まで内容・機能を損なわないことがSC 1.4.4で求められる。UIのアクセシビリティ要件は評価基準であり、このサイトの適合を自動的に保証するものではない。
  - https://www.w3.org/TR/WCAG22/
  - https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- Nielsen Norman Group, “Legibility, Readability, and Comprehension: Making Users Read Your Words” (2015): 可読性は文字の視認性、文章の複雑さ、意味理解を区別し、十分な文字サイズとコントラスト、明瞭な書体、短く平易な文、スキャンしやすい見出しを推奨。
  - https://www.nngroup.com/articles/legibility-readability-comprehension/
- Nielsen Norman Group, “Typography for Glanceable Reading: Bigger Is Better” (2017): 孤立した短い語の一瞥読みを扱う実験では大きく通常幅の文字が有利だったが、著者自身が長文の可読性へ結果を一般化しないよう制約を説明している。
  - https://www.nngroup.com/articles/glanceable-fonts/

## Bedrock更新情報の例

- Minecraft Bedrock Edition 26.40公式リリースノート（2026-08-04）には、UI節でレシピブックのスクロール性能改善、入力領域の不一致修正、複数のUI不具合・ソフトロック修正等が列挙されている。これは特定ビルドの修正記録であり、Ore UI全体の性能・因果関係を証明するものではない。
  - https://feedback.minecraft.net/hc/en-us/articles/47787720931213-Minecraft-Bedrock-Edition-26-40

## 記述上の注意

上記資料は本文の可読性設計と出典の示し方の根拠として使用。既存ドラフト内のチケット状態・性能値・脆弱性の詳細を新たに実証したものではない。