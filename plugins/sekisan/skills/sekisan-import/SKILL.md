---
name: sekisan-import
description: 会話に添付された・手元にある図面の PDF を ESTIMATE（MCP sekisan）のプロジェクトに取り込む手順。「この PDF を ESTIMATE に入れて」「アップロードして」「プロジェクトを作って」と言われたら使う。
---

# PDF を ESTIMATE に取り込む

`sekisan_import` を使う。プロジェクトを指定しなければ `name` で新しく作る。既定で Claude 専用（アプリの解析・AI は動かさない）。上から順に試す:

1. **ファイルの参照で送る**: 道具の説明に「FILE REFERENCES」とあれば、その書き方（`sha256:<ハッシュ>:<絶対パス>`）で `pdf_base64` に入れる（Claude のアプリがファイルの中身を入れる）。base64 を自分で打たない。
2. **コード実行環境から送る**: `pdf_base64` を付けずに `sekisan_import` を呼ぶと `upload_url_for_code` が返る（30 分有効）。シェルやコード実行が使えるなら次で送る（ファイル名は日本語でもよい。600MB まで）:
   `curl -sS -X PUT --data-binary @<ファイル> -H "Content-Type: application/pdf" -H "X-Filename: <ファイル名>" <upload_url_for_code>`
   返事の JSON の `id`（doc）と `page_count` を確かめる。claude.ai では、会話に添付したファイルはコード実行環境の `/mnt/user-data/uploads/` にある。
   curl が `CONNECT tunnel failed, response 403` で失敗したら、送信先の許可に ESTIMATE のホストが入っていない。利用者に「claude.ai の設定（組織の管理者は Organization settings）→ Capabilities の許可ドメインに、upload_url_for_code のホスト名を足してください」と伝え、足してもらえたら同じ curl をもう一度。
3. **どちらもできないとき**: 返った `browser_url` を利用者に伝え、開いて PDF をドロップしてもらう。終わったら `sekisan_project` で確かめる。

取り込めたら `sekisan_project` でシートを確かめ、`sekisan-takeoff` の流れに進む。
小さい PDF で読んだ構造化データを同時に送るなら `structured: [{page, data}]` も使える（`pdf_base64` と一緒のときだけ）。
