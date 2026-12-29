# 4基用Hフレーム · 1450 mm一体型

[English](./README.md) | [中文](./README_zh.md) | [Deutsch](./README_de.md) | [日本語](./README_ja.md)

[分割式と八木の共通組立手順](../README_ja.md) · [従来版の文書とファイル](https://github.com/XianmingFeng/one-man-432mhz-eme-array/tree/0c882439c993069b2203e9e993ba80faaa275b54)

水平管1本と従来の上下2分割の三脚クランプを使う構成です。下表のマストとヒンジ用治具2組を組み合わせます。Ø6 mmボタン穴の治具は分割式と共通です。

## 部品と穴あけ

| STEPモデル | 材料 | 数量 | 治具と印刷条件 |
|---|---|---|---|
| [水平管](../../CAD/aluminum_pipe/stacking_horizontal_spreader.step) | 30×30×1 × 1450 mm | 1 | [片面3穴](../../CAD/3d_print/drilling_jig/spreader_drill_jig.step) |
| [マスト](../../CAD/aluminum_pipe/stacking_vertical_mast.step) | 25×25×1 × 650 mm | 4 | [ヒンジ端](../../CAD/3d_print/drilling_jig/mast_drill_jig_hinge.step) · [ボタン端](../../CAD/3d_print/drilling_jig/mast_drill_jig_pin.step) |
| [spreader_mount_upper](../../CAD/3d_print/spreader_mount/spreader_mount_upper.step) · [spreader_mount_lower](../../CAD/3d_print/spreader_mount/spreader_mount_lower.step) | PETG | 1 + 1 | [印刷設定](../../CAD/3d_print/spreader_mount/README.md#日本語-japanese) |

片面ずつ加工し、治具を締めたまま管と一緒に反転します。水平管は両端とも端面から22.5 mmの中心に1穴、58 mmの位置で左右10.5 mmに各1穴、上下面に加工します。マストはヒンジ端から8 mmで左右7 mmに各1穴、**24.5 mm**の中心に1穴です。以上はすべてØ5.2 mmです。反対端は13 mmの位置で同じ一対の面にØ6 mmのボタン穴を開けます。

長さ80 mmを超える長穴付きクイックシューと対応する1/4インチ三脚ねじを使います。ヒンジ4個にはM5×6丸頭ブラインドリベットを計24本使います。

### ステップ 6.1: Hフレームの組み立て

![1450 mm一体型水平管と各ヒンジの3穴ずつの配置](../../images/h_frame/legacy-frame.png)

1.  **角パイプを並べる**　長さ1450mmの水平スプレッダーを平らな場所に置き、両端に長さ650mmの垂直マストを2本ずつ並べます。各マストはØ5.2mmの穴が3個ある端をヒンジ側に、Ø6mmの穴がある端を外側に向けます。
2.  **ヒンジを仮止めする**　90°折りたたみテーブル脚用ヒンジを左用2個、右用2個、写真のように配置します。仮止めして、4本のマストが水平スプレッダーに沿って折りたためることと、開いたときに90°でロックすることを確認します。
3.  **リベットで固定する**　3つの穴をそれぞれ合わせます。ヒンジ1個につき水平スプレッダー側に3本、垂直マスト側に3本のM5x6丸頭ブラインドリベットを使います。合計24本です。
4.  **抜け止めを取り付ける**　各マストの外端からV字形のスプリングクリップを1個ずつ入れます。端から13mmの位置にあるØ6mmの穴からボタンを出します。押して離すと元に戻ることを確認します。
5.  **三脚に取り付ける**　水平スプレッダーの中央を[上下のクランプ](../../CAD/3d_print/spreader_mount/README.md#日本語-japanese)のV溝で挟み、四隅を均等に締めます。下側のクランプを長穴付きのクイックリリースプレートに固定し、雲台に装着してロックします。
