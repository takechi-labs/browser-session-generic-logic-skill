# 未パッケージの拡張

## 扱うこと

未パッケージの拡張を読み込ませるとき、どう読み込ませ、読み込まれたかをどう確かめるか

## 答え方

### 0. 判断全体

どの拡張を使うかは、この判断では答えない。どの設定が足りないかは、この判断では答えない（→ [設定の不足](missing-setup.md)）。

### 1. ブランド版の Google Chrome では、起動フラグで読み込ませない

ブランド版の Google Chrome では、`--load-extension` で読み込ませない。`chrome://extensions` での手作業の登録を指示者に頼む。一度登録すればプロファイルに残るので、以降は起動フラグが要らない。渡してもエラーにならず、黙って無視される。

### 2. Chromium と Chrome for Testing では、起動するときに読み込ませる

Chromium と Chrome for Testing では、`CHROME_LOAD_EXTENSIONS` に拡張のフォルダをカンマ区切りで渡して、`launch_profile.sh` で起動する。同じユーザーデータの Chrome が既に動いているときは、完全に終了してから起動し直す。

### 3. 読み込まれたかは、拡張自身にDOMへ痕跡を残させて確かめる

拡張が読み込まれたかは、拡張自身にDOMへ痕跡を残させて確かめる。

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 使うブラウザ | 取り決め | ○ | `"Google Chrome"`/`"Chromium"`/`"Chrome for Testing"` | 判断できない。`CHROME_PATH` か既定の場所で確かめる |
| 読み込ませる拡張のフォルダ | 対象の値 | ○ | パスの一覧 | 判断できない |

## 計算

なし

## 道具

答え方2：`CHROME_LOAD_EXTENSIONS=<フォルダ>,<フォルダ> <skill-dir>/scripts/launch_profile.sh`。
