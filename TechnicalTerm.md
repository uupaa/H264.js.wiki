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
