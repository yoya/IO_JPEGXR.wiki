[[Home]] > [[機能|API]]

# 機能

`IO_JPEGXR` は `IO_TIFF` を継承しただけのクラスで、追加のメソッドやプロパティはありません。
すべての一覧は [IO_TIFF の機能](https://github.com/yoya/IO_TIFF/wiki/API) にあります。タグの意味は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## IO_JPEGXR (IO_TIFF から継承)

| メソッド | 内容 |
|---|---|
| `parse($data)` | JPEG XR (と TIFF・Exif・JPEG) のデータを読み、プロパティに入れる。先頭やバージョン番号が違うときは `Exception`、データが途中で切れているときは `IO_Bit_Exception` |
| `dump($opts = array())` | 構造を表示する。`$opts` のキーは `name`, `omit`, `hexdump` (JPEG XR のタグには名前が無いので `name` は `(Unknown)` になる) |
| `build()` | `IFDs` からデータを書き直して返す。バージョン番号と画像データは引き継ぐ |
| `addIFDRemoveList($ifdName)` | `build()` で書き出さない IFD を足す |

| プロパティ | 内容 |
|---|---|
| `tiffData` | 読んだデータ (JPEG XR ではファイル全体) |
| `byteOrder` | 1: MM, 2: II (JPEG XR は 2) |
| `tiffVersion` | バージョン番号 (JPEG XR は 0x01BC) |
| `IFDs` | IFD 名 → `IO_TIFF_IFD` (`tagTable` がタグ番号 → `IO_TIFF_Tag`) |
