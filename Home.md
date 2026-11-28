# 紹介

IO_JPEGXR は、JPEG XR (拡張子 .jxr / .wdp) の TIFF ベースのコンテナ構造 (IFD とタグ) を読む PHP ライブラリです。
`IO_JPEGXR` は [IO_TIFF](https://github.com/yoya/IO_TIFF) の `IO_TIFF` をそのまま継承したクラスで、追加のメソッドはありません。解釈とダンプは IO_TIFF が行います。
画像データ (符号化されたビットストリーム) の中身は解釈しません。
バイナリの読み込みは IO_TIFF を通して [IO_Bit](https://github.com/yoya/IO_Bit) を使っています ([IO_Bit Wiki](https://github.com/yoya/IO_Bit/wiki))。

ライセンスは MIT です。

# 概要

## インストール

PHP 5.4 以降、IO_Bit (`^4.0`)、IO_TIFF (`^1.2`) が必要です。

yoya/io_jpegxr は Packagist に登録されていないので、Composer ではリポジトリを指定してから入れます。

```
% composer config repositories.io_jpegxr vcs https://github.com/yoya/IO_JPEGXR
% composer require yoya/io_jpegxr
```

JPEG XR を読むには、JPEG XR のバージョン番号 (0x01BC) を受け付ける IO_TIFF 1.2.0 以降が要ります (Composer では自動でそれが入ります)。
サンプルは、Composer で入れたプロジェクトのトップで動かします (カレントディレクトリの `vendor/autoload.php` を読みます)。

Composer を使わない場合は、IO_JPEGXR、IO_TIFF、IO_Bit のディレクトリを PHP の include_path に入れます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_TIFF.git
% git clone https://github.com/yoya/IO_JPEGXR.git
% php -d include_path=.:IO_JPEGXR:IO_TIFF:IO_Bit IO_JPEGXR/sample/jpegxrdump.php -f input.jxr
```

`IO/JPEGXR.php` は、カレントディレクトリに `vendor/autoload.php` があればそれを読み、無ければ include_path から `IO/Bit.php` と `IO/TIFF.php` を読みます。

## できること

- JPEG XR のヘッダ (`II`、バージョン 0x01BC) と IFD・タグを読む
- タグの値を取り出す (幅・高さ、PixelFormat の GUID、画像データの位置と長さなど)
- 構造のダンプ (`sample/jpegxrdump.php`。`-h` で 16 進ダンプ付き)
- 処理はすべて IO_TIFF のものなので、TIFF・Exif・JPEG (APP1 の Exif) も読めます

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_JPEGXR/wiki/Design) | クラスの構成、JPEG XR のファイルの構造と主なタグ、エラー時の挙動、既知の制限 |
| [利用方](https://github.com/yoya/IO_JPEGXR/wiki/Usage) | 読む・画像データを取り出す・エラーを扱うコード例と、`sample/jpegxrdump.php` の使い方 |
| [機能](https://github.com/yoya/IO_JPEGXR/wiki/API) | メソッドとプロパティ (IO_TIFF のもの) |
| [JPEG XR 形式](https://github.com/yoya/IO_JPEGXR/wiki/Format) | JPEG XR の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_TIFF](https://github.com/yoya/IO_TIFF/wiki) | IO_JPEGXR は IO_TIFF を継承する (依存)。.jxr は TIFF と同じ IFD の構造 |

ほかの画像の形式: [IO_PNG](https://github.com/yoya/IO_PNG/wiki), [IO_JPEG](https://github.com/yoya/IO_JPEG/wiki), [IO_JPEG2000](https://github.com/yoya/IO_JPEG2000/wiki), [IO_GIF](https://github.com/yoya/IO_GIF/wiki), [IO_WebP](https://github.com/yoya/IO_WebP/wiki), [IO_HEIF](https://github.com/yoya/IO_HEIF/wiki), [IO_AVIF](https://github.com/yoya/IO_AVIF/wiki), [IO_Exif](https://github.com/yoya/IO_Exif/wiki), [IO_ICC](https://github.com/yoya/IO_ICC/wiki)。IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# テスト

```
% php -d include_path=.:../IO_Bit:../IO_TIFF tests/run.php
```

IO_TIFF と IO_Bit は `vendor/` (composer install した場合) か include_path から読みます。失敗すると終了コード 1 を返します。
