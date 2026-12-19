# libaquo

DTCP-IP 対応レコーダー向けの再利用可能な Go フロントエンドです。DLNA による
ディスカバリ、ContentDirectory のブラウズ、選択した録画のデコード済み MPEG-2 TS
バイトストリームとしてのストリーミングを提供します。`AquoPlay` から分離された
`recorder` パッケージです。

- モジュール: `github.com/Thlon157-YuiChan/libaquo`
- パッケージ名: `recorder`
- Go: 1.27.4
- 依存: `github.com/huin/goupnp`, `github.com/Thlon157-YuiChan/libdtcpip` v0.1.0

## 構成

- `recorder.go` — 型定義 (`Server`, `Folder`, `Recording`, `BrowseResult`) と API
  (`Discover`, `Browse`, `ParseServers`, `ParseBrowseResult`)。互換用のレガシー
  パーサも残しています。
- `dlna.go` — goupnp による SSDP ディスカバリと再帰的な ContentDirectory
  ブラウズ、DIDL-Lite のパース。
- `stream.go` — `StartStream` / `StreamProcess`（libdtcpip 使用）、`PlayCommand`
  （非推奨）、`ShellQuote`。

## コマンド

```bash
go build ./...     # ビルド
go vet ./...       # 静的解析
go test ./...      # テストファイルはまだ存在しません
```

`libdtcpip` は公開モジュール (v0.1.0) から取得されます。ローカルの兄弟
ディレクトリは不要です。

## 使い方

```go
package main

import (
    "context"
    "fmt"

    "github.com/Thlon157-YuiChan/libaquo"
)

func main() {
    ctx := context.Background()
    servers, err := libaquo.Discover(ctx, 5)
    if err != nil {
        panic(err)
    }
    res, err := libaquo.Browse(ctx, servers[0].URL)
    if err != nil {
        panic(err)
    }
    for _, r := range res.Recordings {
        fmt.Println(r.Title, r.Date)
    }

    // ストリーミング
    if len(res.Recordings) > 0 {
        sp, err := libaquo.StartStream(ctx, servers[0].URL, res.Recordings[0])
        if err != nil {
            panic(err)
        }
        defer sp.Close()
        // sp.Stdout から MPEG-2 TS バイト列を読み取る
        _ = sp.Stdout
    }
}
```

## API メモ

- `Server.URL` はデバイスの location URL であり、ContentDirectory サービス URL
  ではありません。`newCDClient` がそこから解決します。
- `Recording.Broadcast` はレガシー JSON パス（`ParseBrowseResult`）でのみ設定されます。
  ライブの goupnp ブラウズでは `false` のままです。
- `Folder.ChildCount` は `*int`（未指定時は `nil`）。
- `ParseServers` は旧 `pydtcpip discover` CLI のテーブル出力を解析します。
- `ParseBrowseResult` は `browse.py` の JSON 出力を解析します。

## 認証情報

DTCP-IP の認証情報は libdtcpip の `DeviceStore` により
`$XDG_DATA_HOME/pydtcpip/credentials.env`（デフォルト
`~/.local/share/pydtcpip/credentials.env`）、または環境変数
`PYDTCPIP_CERTIFICATE` / `PYDTCPIP_PRIVATE_KEY` から読み込まれます。
`StartStream` はこれらが無効・欠落していると失敗します。SRM 状態は同じ
ディレクトリの `srm.bin` に保存されます。

## ライセンス

LGPL-3.0（`LICENSE` を参照）。`libdtcpip` (LGPL-3.0) に依存しています。

## 注意点

- `libdtcpip` は公開モジュール (v0.1.0) から取得されます。`replace` ディレクティブは
  不要です。
- `StartStream` の `serverURL` 引数は未使用です（`_ = serverURL`）。ストリーム
  エンドポイントは `Recording.URL` に含まれます。
- テストファイルはまだ存在しません。変更は `go build` / `go vet` で確認して
  ください。
- エラーメッセージは日本語です。
- `PlayCommand` は API 互換のため残されていますが常にエラーを返します。
  `StartStream` を使用してください。
- goupnp のブラウズは再帰的で、録画数の多いレコーダーでは遅くなることが
  あります。ページングは 100 件単位です。
- ContentDirectory のサービスバージョンは URL に対して v1 → v2 → v3 の順で
  試行します。
