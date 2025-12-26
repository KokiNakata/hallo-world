# MT5-US-Market-Open-EA

米国市場寄り付き直後30分スキャルピングEA（ORB + VWAP戦略）

## 概要

このExpert Advisor（EA）は、米国市場の寄り付き直後の値動きを利用した短期スキャルピング戦略を実装しています。Opening Range Breakout（ORB）とVWAP（Volume Weighted Average Price）を組み合わせた手法により、市場の初動を捉えることを目的としています。

## 戦略の特徴

- **対象時間帯**: 米国市場オープン直後30分間
- **主要指標**:
  - Opening Range Breakout (ORB)
  - VWAP (Volume Weighted Average Price)
- **取引スタイル**: スキャルピング（短期売買）

## ディレクトリ構造

```
MT5-US-Market-Open-EA/
├── src/                    # ソースコード
│   └── Include/           # インクルードファイル
├── settings/              # EA設定ファイル
├── docs/                  # ドキュメント
│   └── backtest_results/  # バックテスト結果
└── README.md             # このファイル
```

## 使用方法

（開発中）

## バックテスト結果

バックテスト結果は `docs/backtest_results/` ディレクトリに保存されます。

## 必要要件

- MetaTrader 5
- 米国市場の取引可能な証券会社口座

## ライセンス

（未定）

## 免責事項

このEAは教育目的で作成されています。実際の取引に使用する場合は、十分なバックテストとデモ取引を行った上で、自己責任でご使用ください。
