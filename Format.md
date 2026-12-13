[[Home]] > [[JPEG XR 形式|Format]]

# JPEG XR 形式

JPEG XR のファイル (`.jxr`) の中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_JPEGXR で読みたい人は「レベル 3」から読んでください。
IO_JPEGXR での読み方は [[設計|Design]] と [[利用方|Usage]] にあります。

JPEG XR のファイルは TIFF と同じ形 (ヘッダ、IFD、タグ) です。IFD とタグの一般的な説明は [IO_TIFF の TIFF 形式](https://github.com/yoya/IO_TIFF/wiki/Format) に任せ、ここでは JPEG XR に固有のところを書きます。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | JPEG XR の名前を聞いたことがある人 | JPEG XR とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ヘッダ、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | タグの全一覧と番号の空間、型、タグごとの特別な値、PixelFormat の全一覧 (79 個)、アルファの持ち方、符号化データの先頭とその値 |
| 4. 実務 | 実際のファイルを扱う人 | 読む順序、プロファイル、落とし穴、安全、有名な脆弱性、道具、うんちく |

例に使う `test.jxr` は、[[利用方|Usage]] と同じ 94 バイトの合成データです。ヘッダの直後に PixelFormat の GUID、その後に 5 個のタグを持つ IFD があり、最後に画像データの代わりの 4 バイト (`01 02 03 04`) が続きます。
符号化した本物の画像データは入っていません (手元に JPEG XR のエンコーダが無いため、コンテナの部分だけを Python で作りました)。

# レベル 1: 入門

## JPEG XR とは

JPEG XR は、JPEG の委員会が標準にした静止画の圧縮方式です。規格は ITU-T T.832 と、同じ内容の ISO/IEC 29199-2 で、ITU-T の最初の版は 2009 年 3 月、今の版は 2019 年 6 月のものです。
可逆と非可逆の両方、16 ビットや浮動小数点の画素、アルファチャンネルを扱えます。

T.832 は、符号化データの形 (本体) と、それを入れるファイルの形 (Annex A、タグ形式) を決めています。拡張子は `.jxr` を勧めています。`.wdp` や `.hdp` の拡張子のファイルもあります。

## 全体の形

ファイルは、TIFF と同じく、ヘッダ、IFD (タグの表)、タグの値、画像データでできています。

![JPEG XR ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_JPEGXR/images/jxr-overview.svg)

1. ヘッダ (8 バイト): `II`、0xBC、版 1、最初の IFD の位置。
2. IFD: タグの表。PixelFormat (画素の形)、幅、高さ、画像データの位置と大きさを必ず持つ。
3. 画像データ: 符号化した画像。アルファを別に持つときは、その画像データもある。

# レベル 2: 基礎

## ヘッダ

| 位置 | 大きさ | 内容 |
|---|---|---|
| 0 | 2 | `49 49` (`II`) |
| 2 | 1 | `BC` |
| 3 | 1 | 版 (1) |
| 4 | 4 | 最初の IFD の位置 (ファイルの先頭から。2 の倍数) |

TIFF では 2〜3 バイト目が 42 (`2A 00`) ですが、JPEG XR は `BC 01` です。
バイト順は `II` (リトルエンディアン) だけで、コンテナの中の数はすべてリトルエンディアンです。

IO_TIFF (と、それを継承した IO_JPEGXR) は 2〜3 バイト目を 16 ビットのリトルエンディアンで読むので、`tiffVersion` は 0x01BC になります。

## 実際のバイト列

```
00000000: 4949 bc01 1800 0000 24c3 dd6f 034e fe4b  II......$..o.N.K
00000010: b185 3d77 768d c90c 0500 01bc 0100 1000  ..=wv...........
00000020: 0000 0800 0000 80bc 0400 0100 0000 8002  ................
00000030: 0000 81bc 0400 0100 0000 e001 0000 c0bc  ................
00000040: 0400 0100 0000 5a00 0000 c1bc 0400 0100  ......Z.........
00000050: 0000 0400 0000 0000 0000 0102 0304       ..............
```

- `49 49 bc 01` がヘッダ、`18 00 00 00` が最初の IFD の位置 24 です。
- 8 バイト目から 16 バイトが PixelFormat の GUID です。
- 24 (0x18) バイト目の `05 00` がタグの数 5 で、その後に 12 バイトずつのエントリが続きます。最初のエントリ `01 bc 01 00 10 00 00 00 08 00 00 00` は、タグ 0xBC01、型 1 (BYTE)、個数 16、値の位置 8 です。
- 86 バイト目の `00 00 00 00` が「次の IFD は無い」、90 バイト目からの 4 バイトが画像データです。

## IO_JPEGXR で見る

`sample/jpegxrdump.php` は IFD とタグを表示します ([[利用方|Usage]] の「ダンプする」)。

```
% php sample/jpegxrdump.php -f test.jxr
ByteOrder:II(LittleEndian)
TIFFVersion:0x01BC
IFD:0th
    BaseOffset:24 BaseSize:62
    ExtendOffset:8 ExtendSize:16
    TagTable:(count=5)
        0xBC01: Type:BYTE Count:16 Offset:8 Data: [0]36 [1]195 [2]221 [3]111 [4]3 [5]78 [6]254 [7]75 [8]177 [9]133 [10]61 [11]119 [12]118 [13]141 [14]201 [15]12
        0xBC80: Type:LONG Count:1 Data: [0]640
        0xBC81: Type:LONG Count:1 Data: [0]480
        0xBCC0: Type:LONG Count:1 Data: [0]90
        0xBCC1: Type:LONG Count:1 Data: [0]4
```

JPEG XR のタグは IO_TIFF のタグ名の表に無いので、名前は出ません。

# レベル 3: 詳細

## IFD とエントリ

| 位置 | 大きさ | 内容 |
|---|---|---|
| 0 | 2 | エントリの数 (0 は不可) |
| 2 | 12 × n | エントリ: タグ (2)、型 (2)、個数 (4)、値か値の位置 (4) |
| 2+12n | 4 | 次の IFD の位置 (無ければ 0)。デコーダは 2 つ目以降の IFD を無視してよい |

エントリはタグの小さい順に並べます。値が 4 バイト以内ならエントリの中に、超えるときはファイルの先頭からの位置 (2 の倍数) を入れます。

## 型

| 番号 | 名前 | 大きさ | IO_JPEGXR (IO_TIFF) の型名 |
|---|---|---|---|
| 1 | BYTE | 1 | BYTE |
| 2 | UTF-8 | 1 | ASCII |
| 3 | USHORT | 2 | SHORT |
| 4 | ULONG | 4 | LONG |
| 5 | URATIONAL | 8 | RATIONAL |
| 6 | SBYTE | 1 | SBYTE |
| 7 | UNDEFINED | 1 | UNDEFINED |
| 8 | SSHORT | 2 | SSHORT |
| 9 | SLONG | 4 | SLONG |
| 10 | SRATIONAL | 8 | SRATIONAL |
| 11 | FLOAT | 4 | FLOAT |
| 12 | DOUBLE | 8 | DOUBLE |

番号と大きさは TIFF と同じですが、型 2 は ASCII ではなく UTF-8 の文字列です。

- 0 と 13〜65535 は予約です。デコーダは、その型のエントリのデータを無視します。
- UTF-8 の値は 0 で終わり、0 で区切って複数の文字列を入れられます。個数は最後の 0 まで含めたバイト数で、0 が 2 個続いてはいけません。
- 型 7 (UNDEFINED) を使えるのは、ICC プロファイル (0x8773) と PADDING_DATA (0xEA1C) のタグだけです。
- 数はすべてリトルエンディアン、FLOAT と DOUBLE は ISO/IEC/IEEE 60559 (IEEE 754) の形です。

## タグ

T.832 の Table A.4 のタグの全部です (27 個。必須は 5 個)。

| タグ | T.832 の名前 | 型 | 個数 | 必須 | 内容 |
|---|---|---|---|---|---|
| 0x010D | DOCUMENT_NAME | UTF-8 | 可変 | | 文書名 (TIFF と同じ番号。以下 0x013C まで同じ) |
| 0x010E | IMAGE_DESCRIPTION | UTF-8 | 可変 | | 説明 |
| 0x010F | EQUIPMENT_MAKE | UTF-8 | 可変 | | 機器のメーカー |
| 0x0110 | EQUIPMENT_MODEL | UTF-8 | 可変 | | 機器の機種 |
| 0x011D | PAGE_NAME | UTF-8 | 可変 | | ページの名前 |
| 0x0129 | PAGE_NUMBER | USHORT | 2 | | ページ番号と総ページ数 |
| 0x0131 | SOFTWARE_NAME_VERSION | UTF-8 | 可変 | | ソフトウェアの名前と版 |
| 0x0132 | DATE_TIME | UTF-8 | 20 | | 日時 (`YYYY:MM:DD HH:MM:SS` と 0) |
| 0x013B | ARTIST_NAME | UTF-8 | 可変 | | 作者 |
| 0x013C | HOST_COMPUTER | UTF-8 | 可変 | | 使ったコンピュータ |
| 0x8298 | COPYRIGHT_NOTICE | UTF-8 | 可変 | | 著作権表示 |
| 0xA001 | COLOR_SPACE | USHORT | 1 | | 色空間 (Exif と同じ番号) |
| 0xBC01 | PIXEL_FORMAT | BYTE | 16 | 必須 | 画素の形を表す GUID |
| 0xBC02 | SPATIAL_XFRM_PRIMARY | BYTE, USHORT, ULONG | 1 | | 回転・反転 |
| 0xBC04 | IMAGE_TYPE | ULONG | 1 | | 画像の種類 |
| 0xBC05 | PTM_COLOR_INFO | BYTE | 4 | | 色の情報 |
| 0xBC06 | PROFILE_LEVEL_CONTAINER | BYTE | 可変 | | プロファイルとレベル |
| 0xBC80 | IMAGE_WIDTH | BYTE, USHORT, ULONG | 1 | 必須 | 幅 |
| 0xBC81 | IMAGE_HEIGHT | BYTE, USHORT, ULONG | 1 | 必須 | 高さ |
| 0xBC82 / 0xBC83 | WIDTH_RESOLUTION / HEIGHT_RESOLUTION | FLOAT | 1 | | 解像度 |
| 0xBCC0 | IMAGE_OFFSET | BYTE, USHORT, ULONG | 1 | 必須 | 画像データの位置 (ファイルの先頭から) |
| 0xBCC1 | IMAGE_BYTE_COUNT | BYTE, USHORT, ULONG | 1 | 必須 | 画像データの大きさ |
| 0xBCC2 | ALPHA_OFFSET | BYTE, USHORT, ULONG | 1 | | 別に持つアルファの画像データの位置 |
| 0xBCC3 | ALPHA_BYTE_COUNT | BYTE, USHORT, ULONG | 1 | | 同じく大きさ |
| 0xBCC4 / 0xBCC5 | IMAGE_BAND_PRESENCE / ALPHA_BAND_PRESENCE | BYTE | 1 | | どの周波数帯まで入っているか |
| 0xEA1C | PADDING_DATA | UNDEFINED | 可変 | | 詰め物 (padding) |

ほかに、XMP (0x02BC)、Exif IFD (0x8769)、ICC プロファイル (0x8773) のタグを置けます (T.832 は注で、それぞれ ISO 16684-1、Exif 2.2、ICC の仕様に従うとしています)。

![FIELD_TAG の番号の空間](https://raw.githubusercontent.com/wiki/yoya/IO_JPEGXR/images/jxr-tag-space.svg)

この表に無いタグ (表にあっても型や個数の組み合わせが違うもの) は、番号の範囲で扱いが分かれます。

| 範囲 | 扱い |
|---|---|
| 0x1000〜0x3FFF, 0x5000〜0x7FFF | 将来のための予約。デコーダは読んで捨てる |
| 0x0000〜0x0FFF, 0x4000〜0x4FFF, 0x8000〜0xFFFF | アプリケーションが自由に使える。適合性の判断では無視する。別の用途のファイルに移すときは、意味の分からないものを消すよう勧めている |

エントリはタグの小さい順に並べる決まりがあり (A.7.2)、同じ番号を 2 回置けません。

## タグごとの特別な値

T.832 の A.5〜A.7 から、値に特別な意味があるものを集めました。

| 場所 | 値 | 意味 |
|---|---|---|
| ヘッダの版 (FILE_VERSION_ID) | 1 | ほかの値は予約。HD Photo の試作版 (version 0) は `49 49 BC 00` だった (Microsoft の資料) |
| 最初の IFD の位置、次の IFD の位置、値の位置 | 2 の倍数 | すべて偶数の位置に置く |
| 次の IFD の位置 | 0 | IFD はこれで終わり |
| IFD のエントリの数 | 0 | 予約。0 個の IFD は書けない |
| DATE_TIME | `0000:00:00 00:00:00` か、0 を空白にしたもの | 日時が分からない。時間帯は決めていない |
| COLOR_SPACE | 1 / 0xFFFF | sRGB として扱う / sRGB でないかもしれない。ほかの値は 0xFFFF と同じに扱う。固定小数点・浮動小数点の画素では 1 にしない |
| SPATIAL_XFRM_PRIMARY | 0〜7 | 回転と反転 (下の表)。範囲外は 0 と同じ。このタグがあれば、符号化データの中の SPATIAL_XFRM_SUBORDINATE は無視する |
| IMAGE_TYPE | bit 0 / bit 1 | プレビュー画像か / ページの列の 1 枚か。上位 30 ビットは無視する。画像が 1 枚なら置かない |
| WIDTH_RESOLUTION, HEIGHT_RESOLUTION | 0 か無し | 96 dpi とみなす |
| IMAGE_WIDTH, IMAGE_HEIGHT | | 回転・反転の前の大きさ。符号化データの WIDTH_MINUS1 + 1 と同じ |
| IMAGE_BYTE_COUNT | 0 | ファイルの終わりまでが画像データ |
| ALPHA_OFFSET | | PixelFormat にアルファが無ければ置かない。ALPHA_BYTE_COUNT と組で置く |
| IMAGE_BAND_PRESENCE, ALPHA_BAND_PRESENCE | 0 / 1 / 2 / 3 | DC, LP, HP, Flexbits の全部 / Flexbits 無し / DC と LP だけ / DC だけ。無ければ 0 |
| PADDING_DATA | `1C EA 00 00 …` | 先頭 2 バイトは `1C EA` (タグ番号 0xEA1C をリトルエンディアンで書いたものと同じ並び)、残りは 0。後で別のデータに置き換える場所を取っておくのに使える |
| PROFILE_LEVEL_CONTAINER | 無し | プロファイル 111 (Advanced)、レベル 255 とみなす |

SPATIAL_XFRM の値は、90° 右回転 (RCW)、左右反転 (FlipH)、上下反転 (FlipV) の 3 ビットの組です。T.832 は TIFF の Orientation との対応も書いています。

| 値 | RCW | FlipH | FlipV | TIFF の Orientation |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 |
| 1 | 0 | 0 | 1 | 4 |
| 2 | 0 | 1 | 0 | 2 |
| 3 | 0 | 1 | 1 | 3 |
| 4 | 1 | 0 | 0 | 6 |
| 5 | 1 | 0 | 1 | 7 |
| 6 | 1 | 1 | 0 | 5 |
| 7 | 1 | 1 | 1 | 8 |

## PixelFormat の GUID

PixelFormat は 16 バイトの GUID で、成分の数、ビット数、色の形を表します。T.832 の Table A.6 では、16 バイトをファイルの中の順に並べた値で書かれています。

| ファイルの中の 16 バイト | 名前 |
|---|---|
| `24C3DD6F034EFE4BB1853D77768DC90D` | 24bppRGB |
| `24C3DD6F034EFE4BB1853D77768DC90C` | 24bppBGR |
| `24C3DD6F034EFE4BB1853D77768DC90E` | 32bppBGR |
| `24C3DD6F034EFE4BB1853D77768DC915` | 48bppRGB |
| `24C3DD6F034EFE4BB1853D77768DC93B` | 48bppRGBHalf |

`test.jxr` の GUID は 24bppBGR です。

![PIXEL_FORMAT の 16 バイトと GUID の文字列](https://raw.githubusercontent.com/wiki/yoya/IO_JPEGXR/images/jxr-guid.svg)

### PixelFormat の全一覧

表 A.6 の 79 個の値は、先頭 15 バイトがすべて `24 C3 DD 6F 03 4E FE 4B B1 85 3D 77 76 8D C9` で、最後の 1 バイトだけが違います。成分の数 (NC) はアルファを含めた数、BPC は符号化データの OUTPUT_BITDEPTH、色は OUTPUT_CLR_FMT と一致しなければなりません。

| 最後のバイト | 名前 | 成分の数 (NC) | ビット (BPC) | 数の形 | 色 |
|---|---|---|---|---|---|
| `0D` | 24bppRGB | 3 | BD8 | UINT | RGB |
| `0C` | 24bppBGR | 3 | BD8 | UINT | RGB |
| `0E` | 32bppBGR | 3 | BD8 | UINT | RGB |
| `15` | 48bppRGB | 3 | BD16 | UINT | RGB |
| `12` | 48bppRGBFixedPoint | 3 | BD16S | SINT | RGB |
| `3B` | 48bppRGBHalf | 3 | BD16F | Float | RGB |
| `18` | 96bppRGBFixedPoint | 3 | BD32S | SINT | RGB |
| `40` | 64bppRGBFixedPoint | 3 | BD16S | SINT | RGB |
| `42` | 64bppRGBHalf | 3 | BD16F | Float | RGB |
| `41` | 128bppRGBFixedPoint | 3 | BD32S | SINT | RGB |
| `1B` | 128bppRGBFloat | 3 | BD32F | Float | RGB |
| `0F` | 32bppBGRA | 4 | BD8 | UINT | RGB |
| `16` | 64bppRGBA | 4 | BD16 | UINT | RGB |
| `1D` | 64bppRGBAFixedPoint | 4 | BD16S | SINT | RGB |
| `3A` | 64bppRGBAHalf | 4 | BD16F | Float | RGB |
| `1E` | 128bppRGBAFixedPoint | 4 | BD32S | SINT | RGB |
| `19` | 128bppRGBAFloat | 4 | BD32F | Float | RGB |
| `10` | 32bppPBGRA | 4 | BD8 | UINT | RGB |
| `17` | 64bppPRGBA | 4 | BD16 | UINT | RGB |
| `1A` | 128bppPRGBAFloat | 4 | BD32F | Float | RGB |
| `1C` | 32bppCMYK | 4 | BD8 | UINT | CMYK |
| `2C` | 40bppCMYKAlpha | 5 | BD8 | UINT | CMYK |
| `1F` | 64bppCMYK | 4 | BD16 | UINT | CMYK |
| `2D` | 80bppCMYKAlpha | 5 | BD16 | UINT | CMYK |
| `20` | 24bpp3Channels | 3 | BD8 | UINT | NCOMPONENT |
| `21` | 32bpp4Channels | 4 | BD8 | UINT | NCOMPONENT |
| `22` | 40bpp5Channels | 5 | BD8 | UINT | NCOMPONENT |
| `23` | 48bpp6Channels | 6 | BD8 | UINT | NCOMPONENT |
| `24` | 56bpp7Channels | 7 | BD8 | UINT | NCOMPONENT |
| `25` | 64bpp8Channels | 8 | BD8 | UINT | NCOMPONENT |
| `2E` | 32bpp3ChannelsAlpha | 4 | BD8 | UINT | NCOMPONENT |
| `2F` | 40bpp4ChannelsAlpha | 5 | BD8 | UINT | NCOMPONENT |
| `30` | 48bpp5ChannelsAlpha | 6 | BD8 | UINT | NCOMPONENT |
| `31` | 56bpp6ChannelsAlpha | 7 | BD8 | UINT | NCOMPONENT |
| `32` | 64bpp7ChannelsAlpha | 8 | BD8 | UINT | NCOMPONENT |
| `33` | 72bpp8ChannelsAlpha | 9 | BD8 | UINT | NCOMPONENT |
| `26` | 48bpp3Channels | 3 | BD16 | UINT | NCOMPONENT |
| `27` | 64bpp4Channels | 4 | BD16 | UINT | NCOMPONENT |
| `28` | 80bpp5Channels | 5 | BD16 | UINT | NCOMPONENT |
| `29` | 96bpp6Channels | 6 | BD16 | UINT | NCOMPONENT |
| `2A` | 112bpp7Channels | 7 | BD16 | UINT | NCOMPONENT |
| `2B` | 128bpp8Channels | 8 | BD16 | UINT | NCOMPONENT |
| `34` | 64bpp3ChannelsAlpha | 4 | BD16 | UINT | NCOMPONENT |
| `35` | 80bpp4ChannelsAlpha | 5 | BD16 | UINT | NCOMPONENT |
| `36` | 96bpp5ChannelsAlpha | 6 | BD16 | UINT | NCOMPONENT |
| `37` | 112bpp6ChannelsAlpha | 7 | BD16 | UINT | NCOMPONENT |
| `38` | 128bpp7ChannelsAlpha | 8 | BD16 | UINT | NCOMPONENT |
| `39` | 144bpp8ChannelsAlpha | 9 | BD16 | UINT | NCOMPONENT |
| `08` | 8bppGray | 1 | BD8 | UINT | YONLY |
| `0B` | 16bppGray | 1 | BD16 | UINT | YONLY |
| `13` | 16bppGrayFixedPoint | 1 | BD16S | SINT | YONLY |
| `3E` | 16bppGrayHalf | 1 | BD16F | Float | YONLY |
| `3F` | 32bppGrayFixedPoint | 1 | BD32S | SINT | YONLY |
| `11` | 32bppGrayFloat | 1 | BD32F | Float | YONLY |
| `05` | BlackWhite | 1 | BD1WHITE1 か BD1BLACK1 | UINT | YONLY |
| `09` | 16bppBGR555 | 3 | BD5 | UINT | RGB |
| `0A` | 16bppBGR565 | 3 | BD565 | UINT | RGB |
| `14` | 32bppBGR101010 | 3 | BD10 | UINT | RGB |
| `3D` | 32bppRGBE | 3 | BD8 | Float | RGBE |
| `54` | 32bppCMYKDIRECT | 4 | BD8 | UINT | CMYKDIRECT |
| `55` | 64bppCMYKDIRECT | 4 | BD16 | UINT | CMYKDIRECT |
| `56` | 40bppCMYKDIRECTAlpha | 5 | BD8 | UINT | CMYKDIRECT |
| `43` | 80bppCMYKDIRECTAlpha | 5 | BD16 | UINT | CMYKDIRECT |
| `44` | 12bppYCC420 | 3 | BD8 | UINT | YUV420 |
| `45` | 16bppYCC422 | 3 | BD8 | UINT | YUV422 |
| `46` | 20bppYCC422 | 3 | BD10 | UINT | YUV422 |
| `47` | 32bppYCC422 | 3 | BD16 | UINT | YUV422 |
| `48` | 24bppYCC444 | 3 | BD8 | UINT | YUV444 |
| `49` | 30bppYCC444 | 3 | BD10 | UINT | YUV444 |
| `4A` | 48bppYCC444 | 3 | BD16 | UINT | YUV444 |
| `4B` | 48bppYCC444FixedPoint | 3 | BD16S | SINT | YUV444 |
| `4C` | 20bppYCC420Alpha | 4 | BD8 | UINT | YUV420 |
| `4D` | 24bppYCC422Alpha | 4 | BD8 | UINT | YUV422 |
| `4E` | 30bppYCC422Alpha | 4 | BD10 | UINT | YUV422 |
| `4F` | 48bppYCC422Alpha | 4 | BD16 | UINT | YUV422 |
| `50` | 32bppYCC444Alpha | 4 | BD8 | UINT | YUV444 |
| `51` | 40bppYCC444Alpha | 4 | BD10 | UINT | YUV444 |
| `52` | 64bppYCC444Alpha | 4 | BD16 | UINT | YUV444 |
| `53` | 64bppYCC444AlphaFixedPoint | 4 | BD16S | SINT | YUV444 |

- 数の形の UINT は符号なし整数、SINT は符号付きの固定小数点、Float は浮動小数点 (BD16F は 16 ビットの half) です。
- RGBE は Radiance の形式の RGB と指数 (Red–Green–Blue–Exponent) です。
- BlackWhite の BD1WHITE1 は 1 が白、BD1BLACK1 は 1 が黒です。
- 最後のバイトが 0x06, 0x07, 0x3C の値は表にありません。

### アルファの持ち方

![アルファを別に持つファイルの並び](https://raw.githubusercontent.com/wiki/yoya/IO_JPEGXR/images/jxr-alpha-layout.svg)

アルファのある PixelFormat では、アルファを 2 通りで持てます (A.7.29)。

| 形 | タグ | 符号化データ |
|---|---|---|
| 別の画像 (separate) | ALPHA_OFFSET と ALPHA_BYTE_COUNT がある | 画像側の ALPHA_IMAGE_PLANE_FLAG が 0、アルファ側の CODED_IMAGE は成分 1 つで、フラグが 1 |
| インターリーブ (interleaved) | ALPHA_OFFSET が無い | 1 つの CODED_IMAGE の中に、画像の面とアルファの面がある。ALPHA_IMAGE_PLANE_FLAG が 1 |

`tests/data/alpha.jxr` は別の画像の形です。

```
% php sample/jpegxrdump.php -f tests/data/alpha.jxr | grep -a 0xBCC
        0xBCC0: Type:LONG Count:1 Data: [0]192
        0xBCC1: Type:LONG Count:1 Data: [0]40
        0xBCC2: Type:LONG Count:1 Data: [0]232
        0xBCC3: Type:LONG Count:1 Data: [0]20
        0xBCC4: Type:BYTE Count:1 Data: [0]1
        0xBCC5: Type:BYTE Count:1 Data: [0]0
```
Windows の書き方 (`{6FDDC324-4E03-4BFE-B185-3D77768DC90C}`) では、先頭の 4・2・2 バイトをリトルエンディアンの数として表すので、バイトの順が入れ替わって見えます。

## 符号化データの先頭

IMAGE_OFFSET の位置から、符号化データ (CODED_IMAGE) が始まります。最初の 8 バイトは `WMPHOTO` と 0 (`57 4D 50 48 4F 54 4F 00`) です。

![符号化データの先頭のビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_JPEGXR/images/jxr-image-header.svg)

ここからはビット単位のデータで、各バイトの最上位ビットから読みます (コンテナの部分がリトルエンディアンなのと違います)。
SHORT_HEADER_FLAG が 1 なら幅と高さ (から 1 を引いたもの) は 16 ビット、0 なら 32 ビットです。

IMAGE_HEADER の中で、値に意味が決まっているものは次のとおりです (T.832 の 8.3)。

| 要素 | 値 |
|---|---|
| GDI_SIGNATURE | `57 4D 50 48 4F 54 4F 00` (`WMPHOTO` と 0) |
| RESERVED_B (4 ビット) | 1。ほかの値は、前の版のデコーダと互換の無い符号化データのために取ってある |
| RESERVED_C (3 ビット) | 1。デコーダは値を無視する |
| OVERLAP_MODE (2 ビット) | 0: 重ね (overlap) フィルタ無し、1: 2 段目だけ、2: 1 段目と 2 段目 |
| OUTPUT_CLR_FMT (4 ビット) | 0 YONLY, 1 YUV420, 2 YUV422, 3 YUV444, 4 CMYK, 5 CMYKDIRECT, 6 NCOMPONENT, 7 RGB, 8 RGBE, 9〜15 予約 |
| OUTPUT_BITDEPTH (4 ビット) | 0 BD1WHITE1, 1 BD8, 2 BD16, 3 BD16S, 4 BD16F, 5 予約, 6 BD32S, 7 BD32F, 8 BD5, 9 BD10, 10 BD565, 11〜14 予約, 15 BD1BLACK1 |
| INDEX_TABLE_PRESENT_FLAG | 周波数順 (frequency mode) か、タイルが 2 個以上なら 1 でなければならない |

`tests/data/rgb.jxr` の画像データも、IMAGE_OFFSET (126 = 0x7E) の位置が `WMPHOTO` で始まります (その後はテスト用のダミー)。

```
% xxd -s 0x7e -l 8 tests/data/rgb.jxr
0000007e: 574d 5048 4f54 4f00                      WMPHOTO.
```
IO_JPEGXR はこの部分を解釈しません。画像データはバイト列として取り出せます ([[利用方|Usage]] の「画像データを取り出す」)。

# レベル 4: 実務

## 仕様どおりの読み方

1. 先頭 4 バイトが `49 49 BC 01` であることを確かめる。
2. 最初の IFD を読み、必須のタグ (PixelFormat、幅、高さ、画像データの位置と大きさ) があることを確かめる。2 つ目以降の IFD は無視してよい。
3. 画像データの位置から `WMPHOTO` を確かめ、符号化データを復号する。アルファを別に持つときは ALPHA_OFFSET の画像データも復号する。

IO_JPEGXR は 1 と 2 を行い (IO_TIFF の処理)、3 はしません。

## プロファイル

符号化データが使う機能の範囲は、PROFILE_IDC で示します (Annex B)。値が小さいほど機能が少なく、デコーダは小さい値を上位のプロファイルへの適合とも読めます。

| PROFILE_IDC | プロファイル | 主な制限 |
|---|---|---|
| 44 | Sub-baseline | LONG_WORD_FLAG が 0、OVERLAP_MODE が 0 か 1、PixelFormat は 24bppRGB, 24bppBGR, 32bppBGR, 8bppGray, BlackWhite, 16bppBGR555, 16bppBGR565, 32bppBGR101010 |
| 55 | Baseline | |
| 66 | Main | |
| 111 | Advanced | 全部の機能。PROFILE_LEVEL_INFO が無いときはこれとみなす |

Windows の JPEG XR コーデック (WIC) は、Main プロファイルのレベル 128 までに対応しています。

## よくある落とし穴

- TIFF との違い: バイト順は `II` だけ、版の場所は `BC 01`、型 2 は UTF-8 です。TIFF のつもりで 42 を確かめると読めません (IO_TIFF は 1.2.0 から 0x01BC を受け付けます)。
- 値の位置: TIFF と同じく、IFD の外の値は IFD の前にあっても後ろにあってもかまいません。`test.jxr` では GUID が IFD の前にあります。
- GUID の表し方: 16 バイトをそのまま比べるか、Windows の書き方に直してから比べるかを揃えます。
- 大きさの型: 幅や画像データの位置は BYTE, USHORT, ULONG のどれでもかまいません。

## 安全

JPEG XR を読むプログラムでは、次の点に気を付けます。

- 位置と大きさの検査: 値の位置、IMAGE_OFFSET と IMAGE_BYTE_COUNT、ALPHA_OFFSET がファイルの中に収まるかを確かめます。
- IFD のループ: 「次の IFD の位置」が前の IFD を指していると、たどり続けてしまいます。
- 大きさの上限: 幅と高さは 32 ビットまで書けるので、メモリを取る前に画素数の上限を確かめます。

## 有名な脆弱性

| CVE | 対象 | 中身 |
|---|---|---|
| CVE-2024-58407 | Microsoft jxrlib 1.1 まで | `segdec.c` の `DecodeSignificantRun()` が run の長さを検査せず、範囲外を読む |
| CVE-2021-33367 | FreeImage 3.18.0 | 細工した JXR ファイルでバッファオーバーフローが起き、サービス拒否になる |

## 道具

| 道具 | 使い方 |
|---|---|
| `xxd file.jxr` | バイト列をそのまま見る |
| `exiftool -v3 file.jxr` | IFD とタグを 16 進付きで出す |
| `php sample/jpegxrdump.php -f file.jxr` | IO_JPEGXR で IFD とタグを出す (`-h` で 16 進ダンプ付き) |

## IO_JPEGXR でどこまで読めるか

- ヘッダと IFD・タグを読みます (処理はすべて IO_TIFF)。
- JPEG XR のタグの名前や値の意味 (PixelFormat の GUID の名前など) は解釈しません。
- 符号化データ (WMPHOTO からの部分) は解釈しません。

そのほかの制限は [[設計|Design]] の「既知の制限」にあります。

## PixelFormat の GUID は IFD より前にも置ける

tests/data の `rgb.jxr` と `rgb-values-first.jxr` は、同じタグを違う配置で持ちます。後者はヘッダの直後に IFD の外の値を置き、その後ろに IFD を置いています。PixelFormat は 16 バイトの GUID なのでエントリの値の欄に収まらず、エントリからファイルの先頭の方へ戻って読みます。

GUID の文字列の書き方にも癖があります。`6FDDC324-4E03-4BFE` で始まる GUID の先頭 8 バイトは `24 C3 DD 6F 03 4E FE 4B` です。先頭の 32 ビット、16 ビット、16 ビットのフィールドの中でだけバイト順が逆になります。16 バイト全体を逆順にすると、後半まで入れ替わってしまいます。

[テストデータ生成コード](https://github.com/yoya/IO_JPEGXR/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_JPEGXR/blob/master/tests/run.php)

## うんちく

- JPEG XR は、Microsoft の HD Photo を元にした規格です。HD Photo の以前の名前は Windows Media Photo で、拡張子は `.wdp`、MIME タイプは `image/vnd.ms-photo` でした。Windows 8 から、Windows の JPEG XR コーデックは JPEG XR に合った符号化データを書き、HD Photo も読めます (Microsoft の資料)。
- HD Photo の試作版のファイルは、版の場所が 0 (`49 49 BC 00`) でした。HD Photo 1.0 の先頭 4 バイトは `49 49 BC 01` で、JPEG XR と同じです。
- T.832 の最初の版は 2009 年 3 月 16 日に承認され、2019 年 6 月 28 日の第 4 版まで改訂されています。
- PixelFormat の名前 (24bppBGR など) は、Windows Imaging Component の `GUID_WICPixelFormat24bppBGR` などと同じ名前です。
- T.832 の Annex E は MIME タイプ `image/jxr` を、Annex F は HEIF (ISO/IEC 23008-12) の中に JPEG XR を入れる形 (アイテムの種類 `jxr1`、ブランド `jxrA`, `jxrS`) を決めています。JPEG XR はタグ形式のファイルの外にも置けます。

## 仕様

- [ITU-T T.832](https://www.itu.int/rec/T-REC-T.832) (JPEG XR の符号化方式と、Annex A のファイル形式。ISO/IEC 29199-2)。この頁の表は 2019 年 6 月の版 (V4) で確かめました
- [JPEG XR Codec Overview (Microsoft)](https://learn.microsoft.com/en-us/windows/win32/wic/jpeg-xr-codec) と [HD Photo format overview (Microsoft)](https://learn.microsoft.com/en-us/windows/win32/wic/hdphoto-format-overview) (HD Photo との関係、試作版の署名、WIC の対応範囲)
- [CVE-2024-58407](https://www.cve.org/CVERecord?id=CVE-2024-58407) (jxrlib)、[CVE-2021-33367](https://www.cve.org/CVERecord?id=CVE-2021-33367) (FreeImage)
- [JPEG XR (jpeg.org)](https://jpeg.org/jpegxr/) (JPEG XR の各部の一覧)
- [IO_TIFF の TIFF 形式](https://github.com/yoya/IO_TIFF/wiki/Format)
