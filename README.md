# SpokeCue｜回転コマの見分け帳

[配布ZIPをダウンロード](./SpokeCue-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

回っている看板を4コマ描いたら、反対向きに回してもまったく同じ絵になる。1か所だけ模様を変えて、違いを見せられるだろうか？ SpokeCueは、輪の一部を固定窓から見るアニメ向けに、区別できない速度と、目印が効く場所をコマごとに示すオフラインの設計ツールです。

**30秒で試す**：ZIPはフォルダーごと展開して、`index.html` をブラウザーで開きます。初期作例では「試す目印 X」を「元の模様」に切り替えると、−3、−1、+1、+3の4速度が一致します。10番を選ぶと候補は+3だけ。別速度−3との最初の違いは2コマ目の画面1番（意図した模様X、別速度B）です。11番でも2コマ目に速度が確定します。

### ほかの作例

| 設計 | 元の候補 | 1か所変更した結果 |
|---|---|---|
| 12マスの交互模様、窓は1〜2番、意図+3 | −3、−1、+1、+3 | 10番または11番にX。候補+3、2コマ目で確定 |
| 6マスを毎コマ半回転、異なる6文字、窓は5・6・1・2番 | −3、+3 | 半回転の到着位置は左右どちらも同じ。マークしても識別不能 |
| 8マスの無地で意図0、窓は3番だけ | −3〜+3（7件） | 3番にX。2コマ目から静止だけが残る |

### 使い方・読み方

1. 外周模様（A〜F、3〜24マス）、意図した速度、探索幅、2〜12コマ、窓の開始・幅を設定します。1番は12時。窓は時計回りに続き、12時をまたげます。
2. 速度は「マス／コマ」。正は時計回り、負は反時計回り、0は静止。初期の位置はすべての候補で同じです。探索幅Bなら−Bから+Bまで、0を含む整数のみを調べます（1≦B≦マス数）。
3. 「見分けられるか調べる」を押し、目印・照合速度を切り替えます。「候補」は窓の全文字が全コマで一致する速度。「確定」は候補が初めて1つになるコマ（1コマ目を含む）です。入力を変えると古い結果は隠れます。
4. Xを各位置に1回ずつ置き、①意図と異なる向きの候補数（静止も別の向き）、②全候補数、③確定までのコマ数の順で少ない案を優先します。未確定は最も遅い評価です。同点はすべて表示し、元より良ければ最小番号を提案します。Xは1マスを置き換え、輪と一緒に回ります。
5. 「見えた模様を文字で読む」で、画面上の並びを色に頼らず確認できます。SVGは現在の目印・比較速度のコマ見本。設計JSONは元の入力、分析JSONは元の候補と全位置の評価です。ブラウザーのファイル読込機能はありません。保存した設計をそのまま再実行するにはCLIを使います。

### CLI・再検証

Node.js 18以降。外部依存やビルドは不要です。ZIPを展開したディレクトリで：

~~~sh
node cli.cjs examples/marquee.json
node cli.cjs --sheet examples/marquee.json > comparison.svg
node cli.cjs < examples/still.json
npm test
~~~

CLIのSVGは推奨案（改善なしなら元の模様）を使用し、**元の設計**で一致した最初の異方向候補、なければ最初の別速度を比較します。候補が意図だけなら片方のみです。JSON出力の仕様・検証範囲は 検証メモ（配布ZIP内: `docs/VERIFICATION.md`） を参照。表示は日本語、以下に英語解説があります。

---

## English

SpokeCue helps an animator answer a concrete question: “Could the same sampled frames show this ring turning the other way? Could changing one painted slot make the intended movement distinguishable?” It compares the exact visible symbols in a fixed window, enumerates alternative constant integer speeds, tries one distinctive marker at every ring position, and names the first frame and screen slot that disprove an alternative.

**Start:** extract the whole archive and open `index.html`. No account, server, build step, or installation is needed for the static app. The interface is Japanese. “試す目印 X” selects a marker; “元の模様” means no marker; “照合する別速度” selects a comparison speed. Try the preloaded 12-slot example: without a marker, −3, −1, +1, and +3 are compatible. Mark slot 10 or 11 and only +3 remains by frame 2. Select the half-turn example to see a genuine tie that no marker can break.

**Inputs:** `pattern` is 3–24 uppercase A–F symbols. Clockwise slot 1 is at the top. `bound` is 1 to ring length, `step` is in [−bound, +bound] slots per frame, `frames` is 2–12. `windowStart` and `windowSize` are each 1 to ring length. The window wraps clockwise. The marker replaces a symbol with X. See `examples/*.json` (design files, excluding `*-report.json`) and run the commands above with Node.js 18+.

**What the output means:** `before` contains the original observations and all compatible speeds in the specified range; `wrong` is the subset with a different sign class (negative / zero / positive). `uniqueAt` counts frames from 1, or is null if ambiguity persists. Markers rank lexicographically by wrong-direction count, total candidates, then earliest uniqueness. Ties stay visible; a recommendation is made only when it strictly improves on the baseline. The SVG reflects the selected comparison in the UI; the JSON report covers the full design and all marker positions. The CLI sheet compares the recommended design with a speed that was originally ambiguous, if one exists.

**Boundaries:** This is an exact discrete model, not a perceptual prediction, video analyzer, motion-blur simulator, or real-time animation player. Speed outside the bound, unknown initial phase, fractional moves, occlusion changes, and perspective are outside the model. A unique answer within the model does not mean a viewer will experience that direction.

**Context:** [MIT OpenCourseWare: sampling and the wagon wheel, chapter 3](https://ocw.mit.edu/courses/mas-632-conversational-computer-systems-fall-2008/16f57fe3a32652eeaed69cda9ebad738_shmandt_txt_ch3.pdf#page=5) illustrates why rotating spokes can look different at discrete sample times. [Blender Grease Pencil onion skinning](https://docs.blender.org/manual/en/4.5/grease_pencil/properties/onion_skinning.html) overlays neighboring keyframes for visual judgment. SpokeCue addresses a narrower task: exhaustively compare a small symbolic model and test concrete marker placements. These references establish context, not market uniqueness or demand.

**Portfolio walkthrough:** Take the baseline alias in the marquee example, place one marker, identify its first distinguishing frame, then show a design where the same intervention cannot help. This demonstrates both the useful outcome and the limits of the method. Verification and scope（配布ZIP内: `docs/VERIFICATION.md`） · [MIT license](LICENSE).
