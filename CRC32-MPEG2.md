MPEG-2 の CRC32 は CRC32/MPEG2 と呼ばれ、通常の CRC32 とは計算式と初期値が異なります。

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


