# Carriage Return Calculator
## 基本操作
電卓のメモリ機能を覚えやすく使いやすくしました。<br>
下図赤枠部分がメモリです。<br>
M+の代わりに ![btn-pcr](images/btn-pcr.png "+改行")<br>
M-の代わりに ![btn-pcr](images/btn-mcr.png "-改行")を押すと入力中の値あるいは式がメモリに追加されます。<br>
![crc010](images/crc010.png "Carriage Return Calculator")
![btn-pcr](images/btn-pcr.png "+改行")と![btn-pcr](images/btn-mcr.png "-改行")を押し間違えたら下図赤枠部分をクリックすると符号が反転します。<br>
![crc020](images/crc020.png "符号変更")<br>
![btn-sigma](images/btn-sigma.png "Σ")を押すとメモリ内の合計値（Grand total）が入力欄に表示されます。その値を残して再利用したい場合は![btn-pcr](images/btn-pcr.png "+改行")でメモリ内に追加します。<br>
「MR/RM」ボタンは無いので ![btn-sigma](images/btn-sigma.png "Σ") あるいは必要に応じて ![btn-sigma](images/btn-clipboard.png "クリップボード") を利用します。

## 履歴画面
![crc-history](images/crc-history.png "改行電卓　履歴画面")<br>
履歴に残したまま行の値のコピーが可能です。<br>

## ゴミ箱
![crc-trash](images/crc-trash.png "改行電卓　ゴミ箱画面")<br>
クリップボードのアイコンがアクティブになっていますが使えません。<br>
戻るボタンはゴミ箱に入っているのがカードか行かによって動きが異なります。<br>
カードの場合は現在のメモリと入れ替わります。<br>
行の場合は現在のメモリに追加されます。<br>
ただし、1行だけのカードの場合は行削除した場合と同じ見た目で区別できません…<br>


## 削除ボタンの説明
赤いボタンはすべて削除用のボタンです。<br>
![btn-CA](images/btn-CA.png "Clear All")<br>
一番危険なボタンです。ゴミ箱を含めすべてのデータが消えます。電卓の初期化ボタンです。

![btn-CM](images/btn-CM.png "Clear Memory")<br>
現在のメモリをクリアし、履歴へ移動します。<br>

![btn-CL](images/btn-CL.png "Clear Line")<br>
下図赤枠部分の式をクリアします。クリア前の情報はゴミ箱へは入りません。<br>
![crc030](images/crc030.png "Clear Line")<br>

![btn-CE](images/btn-CE.png "Clear Entry")<br>
下図赤枠部分の式をクリアします。クリア前の情報はゴミ箱へは入りません。<br>
![crc040](images/crc040.png "Clear Entry")<br>