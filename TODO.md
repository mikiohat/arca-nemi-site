# Pending site work

仕様の正本は secret-sauce の `story-generator/shared/story-design.md`。

## メッセージカード（アルカとネミ以外の発言を出す）

- types.ts: Speaker に `message` を追加し、差出人と手段の欄を持たせる
- ConversationBubble（または新しい部品）: 左寄せの明るいカードに「📩 差出人（手段）」の見出しを付けて表示する。顔アイコンは出さない。peek と recap は付けない
- validate-story.ts: `message` の行に差出人と手段があるか確認する。peek と recap が付いていたらエラー
- 見出しの英語の形を決める（例：`Message card (General Affairs, Brooks / Ticket)`）
- 実装されるまで、Step5 は `narration` に仮変換している。実装後に差し替える
- 仕様：story-design.md「アルカとネミ以外の発言（メッセージカード）」

## recap（台詞の裏面に、過去の回の振り返りを出す）

- types.ts: StoryLine に `recap?: { slug: string; note: LocalizedText }` を追加
- StoryRenderer: ledger の order とタイトルから見出しを作る。参照先の story.enabled が live ならリンクを付ける
- ConversationBubble: recap 用の裏面（見出し＋本文＋リンク）。SQL peek と見た目で区別する
- validate-story.ts: slug が ledger にあるか確認する。peek と recap が同じ台詞に付いていたらエラー。recap は1話2つまで
- 英語の見出しの形（例：`Story 7: …`）を決める
- 仕様：story-design.md「過去話の振り返り（recap）」

## peek の上限を上げる

- validate-story.ts: peek の上限を4から5にする（6つ以上でエラー）
