---
sources:
  S1:
    name: "scripts/check_profiles.sh"
    checked: "2026-12-09"
---

# 設定の不足の理由

[判断ファイル](../references/missing-setup.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. `check_profiles.sh` の1は、ユーザーデータのフォルダの場所

1. 記録なし

### 2. `check_profiles.sh` の2・3・6は、拡張の入り先か `CHROME_PROFILE_DIR`

1. （知見）`check_profiles.sh` は拡張の名前を Python で読むので、Python が無いと、拡張が入っていても見つけられず `2` を返す。（出典：S1）
2. （根拠）指示者が、2つの Claude アカウントを、拡張を入れた2つのプロファイルにそれぞれ紐づけて使うと決めた。（決定日：2026-12-09）

### 3. `launch_profile.sh` の1は、Chrome かプロファイルの場所

1. 記録なし

### 4. `launch_profile.sh` の4は、Chrome が起動したまま

1. 記録なし

### 5. `launch_profile.sh` の5は、未パッケージの拡張の登録

1. 記録なし

### 6. 待っても0件で、★のプロファイルが起動したものと違えば、`CHROME_PROFILE_DIR`

1. 記録なし

### 7. 2件目以降のダウンロードが止められたら、複数のダウンロードの許可

1. （知見）許可はオリジンごとの設定で、プロファイルに残る。（出典：なし）

### 8. 設定は補わない

1. 記録なし

## 判断定数の理由

なし
