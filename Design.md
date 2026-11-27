[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、メソッドとプロパティは [[機能|API]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_JPEGXR` | `IO_TIFF` を継承しただけのクラス (追加のメソッドは無い) |
| `IO_TIFF` (別パッケージ) | ヘッダ (バイト順、バージョン番号) と IFD・タグの parse / dump |
| `IO_Bit` (別パッケージ) | バイト単位の読み込み |

処理はすべて IO_TIFF のものです。IFD 名、タグの値の持ち方、parse の流れは [IO_TIFF の設計](https://github.com/yoya/IO_TIFF/wiki/Design) を見て下さい。

## ファイルの構造

JPEG XR のファイルは TIFF と同じ形で、ヘッダのバージョン番号が 0x002A でなく 0x01BC です。数値はリトルエンディアンです。

| 位置 | 中身 |
|---|---|
| 0 | `II` (2) |
| 2 | バージョン番号 0x01BC (2) |
| 4 | 最初の IFD の位置 (4) |
| その先 | IFD (タグの個数、12 バイトのエントリの列、次の IFD の位置)、4 バイトを超える値、画像データ |

IO_TIFF はバージョン番号を 1.2.0 から受け付けます。1.1.1 までは `Unknown TIFF version:0x1bc` の例外になります。

## 主なタグ

JPEG XR のタグは 0xBC00 台にあります。IO_TIFF のタグ名の表には入っていないので、名前は付きません (`IO_TIFF_Tag::getTagName()` は `(Unknown)`)。

| タグ | 名前 | 値 |
|---|---|---|
| 0xBC01 | PixelFormat | BYTE × 16 (GUID) |
| 0xBC80 / 0xBC81 | ImageWidth / ImageHeight | 幅 / 高さ |
| 0xBCC0 / 0xBCC1 | ImageOffset / ImageByteCount | 画像データの位置 / バイト数 |
| 0xBCC2 / 0xBCC3 | AlphaOffset / AlphaByteCount | アルファの画像データの位置 / バイト数 (ある場合) |

値は IO_TIFF と同じく、個数が 1 でも数値の配列です (`$tagTable[0xBC80]->data[0]`)。
位置は `tiffData` の先頭からで、JPEG XR ではファイルの先頭と同じです。
PixelFormat の GUID は、先頭の 4・2・2 バイトがリトルエンディアンで並んでいます。

## 読み込むファイル

`IO/JPEGXR.php` は、カレントディレクトリに `vendor/autoload.php` があればそれを読み、無ければ include_path から `IO/Bit.php` と `IO/TIFF.php` を読みます。

## エラー時の挙動

`parse()` の例外は IO_TIFF のものです。

- 先頭が `II` / `MM` / `Exif\0\0` / JPEG のどれでもない: `Exception` (`Unknown head 6 byte: ...`)
- バージョン番号が 0x002A / 0x01BC でない: `Exception` (`Unknown TIFF version:0x...`)
- データが途中で切れている: `IO_Bit_Exception` (`Exception` の子クラス)

`sample/jpegxrdump.php` は、例外のメッセージを STDERR に出して終了コード 1 で終わります。ファイルを指定しないか読めないときは、使い方を STDOUT に出して終了コード 1 で終わります。

# 既知の制限

- JPEG XR のタグ (0xBC01 など) の名前や値の意味は解釈しません。
- 画像データ (ビットストリーム) は解釈しません。
- jpegxrdump.php の `-D` と `-S` は受け付けますが、何もしません。
- jpegxrdump.php の `-h` は、IFD の外の値が IFD より前にある (PixelFormat の GUID がヘッダの直後にあるなど) と、IFD 本体を `(useless scape)` として出します。IO_TIFF の 16 進ダンプが、外の値は IFD の後ろにあると前提しているためです。
- そのほか IO_TIFF の制限をそのまま受け継ぎます ([IO_TIFF の設計](https://github.com/yoya/IO_TIFF/wiki/Design) の「既知の制限」)。

## 参考

- https://www.itu.int/rec/T-REC-T.832
- http://pwiki.awm.jp/~yoya/?JPEG_XR
- https://github.com/yoya/IO_TIFF
