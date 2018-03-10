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

```
RoadDamageDataset
|-- Adachi
|   |-- Annotations # アノテーションがXML形式で格納されている
|   |-- ImageSets
|   |   `-- Main    # JPEGImages/Annotations 内のどのデータが
                    # train/val になるかを指定している 
|   |-- JPEGImages  # 画像データが入っている
|   `-- labels      # テキストファイルが入っているが学習にもテストにも使っていない
|-- Chiba           # 他の地区についてもフォーマットは同じ
|   |-- ...
|-- Ichihara
|   |-- ...
|-- Muroran
|   |-- ...
|-- Nagakute
|   |-- ...
|-- Sumida
|   |-- ...
|-- Numazu
|   |-- Annotations
|   |-- Annotations-original  # Numazuにだけoriginalのアノテーションが含まれているが
                              # こちらは学習には使っていない
|   |-- ImageSets
|   |   `-- Main
|   |-- JPEGImages
|   `-- labels
|-- All              # 全地区のデータを統合して格納している
    |-- Annotations
    |-- ImageSets
    |   `-- Main
    |-- JPEGImages
    `-- labels
```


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