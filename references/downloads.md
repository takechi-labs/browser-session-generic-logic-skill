# ファイルの取得

## 扱うこと

サイトからファイルやデータを取るとき、どの経路で取り、取ったものをどう確かめるか

## 答え方

### 0. 判断全体

どの設定が足りないかは、この判断では答えない（→ [設定の不足](missing-setup.md)）。

### 1. できる限り、`fetch()` でテキストとして直接取る

ファイルのダウンロードは、できる限り `javascript_tool` の中の `fetch()` でテキストとして直接取り、ブラウザのダウンロードの機構を使わない。

### 2. ダウンロードを使うときは、直前の時刻を控え、上限を渡して完了を待つ

ブラウザでダウンロードするときは、押す直前に `date +%s` を控え、それを渡して `wait_for_download.sh` で完了を待つ。`--max-mb` は必ず渡し、【ダウンロードの上限】程度にする。

### 3. 上限を超えたら、指示者に取り消しを頼む

`wait_for_download.sh` がサイズの超過を返したら、指示者に `Ctrl+J` の画面から取り消してもらう。

### 4. 2件目以降だけ落ちてこないときは、まず複数のダウンロードのブロックを疑う

1件目は成功し、2件目以降が黙って失敗し、`~/Downloads` に `.crdownload` すら現れず、スクリーンショットにも何も写らないときは、まず Chrome の「複数ファイルの自動ダウンロード」のブロックを疑う。推測を重ねる前に、`javascript_tool` の `fetch` でサーバーが返しているかを確かめ、200で妥当なサイズが返れば、ブラウザ側の問題と決める。中身は返させない。

```javascript
const r = await fetch(URL, {credentials:'include'});
const b = new Uint8Array(await r.arrayBuffer());
JSON.stringify({ status: r.status, bytes: b.length })
```

この `fetch` は、サーバー側のセッションの状態を書き換えることがあるので、切り分けに使ったら、対象の状態を設定し直してから本番の取得をする。

### 5. ブラウザが作るデータは、クリップボードを経由して取り出す

ブロックされた場面でも、ブラウザが作るデータ（Blob にする類のもの）なら、ページからクリップボードへ書き、シェルで読み出す。直前にページの余白をクリックし、同じ `browser_batch` の中で書き込む。サーバーから落ちてくるファイルそのものが要るときは使わず、`fetch()` で取るか、ブロックの解除を頼む。

```javascript
const s = JSON.stringify(window.__rows);
let ok=false, err='';
try { await navigator.clipboard.writeText(s); ok=true; } catch(e) { err=String(e).slice(0,90); }
JSON.stringify({bytes:s.length, ok, err})
```

```powershell
Get-Clipboard -Raw | Out-File -FilePath "<保存先>.json" -Encoding utf8 -NoNewline
```

`NotAllowedError: Document is not focused` が返ったら、タブにフォーカスが無い。保存したファイルはBOM付きになるので、Pythonで読むときは `encoding='utf-8-sig'` にする。

### 6. 件数や期間に上限があるサイトでは、期間を分け、境界を続けて取る

取得の件数・期間に上限があるサイトを前提に置く。上限があるときは、期間を分けて複数回取り、分けた境界を続け、まとめたあとに欠けた期間が無いことを確かめる。上限に当たったエラーと、期間が保持の範囲外のときのエラーを、コードで見分ける。

### 7. 取ったファイルは、名前ではなく中身で確かめる

取ったファイルは、中身から日付の範囲や件数を出し、全ファイルが互いに違うことと、想定した期間と一致することを確かめる。ファイル名が意図どおりに変わっただけで、取れたとみなさない。

### 8. Windows で変換の出力をリダイレクトするときは、UTF-8 にする

取ったファイルを変換するスクリプトの出力をファイルへリダイレクトするときは、`PYTHONIOENCODING=utf-8` を付ける。

## 判断定数

| 名前 | 値 | 単位 |
|---|---|---|
| ダウンロードの上限 | 10 | MB |

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 取りたいものと、その出所 | 対象の値 | ○ | 文章（例：`"明細のCSV。サーバーから落ちてくる"`） | 判断できない |

## 計算

なし

## 道具

答え方1・4：Claude in Chrome の `javascript_tool`。
答え方2：`<skill-dir>/scripts/wait_for_download.sh "$SINCE" --max-mb <上限> --pattern '<形>'`。
答え方5：`computer`（クリック）・`javascript_tool`・`browser_batch`、PowerShell の `Get-Clipboard`。
