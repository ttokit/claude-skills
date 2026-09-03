# PRレビュー返信テンプレート

## 記法ルール

`{short_hash}` の直前・直後には**半角スペースまたは行頭/行末のみ**を置く。括弧で囲まない。
全角括弧・全角句読点・日本語文字が直接隣接すると GitHub 上で自動リンク化されない。
バッククォートで囲むのも不可（コードスパンは自動リンク対象外）。

- NG: `対応しました。（abc1234）` / `対応しました。abc1234`
- OK: `コミット abc1234 で修正しました。` / `対応しました。 abc1234`

## 修正完了

コミット {short_hash} で修正しました。

変更内容：
- {change_description}

{optional_explanation}

## 修正完了（簡潔版）

{change_description} を修正しました。 {short_hash}

## 修正完了（テストスキップ）

コミット {short_hash} で修正しました。

**注意**: {reason} のためテストをスキップしました。手動での確認をお願いします。

変更内容：
- {change_description}

## 反論

ご指摘ありがとうございます。

以下の理由により、現状の実装を維持します：
- {reason}

{optional_alternative_suggestion}

ご確認いただけますでしょうか。

## 部分的な同意

{acknowledged_part} についてのご指摘ごもっともです。

コミット {short_hash} で対応しました：
- {change_description}

{disagreed_part} については、以下の理由から現在のアプローチが適切と考えます：
- {reason}

## 質問/説明

ご質問ありがとうございます。

{explanation}

{optional_code_reference}
