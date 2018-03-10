# Road Damage Dataset
入手元
https://s3-ap-northeast-1.amazonaws.com/mycityreport/RoadDamageDataset.tar.gz

## 地域毎のデータ枚数

| location | train |  val |
|:---------|:------|:-----|
| Adachi   | 1320  |  330 |
| Chiba    |  373  |   94 |
| Ichihara |  203  |   51 |
| Muroran  | 1716  |  429 |
| Nagakute | 1092  |  274 |
| Numazu   | 1625  |  407 |
| Sumida   |  911  |  228 |
| All      | 7240  | 1813 |

# データセット情報
データを展開した後のディレクトリ構成や、ファイル構成を書いてください。

## ディレクトリ構成


## ファイル構成
個別のアノテーションデータがどこにあるのか。一覧のリストはどれか
訓練用とテスト用がどうわかれているか。

## データフォーマット
一つ画像を選んでもらい、それに対応するアノテーション情報(xml)を貼り付けてください。

xmlに何の情報が含まれているかを簡単に書いてください。座標に関しても、何か変換が入るのか、ピクセル座標をそのまま使っているのか。
VOCは左上が(1,1)だったと記憶していますが、このデータもそうでしょうか。

# データ例
イメージがわきやすいように、ロケーション毎に一枚選んで、貼り付けてもらえますか。

- Adachi
- Chiba
- Muroran
- Ichihara
- Sumida
- Nagakute
- Numazu