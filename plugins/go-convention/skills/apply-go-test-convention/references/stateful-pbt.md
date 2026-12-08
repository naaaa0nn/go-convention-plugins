# ステートフル PBT

コマンドの列を通して成り立つ不変条件を、生成した列で確かめる形である。中心は一つで、**期待は実装から求めず、テストの中に書いた素朴なモデルから求める。** 実装から求めた期待は実装と同じ誤りを持ち、列が不変条件を破っても緑になるからである。

## 形

- **状態**：`rapid.Check` の関数の中に、実装の集約と、モデルの状態（集合や数のような素朴な値）を並べて持つ。モデルの上限のような数は、実装の定数を読まずにモデルの値として書く。
- **操作**：`t.Repeat` の map のキーをコマンドの業務の名前にする。各操作は引数を生成して実装のコマンドを呼び、同じ引数でモデルの事前条件を評価して、受けるか拒むかが一致することを確かめる。受けたら実装とモデルの両方を次の状態へ進める。
- **生成**：モデルが拒む引数（上限ちょうど、借りていない本）も生成する。受けた操作と拒んだ操作を数え、どちらも一件以上あることを最後に確かめる。受ける側だけを生成すると、ガードを外しても緑になる。
- **確かめ**：map の空のキー `""` の関数は各操作の後に走る。ここで、モデルの不変条件をそのまま Go の式に写して、実装の公開の取り出しで観測した値に当てる。あわせて、実装の値がモデルの状態と対応すること（抽象化の関数）を確かめる。操作が変えないはずの値も確かめる。書き忘れた値は、気付かないうちに変わるからである。
- **変異の確認**：書いた後に一度、実装の事前条件を一つずつ外し、性質が赤になることを見てから戻す。赤にならない条件は、生成がその条件を通っていないので、生成を直す。
- **回数と再現**：既定の 100 回で回す。失敗の再現は rapid が表示した `-rapid.seed` で、試行を増やすときは `-rapid.checks` で行う。

## 破れたとき

rapid が縮めた反例（最も短い操作の列）を、業務の言葉で一つの場面にする。テストがモデルを写し間違えていたなら、テストを直す。実装がモデルと違うなら、その場面を資料の BDD で確かめ、資料が答えを決めていれば、その BDD を担うケースで赤にしてから実装を直す。資料が答えを決めていなければ、反例の列と、モデルと実装のそれぞれの結果を添えて資料の持ち主へ返し、どちらかに推測で合わせない。

## 例

被験体は、貸出中の本の集合を持つ利用者で、`Borrow` と `Return` が上限と二重の貸出を拒む。不変条件 INV-01 は「貸出中の本は上限を超えず、同じ本を二重に借りない」である。

```go
package lending_test

import (
	"testing"

	"example.com/pbt/lending"
	"pgregory.net/rapid"
)

func TestNewBorrower(t *testing.T) {
	t.Parallel()
	// BDD のケースの表と、その実行はここに置く（省略）。

	t.Run("3f9a10 INV-01 貸出中の本は上限を超えず、同じ本を二重に借りない", func(t *testing.T) {
		t.Parallel()
		// 根拠: 業務知識の「貸出の上限」と、形式のモデルの INV-01。
		const limit = 3 // モデルの上限。実装の定数を読まない
		books := []lending.BookID{lending.NewBookID(1), lending.NewBookID(2), lending.NewBookID(3), lending.NewBookID(4)}
		accepted, refused := 0, 0

		rapid.Check(t, func(t *rapid.T) {
			borrower := lending.NewBorrower()
			model := map[lending.BookID]bool{} // モデルの状態: 貸出中の本の集合

			t.Repeat(map[string]func(*rapid.T){
				"借りる": func(t *rapid.T) {
					book := rapid.SampledFrom(books).Draw(t, "book")
					next, err := borrower.Borrow(book)
					if len(model) < limit && !model[book] { // モデルの事前条件
						if err != nil {
							t.Fatalf("モデルは受けるが実装が拒んだ: %v", err)
						}
						borrower, model[book] = next, true
						accepted++
						return
					}
					if err == nil {
						t.Fatalf("モデルは拒むが実装が受けた: %v", book)
					}
					refused++
				},
				"返す": func(t *rapid.T) {
					book := rapid.SampledFrom(books).Draw(t, "book")
					next, err := borrower.Return(book)
					if model[book] {
						if err != nil {
							t.Fatalf("モデルは受けるが実装が拒んだ: %v", err)
						}
						borrower = next
						delete(model, book)
						accepted++
						return
					}
					if err == nil {
						t.Fatalf("モデルは拒むが実装が受けた: %v", book)
					}
					refused++
				},
				"": func(t *rapid.T) { // 各操作の後に走る
					got := borrower.Borrowing()
					seen := map[lending.BookID]bool{}
					for _, book := range got {
						if seen[book] || !model[book] { // INV-01 とモデルとの対応
							t.Fatalf("貸出中の本 %v がモデル %v と合わない", got, model)
						}
						seen[book] = true
					}
					if len(got) != len(model) || len(got) > limit {
						t.Fatalf("貸出中の本 %v がモデル %v と合わない", got, model)
					}
				},
			})
		})

		if accepted == 0 || refused == 0 {
			t.Fatalf("受けた操作 %d 件、拒んだ操作 %d 件。両方を生成していない", accepted, refused)
		}
	})
}
```
