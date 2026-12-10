# Solids — p5.js の 3D Geometries を mokume へ

<img width="710" height="400" alt="8 つの立体が並んで回る (frame 200)" src="https://github.com/user-attachments/assets/17848dea-b5f9-4f5a-b739-c13218328160" />

制作トラック ([mokume ADR-0022](https://github.com/mokume-metal/mokume/blob/main/docs/decisions/0022-production-track.md)) の 4 本目。Garden と同じく、これは作品であると同時に**物差し**である。

Garden が測ったのは p5 の **2D の入門語彙だけ**だった (`ellipse` / `fill` / `random` / `mousePressed`)。mokume が売りにしている**立体の語彙は 1 つも測られていない** — Grain の `Slab` は立体だが、p5 の書き方を持ち込んだものではないので対応表にはならない。

[3D Geometries](https://p5js.org/examples/3D-Geometries/) は、p5 の WEBGL モードが持つ原形 7 つ (plane / box / cylinder / cone / torus / sphere / ellipsoid) と `model()` を 1 画面に並べ、全部を毎フレーム 1 度ずつ 3 軸に回すだけの例である。**立体の語彙の対応を測るには理想の形をしている。**

**作り替えず、1 行ずつ写している。** 面 710x400・背景 250・8 つの区画の座標・毎フレーム 1 度まで原典どおりに保ってあるのは、「p5 の立体の語彙のどこに mokume の対応物が無いか」を対応表として取り出すためである。

**そして、いちばん大きい差は動かすと出る。**

![回しても面の色が動かない](https://i.gyazo.com/e1c41c62db30204953b3830be5603d2d.webp)

> 撮影範囲: 当時の書き出しの口 (`--frames`) が出した連番 PNG から作ったもので、画面は撮っていない。120 フレーム (6 秒・20fps)、形は 120 度回っている。**回っているのに、面ごとの色が 1 度も入れ替わらない**ところを見てほしい — 原典では回すたびに色が泳ぐ。理由は[下記](#踏んだもの)。

## 走らせる

```bash
mokume run .      # 作って走らせる
mokume watch .    # 保存したら作り直して差し替える
mokume mcp .      # 走っているスケッチを外から観測する
```

## どの mokume で描いたか

**`Package.resolved` が固定している版がそのまま答えで、コミットしてある。** この作品のコミットを checkout すれば mokume も当時の版に戻る。

**同じフレーム番号からは同じ絵が出る** (mokume の [ADR-0001](https://github.com/mokume-metal/mokume/blob/main/docs/decisions/0001-founding-principles.md) 原則 2)。このスケッチは乱数も揺らぎも使わないので、姿勢はフレーム番号だけで決まる (原典と同じく `frameCount` から角度を作る)。

**`v0.5.0` → `v0.6.0` で、この絵は 1 ビットも動かなかった。** 同じ版上げで Garden の円の縁と Grain の重ね塗りは動いている ([Garden](../Garden/README.md#v060-で動いたもの) / [Grain](../Grain/README.md)) — 動いたのは**塗りの縁が半端な画素に載るとき**の被覆の置き方で、この作品が置くのは原形の立体だけなので当たらない。

### v0.9.0 で動いたもの

**`v0.7.0` → `v0.9.0` で、この作品でいちばん大きい欠けが埋まった。** 球に**黒い緯線・経線が出るようになった** — [下記の「2. 組み込みの立体に `stroke()` が効かない」](#2-組み込みの立体に-stroke-が効かない)で「置いても何も変わらない」と記録した `stroke(0)` が、**原典どおりに効くようになった**。[mokume#850](https://github.com/mokume-metal/mokume/issues/850) が塞がった結果である。

**線が出るのは球だけである。** 他の 7 つは `noStroke()` の中にあり、原典も球にだけ線を置く — つまり**この 1 本だけが原典と同じ絵になった**。

動いた画素は 710x400 のうち 7.9〜12.2% (4 枚)。**背景の 250 は動いていない** (動いた 34617 画素のうち、前後どちらかが背景と同色だったのは 1219 画素だけ)。灰色が動かないのは新しい作業空間の約束どおりで、残りは立体の塗りが sRGB の原色で解き直されたぶんと、新しく載った線である。

**この作品は毎回まったく同じ絵を出す**ので、上の数はすべて版差である (同じ `v0.9.0` で 2 回撮って 1 ビットも違わないことを確かめた)。

**上の絵は `v0.9.0` の frame 200 で撮り直したものへ貼り替えた。** 球の緯線・経線が出たぶんと、貼り替えを止めていた**矢じり (8 つ目) が写らない**件 ([#74](https://github.com/mokume-metal/works/issues/74)) が、これで 1 枚にそろった。矢じりの件は版上げとは無関係で、`v0.7.0` の絵にも出ていなかった — 原因は起こし方のほうにある ([4. 同梱した資産が symlink 越しの起動で見つからない](#4-同梱した資産が-symlink-越しの起動で見つからない))。

**上げ先は Gyazo ではなく GitHub の添付である。** Upload API が 502 を返し続けているうえ、**それまでに上げた 67 枚が全部 404 になっている** ([#80](https://github.com/mokume-metal/works/issues/80) が追っている)。[Ring](../Ring/README.md) が先に退避した経路と同じもので、手元のファイルをブラウザから Issue のコメント欄へ貼って `github.com/user-attachments/…` を得ている ([#81](https://github.com/mokume-metal/works/pull/81))。**すぐ下のアニメーション WebP はまだ Gyazo のままで、いまは表示されない。**

### v0.56.1 で動いたもの

**2 行を書き換えた。** `v0.53.0` から設定は型から 1 度だけ読まれ、インスタンスの `var settings` は**組めても黙って読まれない** (既定の 960×540 で立ち上がる) ので、`static var settings` にした。文字列から断片を作る口が `v0.39.0` で `makeShader(…)` から p5.js と同じ綴りの `createShader(…)` に改まったので、法線で塗る断片を作る 1 箇所を書き換えた。

`mokume render --fps 30 --seconds 3` の 90 枚と `--fps 2 --seconds 60` の 120 枚を、`v0.38.0` の書き出しと画素ごとに突き合わせた。**絵は 1 ビットも動いていない。**

## p5.js との対応

**原形は 7 つのうち 6 つが同名で当たる。** 綴りも引数の順も同じで、置くところまでは機械的に進んだ。詰まったのは**形ではなく、面の塗り方と線**である。

| p5.js | mokume | |
| --- | --- | --- |
| `plane` / `box` / `cylinder` / `cone` / `torus` / `sphere` | 同名。引数の順も同じ | `plane(70)` の**1 引数の短縮形だけ無い** (`plane(70, 70)` と書く) |
| `push()` / `pop()` | `push()` / `pop()` | 同じ。行列と塗りの両方を積む |
| `translate(x, y, z)` / `rotateX` / `rotateY` / `rotateZ` | 同じ | そのまま当たる |
| `scale(x, y, z)` | 同じ | 軸ごとに違う倍率も効く (下の `ellipsoid` で使う) |
| `frameCount` | `frameCount` | 同じ。1 から始まるのも同じ |
| `loadModel(path)` | `loadModel(_:normalize:)` / `requestModel(_:normalize:)` | **`normalize` の既定が逆** (p5 は整えない・mokume は整える)。読むのは OBJ だけで、材質は読まない |
| `model(geometry)` | `model(_:)` | 同じ |
| `background(250)` | `background(250)` | **`v0.6.0` から同じ**。素の数値は 0–255 で、灰色 1 つの形もある |
| `createCanvas(w, h, WEBGL)` | `SketchSettings(width:height:)` | **描き方のモードが無い** (立体も面も同じ面に出る)。ただし**原点は左上**なので、原典の座標を使うには中央へ寄せる 1 行が要る |
| `angleMode(DEGREES)` | `radians(_:)` | **単位を切り替える状態は持たない**作りなので、度は呼ぶ 1 行で直す (`v0.6.0` から面にある) |
| `ellipsoid(a, b, c)` | **無い** | `scale(a, b, c)` + `sphere(1)` で作る。→ [mokume#849](https://github.com/mokume-metal/mokume/issues/849) |
| `normalMaterial()` | **無い** | 断片で書く。ただし**原典と同じ絵にはならない**。下記 |
| `stroke(0)` + `sphere(50)` | **`v0.9.0` から当たる** | `v0.7.0` までは組み込みの立体が線を持たず、置いても何も変わらなかった。下記 |
| `describe(...)` | **無い** | 落とした |

### 踏んだもの

#### 1. 面の向きを、世界でも視点でもない座標でしか受け取れない

原典は `normalMaterial()` で塗る — 面の向きをそのまま色にする材質で、p5 はこれを**視点の座標**で渡す (`gl_FragColor = vec4(vVertexNormal, 1.0)`)。だから**回すと色が泳ぐ**。原典の説明文が「多色の表面」と言っているのはこの動きのことである。

mokume の材質は `shininess` / `metalness` / `ambient` / `emissive` の 4 つで、面の向きを色にするものは無い。断片で書くことになるが、断片が受け取れる向きは `Fragment.shapeNormal` **ただ 1 つで、これは形自身の座標である**。

```metal
float3 normal = in.shapeNormal;   // 形を回しても値が変わらない
```

模様を表面に留めるにはちょうどよい約束だが (Grain がこれを求めていた)、`normalMaterial()` を写すには足りない。**世界の座標でも視点の座標でも面の向きを受け取る手が無い。**

結果、上のアニメーションのとおり**面ごとの色が固定される**。平らな面はいちばんはっきり出る — 原典の plane は回るたびに色が変わるが、こちらは 120 フレームを通して 1 ビットも動かない (実測: frame 1 も frame 200 も `#0000ff` 一色)。

→ [mokume#847](https://github.com/mokume-metal/mokume/issues/847)

#### 2. 組み込みの立体に `stroke()` が効かない

原典は球にだけ黒い線を置く。コメントに「動きを見せるため」と書いてあるとおり、**塗りだけでは回っているかどうかが分からない**からである (球は回しても輪郭が変わらない)。

mokume では**何も出ない。** `stroke()` を置いても置かなくても絵が変わらない。

```bash
# 太さ 6 の赤にしても、1 ビットも変わらない (実測)
# 2f1ecdf61dc7af538640d5bf8500884113791e48a5af88adb5c965340578cef0  stroke なし
# 2f1ecdf61dc7af538640d5bf8500884113791e48a5af88adb5c965340578cef0  strokeWeight(6) + 赤
```

線を引く仕掛け自体はある (`Canvas+Solid.swift` の `strokeSolidRing` — 視線に正対する帯として世界の座標で組む) が、**そこへ入るのは `beginShape()` で自分で並べた頂点だけ**で、`box` / `sphere` などが通る `place()` は塗りしか置かない。

→ [mokume#850](https://github.com/mokume-metal/mokume/issues/850) — **`v0.9.0` で塞がった。** 組み込みの立体と読み込んだモデルに `stroke()` の線が引かれるようになり、**この作品の `stroke(0)` はいま効いている** (球に緯線と経線が出る)。上の「1 ビットも変わらない」は `v0.7.0` までの実測として残す。[v0.9.0 で動いたもの](#v090-で動いたもの)

#### 3. 表示値と線形の値を行き来する関数が断片に無い

`paint()` が返すのは線形の色だが、p5 が書き出しているのは表示値である。そのまま返すと**原典より 1 段暗い**絵になるので、`sRGB` の式を断片の中に自分で書いた ([`NormalPaint.swift`](Sources/Solids/NormalPaint.swift))。

Swift 側には `LinearRGBA.display(red:green:blue:)` があるので、**同じ式が断片の側にだけ無い**という形の欠けである。Issue にはしていない — 5 行で書けるうえ、断片へ渡す `values` を `.color(.display(...))` にすれば変換済みで届くので、本当に要るのは今回のように**断片の中で数から色を作るとき**に限られる。

#### 4. 同梱した資産が symlink 越しの起動で見つからない

**8 つ目の矢じりだけが描かれない、という形で出た** ([#74](https://github.com/mokume-metal/works/issues/74))。他の 7 つは組み込みの立体なので、絵を見ただけでは「モデルが読めていない」と分からない。

原因は**どのパスで実行ファイルを起こしたか**である。`loadModel()` が探すのは作業ディレクトリと、実行ファイルの隣に並ぶ `*.bundle` の中だが、mokume はその隣を `FileManager.contentsOfDirectory(at:)` (URL 版) で列挙しており、**この API はディレクトリへの symlink を開けない** (`Code=20 "Not a directory"`)。SwiftPM が作る `.build/release` はまさに `out/Products/Release` への symlink なので、**そこから起こすと包みが候補列から丸ごと落ちる。**

| 起こしたパス | `loadModel("assets/arrowhead.obj")` |
| --- | --- |
| `.build/out/Products/Release/Solids` (実体) | 読める (14 面) |
| `.build/release/Solids` (symlink 越し) | `.notFound` — 探した 3 か所に包みが 1 つも入らない |

**`mokume run` も `swift run` も実体のパスを起こす**ので、上の[走らせる](#走らせる)に書いた道からは起きない。踏むのは、絵を撮るときのように実行ファイルを手で叩いたときである。

**この作品の側で直せたのは、読めなかったと分かるようにするところだけだった。** `try? loadModel(...)` と `if let` の組み合わせだと、読めなくても絵が 1 つ欠けるだけで診断も出ない — 実際、起票から原因に辿り着くまでに版を戻して撮り比べる回り道になっている。`do` / `catch` にして、mokume の説明 (**探した場所が並ぶ**) をそのまま標準エラーへ流すようにした。

→ [mokume#1330](https://github.com/mokume-metal/mokume/issues/1330)

### 詰まらなかったが、違うところ

- **`plane()` の断片にも面の向きが届く。** `Fragment.shapeNormal` の但し書きは「平面では 0」と言っているが、これは 2D の描画のことで、立体としての `plane()` は向きを持つ (実測: `#0000ff` 一色 = 法線 `(0, 0, 1)`)
- **`loadModel()` の `normalize` の既定が原典と逆。** p5 は整えないのが既定、mokume は整えるのが既定で、いちばん長い辺が面の短いほうの半分 (この面では 200 画素) になる。既定のままだと 175 画素おきの区画からはみ出すので、原典に合わせて `normalize: false` を渡した
- **`normalize: false` にすると縦軸が裏返らない。** 縦を面の約束 (下向き) へ合わせるのは*整える側*の仕事なので、OBJ の約束どおり y を上向きに書いたモデルは逆さに出る。原典がモデルを起こすために 1 行足しているのと同じ場所に `rotateX(.pi)` を置くことになった
- **モデルは宣言しないと見つからない。** `loadModel()` が探すのは作業ディレクトリと、実行ファイルの隣に並ぶ `*.bundle` の中である。`Package.swift` の `resources` を落とすと包みが作られず、**窓からは読めて `swift run` からは読めない**、が起きる

### 原典と違えたところ

**読むモデルだけ。** 原典は NASA の `astronaut.obj` (523KB) を読むが、こちらは向きの読める矢じりを自分で書いた ([`assets/arrowhead.obj`](Sources/Solids/assets/arrowhead.obj)・14 面)。測りたいのは `loadModel()` / `model()` が通るかであってモデルの形ではないので、第三者のアセットを持ち込む理由が無い。

### 書いた量

| | 実質の行数 (コメント・空行を除く) |
| --- | --- |
| 原典 (p5.js) | 60 |
| Solids (`Solids.swift` + `NormalPaint.swift`) | 97 |

> **この数は 93 のまま古くなっていた。** 93 は作った時点 ([#6](https://github.com/mokume-metal/works/pull/6)) の実測で、`v0.6.0` の語彙で書き直したとき ([#23](https://github.com/mokume-metal/works/pull/23)) に色を作る 3 行が消えて 90 になっている。今回の 7 行を足して 97 で、**数え方は当時と同じ** (コメントと空行を除いた行)。

差の 37 行のうち **19 行は `normalMaterial()` の代わりの断片**である。残りは中央へ寄せる 1 行・度をラジアンへ直す 1 行・`ellipsoid` を作る 1 行・色を 3 つ書き下すぶん・`Model` と `Shader` を持つ格納プロパティ・**モデルを読めなかったことを伝える 7 行** ([#74](https://github.com/mokume-metal/works/issues/74) で `try?` の受けから `do` / `catch` + 1 行の書き出しへ変えたぶん)。**移植で「別の書き方に組み替えた」箇所は 1 つだけ** (`ellipsoid` → `scale` + `sphere`)。

### 書き出しの口を写すのは、これで 3 度目だった

[`main.swift`](Sources/Solids/main.swift) が持っていた `--render` / `--frames` は Garden から写したもので、Garden は Grain から写していた。**3 つを diff すると、違うのはコメントと 3 行の識別子だけ**で、残りは 1 文字も変わらなかった。

作品ではないので mokume の Issue にはしていないが、**絵を書き出す口が道具の側に無い**ことの現れではある (`mokume run` は引数を通さないので、書き出しは実行ファイルへ直に渡すしかなかった)。**この口は作品から外した** — works に置くのは普通に作品を作った例なので、道具を測る仕掛けは持たせない。

## mokume へ戻したもの

**閉じた行も消さない。** 何を踏んで、どの版で塞がったかは記録である。

| 踏んだもの | | いま |
| --- | --- | --- |
| 面の向きを世界／視点の座標で受け取れず、`normalMaterial()` に当たるものが書けない | [mokume#847](https://github.com/mokume-metal/mokume/issues/847) | **閉じた** (2026-09-15 = `v0.8.1` の後・`v0.9.0` の前なので `v0.9.0` から効く)。**この作品はまだ使っていない** — 自分で書いた [`NormalPaint.swift`](Sources/Solids/NormalPaint.swift) のままで、置き換えは書き直しなので別の PR |
| 原形が 7 つのうち 6 つで、`ellipsoid()` が無い | [mokume#849](https://github.com/mokume-metal/mokume/issues/849) | 開いたまま。`scale` + `sphere(1)` の回避を続けている |
| 組み込みの立体に `stroke()` が効かない | [mokume#850](https://github.com/mokume-metal/mokume/issues/850) | **閉じた。`v0.9.0` から効く** — 原典どおり球に線が出るようになった ([v0.9.0 で動いたもの](#v090-で動いたもの)) |
| `rotateX(.pi)` が `v0.7.0` で通らなくなった — 総称の引数では暗黙メンバ参照が解決できない。`Float.pi` へ書き換えた | [mokume#1017](https://github.com/mokume-metal/mokume/issues/1017) | 閉じた。works 側は [#36](https://github.com/mokume-metal/works/pull/36) で `Float.pi` へ書き換え済み |
| 同梱した資産が symlink 越しの起動で見つからない — 置き場の列挙が URL 版の API で投げ、`try?` で空に畳まれる | [mokume#1330](https://github.com/mokume-metal/mokume/issues/1330) | 開いたまま。**正規の走らせ方 (`mokume run` / `swift run`) では踏まない**ので、この作品は回避を持たない ([4. 同梱した資産が symlink 越しの起動で見つからない](#4-同梱した資産が-symlink-越しの起動で見つからない)) |
