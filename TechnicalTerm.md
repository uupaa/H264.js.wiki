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

           +-----+----+-----+----+-----+----+-----+----+-----
Packet     | PH1 | A1 | PH2 | V1 | PH3 | A2 | PH4 | V2 | ....
           +-----+----+-----+----+-----+----+-----+----+-----
                      ↓                           ↓
         +-----+------+---------------------------+------+------+----------
Pack     | SH1 | PKH1 | Some Packets              | PKH2 | .... | ... 
         +-----+------+---------------------------+------+------+----------
```

- PH (Packet Header)
- PKH (Pack Header)
- SH (System Header)

  


