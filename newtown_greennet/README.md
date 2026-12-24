# ニュータウンの樹冠のつながり方（試算）

多摩・港北・千葉の3つのニュータウンについて、区域の樹冠が周りの樹林とどうつながるかを地図で見るための静的な WebGIS（MapLibre GL JS）。
研究途中の試算で、数値は今後の検討で変わることがある。

## 見られるもの

| レイヤー | ファイル | 中身 |
|---|---|---|
| ニュータウンの区域 | `data/zones.geojson` | 解析に使った3NTの区域 |
| 千葉: 区域界の帯 | `data/chiba_bands.geojson` | 区域界の内側 0〜100m、外側 0〜100m・100〜250m |
| 樹冠パッチ | `data/dpc_<NT>_base.png`、`data/patches_{tama,kohoku,chiba}.json` | 表示は 10m の画像。json はクリックしたときだけ読む形と値。シジュウカラ（分散距離 400m）の樹冠パッチ。`dpc` はそのパッチを取り除いたときの PC の減り（%、パッチの中＋流れの2成分）。区域＋3km。形は 5m で単純化 |
| 谷津の斜面林らしい樹冠 | `data/yatsu_chiba.png` | 傾斜 5°以上・台地面から 5m 以上低い・1976 年の田から 150m 以内の樹冠（試算用の仮の基準） |
| 1976 年の田 | `data/chiba_paddy1976.geojson` | 国土数値情報 土地利用細分メッシュ 1976 の「田」 |
| シナリオ | `data/chg_<NT>_<シナリオ>.png`、`data/scenarios.json` | 改善2つ・退廃2つで変える場所と、シナリオごとの ECA・区域の dPC（`newtown_greennet/36_scenarios.py`） |
| シナリオの後の dPC | `data/dpc_<NT>_<シナリオ>.png` | シナリオの後に計算し直した各パッチの dPC を4段に塗った画像（EPSG:3857・10m、5色のパレット PNG） |

シナリオ（どれも「その場所の緑を全部変えたら」という上限の試算。実際の計画ではない）:

- 改善1 公園・緑道に植樹: 区域の中の公園・緑地・緑道の低い緑を樹冠にする
- 改善2 区域の縁に植樹: 区域の内側 0〜100m の帯の低い緑を樹冠にする
- 退廃1 宅地の樹冠が失われる: 区域の中の公園・緑道・道路の外の樹冠を低い緑にする
- 退廃2 区域の外の縁が開発される: 区域の外側 0〜250m の帯の樹冠をなくす

背景（淡色地図・航空写真・色別標高図・陰影起伏図）は国土地理院のタイルを直接読む。

## 作り方

`newtown_greennet/35_webgis_export.py`（非公開の解析コード）・`36_scenarios.py` で計算・書き出しをし、`37_webgis_light.py` で公開用に軽くした（10m の格子のものは画像、画面に入ったニュータウンと選んだシナリオの分だけ読む）。解析は EPSG:6677、出力は EPSG:4326。

ローカルで見るとき:

```
python -m http.server 8765
```

で http://localhost:8765/ を開く（`file://` では GeoJSON を読めない）。

## 出典

- 樹冠: 次のデータを加工して作った 10m の区分
  - 樹高: Meta and World Resources Institute (WRI) - 2026. Version 2 High Resolution Canopy Height Maps (CHMv2). Source imagery for CHM © 2016 Vantor. ライセンス [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（[AWS Open Data Registry](https://registry.opendata.aws/dataforgood-fb-forestsv2/)、Brandt et al. 2026, *Scientific Data* 13:1613, doi:10.1038/s41597-026-07882-0）
  - NDVI: Contains modified Copernicus Sentinel data 2020
  - JAXA 高解像度土地利用土地被覆図 2020
  - 建物: Overture Maps（© OpenStreetMap contributors、ODbL を含む）
- 標高: 国土地理院 基盤地図情報 数値標高モデル 10m（標高タイル）
- 1976 年の土地利用: 国土数値情報 土地利用細分メッシュ（L03-b、1976 年）
- 背景地図: 国土地理院
