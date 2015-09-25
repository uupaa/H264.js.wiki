# MPEG-1

## ES (Elementary Stream)
エンコードされた Video や Audio データ

## PTS (Presentation Time Stamp)

- コンテンツをいつ出力するかを指定したタイムスタンプ情報。映像と音声の同期のために必要となる
- STC が PTS の示す時刻になるとデコード結果を映像や音声として出力する
- 33bits

## SCR (System Clock Reference)

- ストリーム上でのシステムクロック情報
- 33bits

## DeMUX (Demultiplexer)

- 映像データと音声データを分離する

## STC (System Time Clock)

- システム基準時刻。内部クロック
    - 90kHz
        - MPEG-1のクロックはすべて90kHz単位。STC,SCR,PTS も90KHzを基礎単位とする時刻情報

## STD (System Target Decoder)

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

## LipSync

- MPEG-1 においては、音声と映像にずれが発生した場合は、音声を基準にずれを修正します
- これは人間が音のずれに対してより敏感なためです


# MPEG2-TS

## MPEG-2 PS

MPEG-2 PS はデータを自由に高速に読み込みができるメディア(DVD, HDD)用の規格です。
一方 MPEG-2 TS は、地上波や通信経路などエラーの検出が必要な環境を想定しています。

## MPEG-2 TS

MPEG 2-TS には映像/音声以外の余計な情報が含まれるため、保存には向きません。
MPEG 2-TS は様々なフォーマットの映像を内包できる仕様です。MPEG2 以外にも、
H.264やAACなどをペイロードに格納することができます。

- MPEG-2 TS は 13818-1:2000 (ISO/IEC) または H.222.0 (ITU-T Rec) として規格化されています
- H.264 を扱うために拡張された MPEG-2 TS は 13818-1:2000 (E) として規格化されています

- MPEG2-TS packet image
    - TH: Transport stream Header
    - PES: Packetized Elementary Stream (MPEG2 term)

        ```
           +----+---------------+----+---------------+----
           | TH |      PES      | TH |     PES       | ...
           +----+---------------+----+---------------+----

            ~~~~~~~~~~~~~~~~~~~~ = MPEG-2 TS Packet
        ```

- MPEG-2 TS Packet (`Packet`)
    - 規格では 188 bytes ( 4 bytes header + 184 bytes payload ) ですが、
      192 bytes や 204 bytes に拡張され利用されている事があります。
      多くの実装が 188 bytes 以外を読み込めるようになっています。
      地デジにおける取り決めは http://www.arib.or.jp/english/html/overview/doc/2-STD-B31v1_7.pdf (P107)を参照のこと。

```
payload_unit_start_indicator = 1
+-----------+------------------+--------------+
| HEADER(4) | pointer_field(1) | PAYLOAD(183) |
+-----------+------------------+--------------+

payload_unit_start_indicator = 0
+-----------+--------------+
| HEADER(4) | PAYLOAD(184) |
+-----------+--------------+
```

- PES
  - [Packetized elementary stream](https://en.wikipedia.org/wiki/Packetized_elementary_stream)


## PSI/SI (13 bits)

```
Program Specific Information / Service Information.
PID === 0x0000 -> `PAT` Program Association Table
PID === 0x0001 -> `CAT` Conditional Access Table
PID === 0x0002 ->       Transport Stream Description Table
PID === 0x0003 ->       IPMP Control Information Table
PID === 0x0004 -> Reserved
          :
PID === 0x000F -> Reserved
PID === 0x0010 -> Network_PID or Program_map_PID or elementary_PID. PSI/SI では `NIT` として使用
PID === 0x0011 -> Network_PID or Program_map_PID or elementary_PID. PSI/SI では `SDT` として使用
PID === 0x0012 -> Network_PID or Program_map_PID or elementary_PID. PSI/SI では `EIT` として使用
PID === 0x0014 -> Network_PID or Program_map_PID or elementary_PID. PSI/SI では `TOT` として使用
PID === 0x0024 -> Network_PID or Program_map_PID or elementary_PID. PSI/SI では `BIT` として使用
          :
PID === 0x1FFE -> Network_PID or Program_map_PID or elementary_PID.
PID === 0x1FFF -> Null packet
```

## Channel

- MPEG2 では Channel (番組) はProgram と呼ばれます

## payload_unit_start_indicator

> The payload_unit_start_indicator is a 1-bit flag which has normative
> meaning for Transport Stream packets that carry PES packets (refer to 2.4.3.6)
> or PSI data (refer to 2.4.4).
>
> When the payload of the Transport Stream packet contains PES packet data,
> the payload_unit_start_indicator has the following significance:
> a '1' indicates that the payload of this Transport Stream packet will
> commence with the first byte of a PES packet and a '0' indicates
> no PES packet shall start in this Transport Stream packet.
>
>     Payload が PES パケットデータを含んでいる場合は、
>     payload_unit_start_indicator は以下のように解釈されます。
>
>     - 1なら、ペイロードに PES パケットの先頭が含まれています。
>     - 0なら、ペイロードに PES パケットの先頭は含まれていません。
>
> If the payload_unit_start_indicator is set to '1',
> then one and only one PES packet starts in this Transport Stream packet.
> This also applies to private streams of stream_type 6 (refer to Table 2-34).
>
> When the payload of the Transport Stream packet contains PSI data,
> the payload_unit_start_indicator has the following significance:
>
>     Payload が PSI データを含んでいる場合は、
>     payload_unit_start_indicator は以下のように解釈されます。
>
>     - PSIセクションの最初の1バイトを含んでいる場合は、1になります。
>       この場合は、パケットのヘッダとペイロードの間に pointer_field (1byte)が挿入されます
>
>       ```
>       | header(4byte) | pointer_field(1byte) | payload (183byte) |
>       ```
>
>     - PSIセクションの最初の1バイトを含んでいない場合は、0になります。
>       この場合は、パケットのヘッダとペイロードの間に pointer_field (1byte)が挿入されません
>
>       ```
>       | header(4byte) | payload (184byte) |
>       ```
>
> if the Transport Stream packet carries the first byte of a PSI section,
> the payload_unit_start_indicator value shall be '1',
> indicating that the first byte of the payload of this Transport Stream packet carries the pointer_field.
> If the Transport Stream packet does not carry the first byte of a PSI section,
> the payload_unit_start_indicator value shall be '0',
> indicating that there is no pointer_field in the payload.
> Refer to 2.4.4.1 and 2.4.4.2.
> This also applies to private streams of stream_type 5 (refer to Table 2-34).


# H.264/AVC

H.264/AVC の Spec は、[ITU-T](http://www.itu.int/rec/T-REC-H.264-201201-S) から pdf を無料でダウンロードできる。  
ISO/IEC では同じものを有料で販売している。

## VCL (Video Coding Layer)
ビデオ符号化レイヤ, 動画符号化を扱う、前段のシステム

## NAL (Network Abstraction Layer)

符号化した情報を伝送/蓄積を行う次段のシステム

```
Source   |       ↓ 映像ソース
---------|--------------------
VCL      |       ↓ 符号化データ
---------|--------------------
NAL      |       ↓ スタートコードの付与, バストストリームへの変換
---------|--------------------
MPEG2-TS |       ↓ 

```

## RBSP
Raw Byte Sequence Payload

- 圧縮済みの動画の生データ
- 長さは byte アライメント
    - 長さが 8の倍数以外だったら、RBSP の末尾に RBSP_trailng_bits を付与し byte アラインを行う

## RBSP_trailng_bits

RBSP の末尾に配置する詰め物です。

- 先頭が 1 で、それ以降は 0 のビット列
    - 7bit の隙間がある場合は、0b1000000 で埋める
    - 4bit の隙間がある場合は、0b1000    で埋める
    - 2bit の隙間がある場合は、0b10      で埋める
    - 1bit の隙間がある場合は、0b1       で埋める

## NAL Unit
- NAL Header + RBSP

## NAL Header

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

## IDR Picture
Instantaneous Decoding Refresh

- 先頭の画像。アニメーションで言うところの Key Frame となる画像。それ単体で成立する画像を意味します

## SPS
Sequence Parameter set

- シーケンス全体のパラメタです。ヘッダ情報です
- 省略が可能です。省略されている場合は、それまでに現れた最後(latest)の SPS を流用します

## PPS
Picture Parameter set

- ピクチャ全体のパラメタです
- 省略が可能です。省略されている場合は、それまでに現れた最後(latest)の PPS を流用します

## SEI
Supplemental Enhancement Information

- VCL の符号化には必要がない付加情報です
- ユーザデータなども SEI に格納することができます

## AU デリミタ
Access Unit Delimiter

- アクセスユニットの先頭を示します
- アクセスユニットに含まれるスライスの種類が格納されています

## End of Sequence
シーケンスの終端を示します

## End of Stream
映像/音声ストリーム全体の終端を示します

## Filler Data
データ量が少なすぎて規格の仕様を満たせない場合に挿入される無意味なデータです

## VCL NAL ユニットと 非VCL NAL ユニット
- VCL NAL ユニットとは、nal_unit_type が 1 〜 5 のもので、VCL で生成された NAL ユニットを意味します
- 非VCL NAL ユニットとは、SPS や PPS の事で、nal_unit_type が 6以上のものを意味します

## シーケンス

### NAL Unit

```cpp
nal_unit( NumBytesInNALunit ) {                             Categories  Descriptor

    forbidden_zero_bit                                      All         f(1)        1 bit, 常に 0
    nal_ref_idc                                             All         u(2)        2 bit, 0 以外なら参照すべき idc があります
    nal_unit_type                                           All         u(5)        5 bit, 
    NumBytesInRBSP = 0
    nalUnitHeaderBytes = 1
    if ( nal_unit_type == 14 || nal_unit_type == 20 ) {
        svc_extension_flag                                  All         u(1)
        if( svc_extension_flag ) {
            nal_unit_header_svc_extension( )                All             // specified in Annex G
        } else {
            nal_unit_header_mvc_extension( )                All             // specified in Annex H
        }
        nalUnitHeaderBytes += 3
    }
    for( i = nalUnitHeaderBytes; i < NumBytesInNALunit; i++ ) {
        if( i + 2 < NumBytesInNALunit && next_bits( 24 ) == 0x000003 ) {
            rbsp_byte[ NumBytesInRBSP++ ]                   All         b(8)
            rbsp_byte[ NumBytesInRBSP++ ]                   All         b(8)
            i += 2
            emulation_prevention_three_byte                 All         f(8)    // equal to 0x03
        } else {
            rbsp_byte[ NumBytesInRBSP++ ]                   All         b(8)
        }
    }

}
```

### 圧縮データの階層構造

1. シーケンスレイヤ
    - シーケンスデータ。圧縮された画像データ

      ```
      +-------+----+   +-------+----+   +-------
      | GOP   | SH | + | GOP   | SH | + | ....
      +-------+----+   +-------+----+   +-------
      ```

2. GOP レイヤ
    - 15枚程度の Bピクチャ, Pピクチャ, Iピクチャ をまとめたもの

      ```
      +-------+   +---++---++---++---++---++---++---++---+     +---+
      | GOP   | = | B || P || B || P || B || P || B || P | ... | I |
      +-------+   +---++---++---++---++---++---++---++---+     +---+
      ```

3. ピクチャレイヤ
    - 1つのピクチャ(B or P or I)を 16 line でスライスしたもの。 1 line = 1px と考えても良い

      ```
      +-------------------------+
      | slice#1                 | 16 line
      +-------------------------+
      | slice#2                 |
      +-------------------------+
      |      :                  |
      +-------------------------+
      | slice#n                 |
      +-------------------------+
      ```

4. スライスレイヤ
    - 1つのスライスを 16 画素でさらにスライスしたもの。1画素 = 1px と考えても良い


      ```
      +-------------------------+   +----+----+----+----+----+-----+----+
      | slice#n                 | = | MB | MB | MB | MB | MB | ... | MB |
      +-------------------------+   +----+----+----+----+----+-----+----+
      ```

5. マクロブロックレイヤ
    - 1つのマクロブロックは4つのYとCb,Crで構成されている

      ```
               +-----+-----+   +----+   +----+
      +----+   |  Y  |  Y  | + | Cb | + | Cr | 8
      | MB | = |-----+-----+   +----+   +----+
      +----+   |  Y  |  Y  |              8
               +-----+-----+
                    16
      ```

6. ブロックレイヤ
    - 略

- GOP (Group of Picture), 15枚程度の画像群
- SH (Sequence Header), 画像の開始点
- MB (Macro Block), 4つの Y(輝度), 1つの Cb, 1つの Cr で構成される画素情報




##

### CRC32/MPEG2

MPEG2 の CRC32 は、CRC32/MPEG2 と呼ばれ、通常の CRC32 とは計算式と初期値が異なる。

- http://reveng.sourceforge.net/crc-catalogue/all.htm#crc.cat.crc-32-mpeg-2
- http://www.lammertbies.nl/forum/viewtopic.php?t=1398
- ffmpeg の実装
    - https://github.com/FFmpeg/FFmpeg/blob/b5e716ae1322eb018c95988617a0f216e6bc2b30/libavformat/mpegtsenc.c#L130

    ```c
    crc = av_bswap32(av_crc(av_crc_get_table(AV_CRC_32_IEEE),
                            -1, buf, len - 4));
    ```

    - https://github.com/FFmpeg/FFmpeg/blob/7206b94fb893c63b187bcdfe26422b4e026a3ea0/libavutil/crc.h#L41
    - CRC32 テーブル https://github.com/FFmpeg/FFmpeg/blob/7206b94fb893c63b187bcdfe26422b4e026a3ea0/libavutil/crc.c#L206
    - https://github.com/FFmpeg/FFmpeg/blob/7206b94fb893c63b187bcdfe26422b4e026a3ea0/libavutil/crc.c#L297
- 参考リンク
    - http://stackoverflow.com/questions/31585116/crc32-calculation-with-crc-hash-at-the-beginning-of-the-message-in-c