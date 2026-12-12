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
| 3. 詳細 | パーサを書く・直す人 | タグ、型、PixelFormat、符号化データの先頭 |
| 4. 実務 | 実際のファイルを扱う人 | 読む順序、落とし穴、安全、道具 |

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

## タグ

T.832 の Table A.4 のタグです (必須は 5 個)。

| タグ | T.832 の名前 | 型 | 個数 | 必須 | 内容 |
|---|---|---|---|---|---|
| 0x010D〜0x013C | DOCUMENT_NAME など | UTF-8 など | | | 文書名、説明、メーカー、機種、ソフトウェア、日時など (TIFF と同じ番号) |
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

ほかに、XMP (0x02BC)、Exif IFD (0x8769)、ICC プロファイル (0x8773) のタグを置けます。
この表に無いタグのうち、0x1000〜0x3FFF と 0x5000〜0x7FFF は将来のために予約されていて、デコーダは読み飛ばします。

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
Windows の書き方 (`{6FDDC324-4E03-4BFE-B185-3D77768DC90C}`) では、先頭の 4・2・2 バイトをリトルエンディアンの数として表すので、バイトの順が入れ替わって見えます。

## 符号化データの先頭

IMAGE_OFFSET の位置から、符号化データ (CODED_IMAGE) が始まります。最初の 8 バイトは `WMPHOTO` と 0 (`57 4D 50 48 4F 54 4F 00`) です。

![符号化データの先頭のビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_JPEGXR/images/jxr-image-header.svg)

ここからはビット単位のデータで、各バイトの最上位ビットから読みます (コンテナの部分がリトルエンディアンなのと違います)。
SHORT_HEADER_FLAG が 1 なら幅と高さ (から 1 を引いたもの) は 16 ビット、0 なら 32 ビットです。
IO_JPEGXR はこの部分を解釈しません。画像データはバイト列として取り出せます ([[利用方|Usage]] の「画像データを取り出す」)。

# レベル 4: 実務

## 仕様どおりの読み方

1. 先頭 4 バイトが `49 49 BC 01` であることを確かめる。
2. 最初の IFD を読み、必須のタグ (PixelFormat、幅、高さ、画像データの位置と大きさ) があることを確かめる。2 つ目以降の IFD は無視してよい。
3. 画像データの位置から `WMPHOTO` を確かめ、符号化データを復号する。アルファを別に持つときは ALPHA_OFFSET の画像データも復号する。

IO_JPEGXR は 1 と 2 を行い (IO_TIFF の処理)、3 はしません。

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

## 仕様

- [ITU-T T.832](https://www.itu.int/rec/T-REC-T.832) (JPEG XR の符号化方式と、Annex A のファイル形式。ISO/IEC 29199-2)
- [JPEG XR (jpeg.org)](https://jpeg.org/jpegxr/) (JPEG XR の各部の一覧)
- [IO_TIFF の TIFF 形式](https://github.com/yoya/IO_TIFF/wiki/Format)
