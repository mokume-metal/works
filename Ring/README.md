# Ring — p5.js の Triangle Strip を mokume へ

![虹の輪 (頂点数 6)](https://github.com/user-attachments/assets/ea0dde98-8bdf-42c0-a045-afc95effa12a)

制作トラック ([mokume ADR-0022](https://github.com/mokume-metal/mokume/blob/main/docs/decisions/0022-production-track.md)) の 4 本目。Garden・Solids と同じく、これは作品であると同時に**物差し**である。

Garden が測ったのは 2D の入門語彙、Solids が測ったのは立体の語彙で、**頂点を自分で並べて形を作る経路は 1 度も通っていなかった**。原形 (円・矩形・箱・球) の外へ出る道はここ 1 本しかないうえ、口の数もいちばん多い (`beginShape` / `vertex` / `bezierVertex` / `quadraticVertex` / `curveVertex` / `beginContour` / `normal` / `endShape`)。

[Triangle Strip](https://p5js.org/examples/Angles-And-Motion-Triangle-Strip/) は、二重の円の上に頂点を交互に置いて帯にし、頂点ごとに色を変えて虹にする 38 行の例である。**頂点列を測るには理想の形をしている** — 帯の並べ方・頂点ごとの塗り・マウスで変わる頂点数が、この 1 本に全部入っている。

**作り替えず、1 行ずつ写している。** 面 720x400・背景 0・内半径 100 / 外半径 150・頂点数は `map(mouseX, 0, width, 6, 60)` を丸めたもの・角度の刻みは `180 / pointCount` 度まで原典どおりに保ってあるのは、「p5 の頂点列の語彙のどこに mokume の対応物が無いか」を対応表として取り出すためである。

**そして、この作品は外から動かさないと動かない。**

![外から送ったマウス位置で頂点数が 6 から 60 へ変わる](https://github.com/user-attachments/assets/a1e42063-350b-4aa9-8ce5-8ae63238ee23)

> 撮影範囲: 走っているスケッチの面だけ (`.mokume/observe` が書き出した絵で、画面は撮っていない)。60 枚・4 秒。**外から `mouseMoved` を送っては 1 枚撮る**を往復して、頂点数が 6 → 60 → 6 と変わるところを見てほしい。頂点数はマウスの位置からしか決まらないので、**窓を持たずに描くと 6 のまま動かない**。

## 走らせる

```bash
mokume run .      # 作って走らせる
mokume watch .    # 保存したら作り直して差し替える
mokume mcp .      # 走っているスケッチを外から観測する
```

## どの mokume で描いたか

**`Package.resolved` が固定している版がそのまま答えで、コミットしてある。** この作品のコミットを checkout すれば mokume も当時の版に戻る。

**同じフレーム番号からは同じ絵が出る** (mokume の [ADR-0001](https://github.com/mokume-metal/mokume/blob/main/docs/decisions/0001-founding-principles.md) 原則 2)。このスケッチは時刻も乱数も使わず、姿勢を決めるのは `mouseX` だけなので、**窓を持たずに描いた絵はフレーム番号によらず同じ**になる。

**`v0.5.0` → `v0.6.0` で、この絵は 1 ビットも動かなかった。** 同じ版上げで Garden の円の縁と Grain の重ね塗りは動いている ([Garden](../Garden/README.md#v060-で動いたもの) / [Grain](../Grain/README.md)) — 動いたのは**塗りの縁が半端な画素に載るとき**の被覆の置き方で、この作品が置く帯は頂点をそのまま並べたものなので当たらない。

### v0.9.0 で動いたもの

**`v0.7.0` → `v0.9.0` で、帯だけが動いた。** 288000 画素のうち 30551 (10.6%) で、これは**虹の帯そのものの面積**である。4 枚 (frame 1 / 61 / 121 / 181) の差がすべて同じなのは、この絵が時刻に依らないためである。

**背景の黒は 1 ビットも動いていない** — 動いた 30551 画素のうち、前後どちらかが背景と同じ色だったのは 89 画素しかない。灰色 (赤・緑・青が等しい色) は新しい作業空間でも動かないという約束どおりである。

| | |
| --- | --- |
| 動いた画素のうちの平均の差 | 9.5 / 255 |
| 最大の差 | 255 |
| 絵に出てくる色の種類 | 11217 → **17462** |

**色数が 1.6 倍に増えたのが、いちばん効いた変化である。** 頂点ごとの色は `map` で色相を回して作っているので、旧版では原色の付近で頭打ちになって**同じ値へ潰れていた**。数を sRGB の原色として受けるようになった結果、その潰れが解けて階調が戻った。目で見ると、原色へ振り切っていた緑とマゼンタの彩度が落ち着いて見える。

**原典に近づいた方向なので mokume へは戻していない** — 数と色の対応は works 自身が [mokume#911](https://github.com/mokume-metal/mokume/issues/911) として戻したもので、そこが塞がった結果である。

**この作品は毎回まったく同じ絵を出す**ので、上の数はすべて版差である (同じ `v0.9.0` で 2 回撮って 1 ビットも違わないことを確かめた)。

**上の 2 枚は `v0.9.0` で撮り直したものへ貼り替えた** ([#76](https://github.com/mokume-metal/works/issues/76))。この 13 本のなかで、彩度の落ち着きが目で見て分かるのはこの作品だけである。

**上げ先は Gyazo ではなく GitHub の添付になっている。** 貼り替えようとした時点で Upload API は 502 を返し続けており、しかも**それまでに上げた 67 枚が全部 404 になっていた** — 上げ直す先が無いので、手元のファイルをブラウザから Issue のコメント欄へ貼って `github.com/user-attachments/…` を得ている (手順は mokume の `visual-evidence` スキル)。他の 12 本の README はまだ絵を失ったままで、[#80](https://github.com/mokume-metal/works/issues/80) が追っている。

**貼り替えた絵で色数を数え直すと 17480 で、上の表の 17462 より 18 多い。** 頂点数はマウスの位置からしか決まらないので 6 から 60 まで 55 通り振って数えたが、**17462 になる位置は 1 つも無かった** (頂点数 6 が最大で 17480、7 で 14747、以降は減る)。絵の側は 3 回撮ってもバイト一致し、`run` と `watch` でも一致するので、**食い違っているのは #75 の測り方のほう**である。表は測ったときの記録としてそのまま残す。

**動くところは外から確かめる。** 窓口とスケッチで区画の基準を揃えて立て、`mouseMoved` を送っては撮る。

```bash
MOKUME_WORK_DIR="$PWD" mokume run Ring   # 作品の親から立てるとき
```

送った位置と、スケッチが差し出した頂点数 (`expose`) の実測:

| 送った `mouseX` | `pointCount` | 期待 |
| --- | --- | --- |
| 0 | 6 | 6 |
| 360 | 33 | 33 |
| 719 | 60 | 60 |

**送った座標はそのまま面の座標として届く。** 窓の大きさにも位置にも影響されない。

### v0.56.1 で動いたもの

**1 行を書き換えた。** `v0.53.0` から設定は型から 1 度だけ読まれ、インスタンスの `var settings` は**組めても黙って読まれない** (既定の 960×540 で立ち上がる) ので、`static var settings` にした。

`mokume render --fps 30 --seconds 3` の 90 枚と `--fps 2 --seconds 60` の 120 枚を、`v0.38.0` の書き出しと画素ごとに突き合わせた。**絵は 1 ビットも動いていない。**

## p5.js との対応

**`v0.6.0` で、書く側の仕事が全部なくなった。** 帯 (`.triangleStrip`)・色相で作る色・`map` / `radians` がまとめて面に入り、**原典と違うのは 1 つだけ**になった (原点の取り方)。踏んだ経緯は下に残してある。

| p5.js | mokume | |
| --- | --- | --- |
| `beginShape()` / `vertex(x, y)` / `endShape()` | 同名。引数の順も同じ | そのまま当たる |
| `fill()` を `vertex()` の間で切り替える | **同じように効く** | 置いた時点の塗りが頂点ごとに残る (`BuildingVertex.fill`)。原典の虹はこれがそのまま当たった |
| `beginShape(TRIANGLE_STRIP)` | `beginShape(.triangleStrip)` | **`v0.6.0` から同じ 1 語で書ける** (扇も `.triangleFan` で入った)。→ [mokume#882](https://github.com/mokume-metal/mokume/issues/882) |
| `map(v, a, b, c, d)` | `map(_:_:_:_:_:)` | **`v0.6.0` から同名**。原典と同じく範囲は締めない。→ [mokume#883](https://github.com/mokume-metal/mokume/issues/883) |
| `angleMode(DEGREES)` | `radians(_:)` | **単位を切り替える状態は持たない**作りなので、度は呼ぶ 1 行で直す。→ [mokume#883](https://github.com/mokume-metal/mokume/issues/883) |
| `colorMode(HSB)` + `fill(色相, 255, 255)` | `color(hue:saturation:brightness:)` | **`v0.6.0` から入った** ([#778](https://github.com/mokume-metal/mokume/issues/778))。目盛りは 360/100/100。**彩度と明度に 255 を渡してはいけない** — 下記 |
| `round(x)` | `x.rounded()` | Swift の語彙 |
| `mouseX` | `mouseX` | 同じ。**外から送った座標も面の座標のまま届く** |
| `createP()` / `label.html(...)` | `expose(_:_:)` | DOM は持たない。代わりに観測へ差し出すと、**撮った絵と同じ応答に値が載る** |
| `createCanvas(w, h, WEBGL)` | `SketchSettings(width:height:)` | 描き方のモードが無い。**原点は左上**なので、原典の `translate(-centerX, -centerY)` は**置かなくてよい** (Solids では逆に 1 行増えた) |
| `background(0)` | `background(0)` | **`v0.6.0` から同じ**。素の数値は 0–255 |
| 既定の輪郭 = 黒 | 既定の輪郭 = **白** | 原典は背景に沈むが、こちらは**三角形の継ぎ目が白く出る**。下記 |
| `describe(...)` | **無い** | 落とした |

### 踏んだもの — 3 つとも `v0.6.0` で塞がった

移した当時 (`v0.5.0`) に書く側の仕事になっていたものと、いまの姿を並べる。**消さずに残す** — 何を踏んで、どの版で塞がったかは記録である。

#### 1. 頂点の並べ方に、帯も扇も無かった

原典は `beginShape(TRIANGLE_STRIP)` の 1 語で「3 つ目からは直前の 2 点を使い回す」と宣言する。`v0.5.0` の `VertexKind` にあったのは 4 つで、**帯も扇も四角 (`QUADS` / `QUAD_STRIP`) も無かった**。

`.triangles` で写せはしたが、使い回しは書く側が行うことになっていた。

```swift
// v0.5.0 まで — 帯なら 2n 点。三角形なら 3(n-2) 点 (60 点の輪で 118 → 174 へ増える)
beginShape(.triangles)
for i in 0..<(strip.count - 2) {
    for point in [strip[i], strip[i + 1], strip[i + 2]] {
        fill(point.fill)
        vertex(point.x, point.y)
    }
}
endShape()
```

**同じ頂点を 3 回書くので、位置と色を先に溜める場所も要った** (`Ring.Point`)。原典が置くそばから `vertex()` を呼べるのは、使い回しを面の側が引き受けているからである。

→ [mokume#882](https://github.com/mokume-metal/mokume/issues/882) (**閉じた**)

**`v0.6.0` で `.triangleStrip` が入り、原典と同じ形になった。** 溜める型 (`Point`) も畳む関数 (`fold`) も要らなくなり、頂点も 2n へ戻った。

```swift
// v0.6.0 から — 原典と同じ
beginShape(.triangleStrip)
for _ in 0...pointCount {
    fill(color(hue: angle, saturation: 100, brightness: 100))
    vertex(x, y)
    ...
}
endShape()
```

**書き出した絵は 1 ビットも変わらない** (`78af752b…`)。帯は 1 枚おきに巻きを揃えて畳まれるので、手で `(i, i+1, i+2)` と並べたものと同じ三角形が出る。

#### 2. 角度の単位変換と写像が無かった

原典が 1 語で書く `map()` と `angleMode(DEGREES)` に当たるものが無く、どちらも自分で書いていた。

```swift
// v0.5.0 まで
let pointCount = Int((6 + (mouseX / width) * (60 - 6)).rounded())   // map()
private static func radians(_ degrees: Float) -> Float { degrees * .pi / 180 }
```

**これは面の側が待っていたものである。** アンブレラ ([`Sources/mokume/Umbrella.swift`](https://github.com/mokume-metal/mokume/blob/main/Sources/mokume/Umbrella.swift)) は三角関数 7 本を名指しで通したところで、こう書いて止めていた。

> 角度の単位変換・補間・写像は**ここに足さない**。「毎回書いている」ものが作品トラック (ADR-0022) から見えてから決める (ADR-0001 原則 4・#193)。

作品トラックから見えたので戻した。Garden は「`map` / `lerp` / `constrain` は無いが 1 度も要らなかった」と書いており、**要った作品はこれが最初**である。

→ [mokume#883](https://github.com/mokume-metal/mokume/issues/883) (**閉じた**)

**`v0.6.0` で `map` / `radians` / `degrees` が面に入った。** どれもラベルの無いグローバル関数なので、原典の `round(map(mouseX, 0, width, 6, 60))` が字面ごと写せる。`angleMode()` は**入っていない** — 単位を切り替える状態を持たない作りで、単位は呼んだ 1 行から読める。

#### 3. 色相で色を作れなかった

原典は `colorMode(HSB)` を宣言して `fill(角度, 255, 255)` と書く。`v0.5.0` の `LinearRGBA` が受けるのは表示値の 3 つだけだったので、**色相から表示値を作る式を 16 行書いていた** (`Hue.swift`)。

**Issue にはしなかった** — `main` には既に [mokume#778](https://github.com/mokume-metal/mokume/issues/778) が入っており、リリースに乗るのを待っている状態だったためである。`v0.6.0` で乗った。

```swift
// v0.6.0 から
fill(color(hue: angle, saturation: 100, brightness: 100))
```

**`Hue.swift` は丸ごと消えた。** 色相が自動で巻き戻る (0–360 の外を折り返す) ので、原典の角度が最後の数点で 360 度を越えても書き足すことは無い。

### 詰まらなかったが、違うところ

- **既定の輪郭の色が逆を向いている。** p5 の既定は黒で、原典は背景が黒なので線が沈む。mokume の既定は白 (`Canvas.currentStroke`) なので、**同じコードから三角形の継ぎ目が見える絵が出る** (上の静止画)。線を引く場所も本数も原典と同じで、違うのは色だけ。`noStroke()` を 1 行足せば原典の見た目になるが、**原典に無い行なので足していない**
- **原典の `translate(-centerX, -centerY)` を落とせる。** あれは WEBGL の中央原点を左上へ戻す 1 行で、mokume の原点は初めから左上である。Solids では逆に「中央へ寄せる 1 行」を足すことになった — **同じ違いが、例によって足す側にも引く側にも出る**
- **窓が開いた直後だけ、送った位置が上書きされる。** 立ち上げ直後に `mouseMoved` を 1 件送って撮ったら、送っていない値が返った (送 360 に対し 14 = 実際のポインタの位置)。窓が本物のポインタの下に開くと、その位置が出来事として届くためである。**送る → 応答を待つ → 撮る**を往復すれば起きない (上の実測はすべてこの往復で取っている)
- **観測と入力の区画は、起動の瞬間に無いと効かない。** 立ててから `input` を初めて呼ぶと「区画を作ったので起動し直せ」と言われる。既知 ([mokume#464](https://github.com/mokume-metal/mokume/issues/464))
- **彩度と明度に、原典の数をそのまま渡してはいけない。** 原典は `fill(角度, 255, 255)` と書くが、p5 は `colorMode(HSB)` の上限を 100 に採るので `255` は 100 へ丸められる。**mokume は丸めず、上へ突き抜けたぶんを色域の外の色として保つ** — 同じ数を渡すと違う絵が出るので、原典で実際に効いている `100` のほうを書いている。目盛りは 360/100/100 で、Processing (3 成分とも 0–255) ではなく p5 に揃っている
- **`expose()` は観測の応答にそのまま載る。** 撮った絵と同じ応答に `values.pointCount` が入るので、絵と数字の対応を 2 つのファイルを読む間合いに賭けずに済む。works で使ったのはこれが初めて

### 書いた量

| | 実質の行数 (コメント・空行を除く) |
| --- | --- |
| 原典 (p5.js) | 38 |
| Ring (`Ring.swift` + `Hue.swift`) — `v0.5.0` のとき | 65 |
| Ring (`Ring.swift` だけ) — `v0.6.0` の語彙で書き直した後 | **29** |

**36 行減り、原典より短くなった。** 内訳は `colorMode(HSB)` の代わり (16)・帯を三角形へ畳むぶん (5)・頂点を溜める型の宣言 (5)・`map` と `radians` (2)・色を 3 つ書き下すぶん。**どれも `v0.6.0` が面に口を足したぶんそのまま**で、こちらの工夫ではない。

原典より短いのは、原典がラベルを出す DOM の 3 行 (`createP` / `style` / `position`) と `describe()` を持つのに対し、こちらは `expose()` 1 行で済むためである。**移植で「別の書き方に組み替えた」箇所は 0 になった。**

原典が持っていて落としたのは `describe()` と、ラベルを出す DOM の 3 行 (`createP` / `style` / `position`) — 後者は `expose()` 1 行に置き換わっている。

### 書き出しの口を写すのは、これで 4 度目だった

[`main.swift`](Sources/Ring/main.swift) が持っていた `--render` / `--frames` は Solids から写したもので、Solids は Garden から、Garden は Grain から写していた。**4 つを diff すると、違うのはコメントと 3 行の識別子だけ**だった。

作品ではないので mokume の Issue にはしていないが、**絵を書き出す口が道具の側に無い**ことの現れではある (`mokume run` は引数を通さないので、書き出しは実行ファイルへ直に渡すしかなかった)。**この口は作品から外した** — works に置くのは普通に作品を作った例なので、道具を測る仕掛けは持たせない。mokume 側には `save(_:)` と `beginRecord(_:)` があるが、どちらもスケッチの中から呼ぶ口なので、**外から「何枚書き出せ」と言う経路にはならない**。

## mokume へ戻したもの

**2 本とも閉じた。消さずに残す** — 何を踏んで、どの版で塞がったかは記録である。

| 踏んだもの | | いま |
| --- | --- | --- |
| 頂点の並べ方に帯・扇・四角が無く、`TRIANGLE_STRIP` を写すと使い回しが書く側の仕事になる | [mokume#882](https://github.com/mokume-metal/mokume/issues/882) | 閉じた (`v0.6.0`)。帯と扇が入った。**四角 (`QUADS` / `QUAD_STRIP`) はまだ無い** |
| 角度の単位変換と写像 (`map` / `radians`) が無い — アンブレラが待っていた実需 | [mokume#883](https://github.com/mokume-metal/mokume/issues/883) | 閉じた (`v0.6.0`) |
