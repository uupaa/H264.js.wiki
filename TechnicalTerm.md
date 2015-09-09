## MPEG-1

- ES (Elementary Stream)
  - エンコードされた Video や Audio データ
- PTS (Presentation Time Stamp)
  - コンテンツをいつ出力するかを指定したタイムスタンプ情報。映像と音声の同期のために必要となる
  - STC が PTS の示す時刻になるとデコード結果を映像や音声として出力する
  - 33bits
- SCR (System Clock Reference)
  - ストリーム上でのシステムクロック情報
  - 33bits
- DeMUX (Demultiplexer)
  - 映像データと音声データを分離する
- STC (System Time Clock)
  - システム基準時刻。内部クロック
- 90kHz
  - MPEG-1のクロックはすべて90kHz単位。STC,SCR,PTS も90KHzを基礎単位とする時刻情報
- STD (System Target Decoder)
  - MPEG-1の仮想的なデコーダモデル

```
         +----+----+
Audio ES | A1 | A2 |
         +----+----+

         +----+----+
Video ES | V1 | V2 |
         +----+----+

           +-----+----+ +-----+----+ +-----+----+ +-----+----+ +-----
Packet     | PH1 | A1 | | PH2 | V1 | | PH3 | A2 | | PH4 | V2 | | ....
           +-----+----+ +-----+----+ +-----+----+ +-----+----+ +-----
                        ↓                       ↓
           +-----+------+-----------------------+------+------+----------
Pack       | SH1 | PKH1 | Some Packets          | PKH2 | .... | ... 
           +-----+------+-----------------------+------+------+----------
```

- Pack
  - PKH と 1つ以上の Packet から構成されています。SH を含む事もできます
- Packet
  - PH と ES から構成されています。PH には PTS や DTS が含まれる場合があります
- PH (Packet Header)
  - Packet の情報を格納するヘッダです
- PKH (Pack Header)
  - SCR を含みます
  - 0x000001 で開始します
- SH (System Header)
  - 制御フラグ, 伝送レート, バッファ制御情報などが含まれます。可変長です
  - 0x000001BB で開始します。図3-10参照

- LipSync
  - MPEG-1 においては、音声と映像にずれが発生した場合は、音声を基準にずれを修正します
  - これは人間が音のずれに対してより敏感なためです

  
## H.264/AVC

H.264/AVC の Spec は、[ITU-T](http://www.itu.int/rec/T-REC-H.264-201201-S) から pdf を無料でダウンロードできる。  
ISO/IEC では同じものを有料で販売している。

- VCL (Video Coding Layer)
  - ビデオ符号化レイヤ, 動画符号化を扱う、前段のシステム
- NAL (Network Abstraction Layer)
  - 符号化した情報を伝送/蓄積を行う次段のシステム


```
Source   |       ↓ 映像ソース
---------|--------------------
VCL      |       ↓ 符号化データ
---------|--------------------
NAL      |       ↓ スタートコードの付与, バストストリームへの変換
---------|--------------------
MPEG2-TS |       ↓ 

```

- RBSP (Raw Byte Sequence Payload)
  - 圧縮済みの動画の生データ
  - 長さは byte アライメント
    - 長さが 8の倍数以外だったら、RBSP の末尾に RBSP_trailng_bits を付与し byte アラインを行う
- RBSP_trailng_bits (RBSP の末尾に配置する詰め物)
  - 先頭が 1 で、それ以降は 0 のビット列
    - 7bit の隙間がある場合は、0b1000000 で埋める
    - 4bit の隙間がある場合は、0b1000    で埋める
    - 2bit の隙間がある場合は、0b10      で埋める
    - 1bit の隙間がある場合は、0b1       で埋める
- NAL Unit
  - NAL Header + RBSP
- NAL Header
  - 長さは 1 byte, 先頭が 0 で、
  - nal_ref_idc (参照ピクチャとなるスライスが含まれているかどうか)
  - nal_unit_type (NAL Unit の type を示す識別子)

    | nal_unit_type | Subject |
    |---------------|-----------------------------------------|
    | 0             | 未定義                                  |
    | 1             | IDR 以外のピクチャの一部(スライス)        |
    | 2             | データパーティショニングAで符号化されたスライス |
    | 3             | データパーティショニングBで符号化されたスライス |
    | 4             | データパーティショニングCで符号化されたスライス |
    | 5             | IDR ピクチャ |
    | 6             | SEI |
    | 7             | SPS |
    | 8             | PPS |
    | 9             | AU デリミタ |
    | 10            | End of Sequence |
    | 11            | End of Stream   |
    | 12            | Filler Data (フォーマットを整えるために挿入される詰め物。ダミーデータ) |
    | 13            | SPS拡張, FRExt で使用 |
    | 14 .. 18      | Reserved |
    | 19            | 補助スライス, FRExt で使用 |
    | 20 .. 23      | Reserved |
    | 24 .. 31      | 未定義 |

- IDR Picture (Instantaneous Decoding Refresh)
  - 先頭の画像。アニメーションで言うところの Key Frame となる画像。それ単体で成立する画像を意味します
- SPS (Sequence Parameter set)
  - シーケンス全体のパラメタです。ヘッダ情報です
  - 省略が可能です。省略されている場合は、それまでに現れた最後(latest)の SPS を流用します
- PPS (Picture Parameter set)
  - ピクチャ全体のパラメタです
  - 省略が可能です。省略されている場合は、それまでに現れた最後(latest)の PPS を流用します
- SEI (Supplemental Enhancement Information)
  - VCL の符号化には必要がない付加情報です
  - ユーザデータなども SEI に格納することができます
- AU デリミタ (Access Unit Delimiter)
  - アクセスユニットの先頭を示します
  - アクセスユニットに含まれるスライスの種類が格納されています
- End of Sequence
  - シーケンスの終端を示します
- End of Stream
  - 映像/音声ストリーム全体の終端を示します
- Filler Data
  - データ量が少なすぎ、Spec を満たせない場合に挿入されるデータです

