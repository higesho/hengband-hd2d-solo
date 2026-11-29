# 変愚蛮怒HD 単体版（Hengband HD standalone edition）

[日本語](#日本語) | [English](#english)

---

## 日本語

変愚蛮怒（Hengband）の町・荒野・ダンジョンを、ポリゴンの立体で描く画面で遊ぶ派生版です。
[変愚蛮怒HD](https://github.com/higesho/hengband-hd2d)（13 本のゲームを同じ画面で遊べる版）から、
変愚蛮怒と短愚蛮怒の 2 本だけを取り出し、見た目をボクセルからポリゴンへ作り直しました。

作者: Higesho

非公式の派生版です。Hengband の公式リポジトリ [hengband/hengband](https://github.com/hengband/hengband)
とは関係がありませんので、不具合があってもそちらには報告しないでください。

紹介ページ: <https://higesho.github.io/hengband-hd2d-solo/>

### ダウンロード

- Windows（x64）: [HengbandHD-solo-win.zip](https://github.com/higesho/hengband-hd2d-solo/releases/latest/download/HengbandHD-solo-win.zip)
- ソース: [HengbandHD-solo-source.zip](https://github.com/higesho/hengband-hd2d-solo/releases/latest/download/HengbandHD-solo-source.zip)

### 遊び方

zip を展開して `HengbandHd2d.exe` を起動してください。最初のメニューで変愚蛮怒か短愚蛮怒を選びます。

- 64 ビットの Windows と、OpenGL 4.6 が使えるグラフィックス（目安は GeForce GTX 1080 Ti 相当以上）
- Microsoft Visual C++ 再頒布可能パッケージ（x64）。入っていないと、ウィンドウが出る前に終了します
- ゲーム本体（コア）の exe は `cores\` の中にあります。画面側から起動される作りなので、単体では起動しません
- 画質は機能メニューで高・中・低の 3 段から選べます

### 入っているゲーム

| ゲーム | 説明 |
| --- | --- |
| 変愚蛮怒 | Hengband 3.0.2.7-Beta です |
| 短愚蛮怒 | 変愚蛮怒の短編版です。変愚蛮怒 3.0.2.7-Beta のソースに短愚蛮怒の変更を当てて組んでいます |

### 元の Hengband からの変更点

Moria/Angband 使用許諾の条件に従い、変更点を書きます。

- 画面を新しく作り、町・荒野・ダンジョンをポリゴンの立体で描くようにしました（`hd2d/`）。影・昼夜・天候があります
- 画面とコアを別プロセスに分け、パイプで通信するようにしました（`presentation/` `platform/`）
- 外部への通信をなくしました。元の Hengband にはクラッシュ時に開発チームのサーバーへ報告を送る機能がありますが、
  この派生版では無効にしています（`DISABLE_NET`）。詳しくは [LICENSE](LICENSE) の §1.1 をご覧ください
- メッセージの折り返しを、内部の文字コードを UTF-8 にした組み立てでも字の幅で数えるようにしました
- 新しいキャラクターの一部のオプションの初期値を変えました（簡易自動破壊。Windows 版だけ）

### ソースと組み立て

ソースは Releases の `HengbandHD-solo-source.zip` です。原作のソースは含めず、固定した版と、
原作との差分の定義（`tools/core_sources/recipes/hengband.json`）から再構成します。

| 名前 | 取得元 | 固定のコミット |
| --- | --- | --- |
| `hengband` | <https://github.com/hengband/hengband>（変愚蛮怒 3.0.2.7-Beta） | `f6f7fd68fc5ccf585224f5d765bd00485b6bf6e3` |

1. 上のリポジトリを `../roguelike-cores/upstream/hengband/` に clone し、固定のコミットに合わせます
2. `python tools/core_sources/prepare.py` で、改変後のソースを `../roguelike-cores/build-sources/` に再構成します（全ファイルを SHA-256 で検証します）
3. Visual Studio の C++ 開発環境と [vcpkg](https://vcpkg.io/) を用意し、SDL2・SDL2_image・SDL2_ttf・OpenAL Soft を入れます
   （`sdl2-ttf` と `openal-soft` は `tools/vcpkg/triplets` のトリプレットを指定します）
4. `msbuild .\VisualStudio\Hengband.sln -t:HengbandHd2d;HengbandCore;TangbandCore -p:Configuration=Release -p:Platform=x64`

町・荒野・ダンジョンの形と材質（`assets/renewal/`）はソースに含めていません。配布物の `assets\renewal\` を使ってください。
配布物と同じ構成は `python tools/package/build_solo_package.py` で作れます。

### ライセンス

[LICENSE](LICENSE) と [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) をご覧ください。

- 変愚蛮怒・短愚蛮怒、画面、共通コード、アダプターは Moria/Angband 使用許諾です。非営利での配布は可能で、著作権表記と使用許諾文を含める必要があります
- 町・荒野・ダンジョンの材質の画像の一部は [Poly Haven](https://polyhaven.com/) の素材（CC0）を縮めて使っています

### 謝辞

変愚蛮怒と、その元になった ZAngband・Angband・Umoria・Moria、そして短愚蛮怒の作者と貢献者の皆さんに感謝します。

---

## English

An unofficial derivative of Hengband that draws towns, the wilderness and dungeons in 3D polygons.
It takes Hengband and Tangband out of [Hengband HD](https://github.com/higesho/hengband-hd2d) (thirteen games on one screen)
and rebuilds the look with polygons instead of voxels.

Author: Higesho

This is not affiliated with the official [hengband/hengband](https://github.com/hengband/hengband) repository.
Please do not report problems there.

Page: <https://higesho.github.io/hengband-hd2d-solo/>

### Download

- Windows (x64): [HengbandHD-solo-win.zip](https://github.com/higesho/hengband-hd2d-solo/releases/latest/download/HengbandHD-solo-win.zip)
- Source: [HengbandHD-solo-source.zip](https://github.com/higesho/hengband-hd2d-solo/releases/latest/download/HengbandHD-solo-source.zip)

### How to play

Extract the zip and run `HengbandHd2d.exe`. Choose Hengband or Tangband on the first menu.

- 64-bit Windows and a graphics device that supports OpenGL 4.6 (a GeForce GTX 1080 Ti class GPU or better is recommended)
- Microsoft Visual C++ Redistributable (x64). Without it, the program exits before a window appears
- The game core executables are in `cores\`. They are started by the screen side and do not run on their own
- The feature menu offers three graphics quality levels (high, medium and low)

### Games

| Game | Notes |
| --- | --- |
| Hengband | Hengband 3.0.2.7-Beta |
| Tangband | A short variant of Hengband, built from the Hengband 3.0.2.7-Beta source with the Tangband changes applied |

### Changes from the original Hengband

As required by the Moria/Angband licence:

- A new screen that draws towns, the wilderness and dungeons in 3D polygons (`hd2d/`), with shadows, day and night, and weather
- The screen and the game core run as separate processes and talk over a pipe (`presentation/` `platform/`)
- No network access. The crash report that the original Hengband sends to the development team is disabled (`DISABLE_NET`). See §1.1 of [LICENSE](LICENSE)
- Message wrapping counts columns by character width in the UTF-8 build
- Some option defaults for new characters are changed (easy auto-destroy, Windows only)

### Source and building

The source is `HengbandHD-solo-source.zip` in Releases. It does not contain the original source. The original is rebuilt
from the pinned upstream commit below and the change definition `tools/core_sources/recipes/hengband.json`.

| Name | Upstream | Pinned commit |
| --- | --- | --- |
| `hengband` | <https://github.com/hengband/hengband> (Hengband 3.0.2.7-Beta) | `f6f7fd68fc5ccf585224f5d765bd00485b6bf6e3` |

1. Clone the repository above into `../roguelike-cores/upstream/hengband/` and check out the pinned commit
2. Run `python tools/core_sources/prepare.py` to rebuild the modified source into `../roguelike-cores/build-sources/` (every file is checked with SHA-256)
3. Install Visual Studio with C++ and [vcpkg](https://vcpkg.io/), then SDL2, SDL2_image, SDL2_ttf and OpenAL Soft
   (use the triplets in `tools/vcpkg/triplets` for `sdl2-ttf` and `openal-soft`)
4. `msbuild .\VisualStudio\Hengband.sln -t:HengbandHd2d;HengbandCore;TangbandCore -p:Configuration=Release -p:Platform=x64`

The meshes and materials for towns, the wilderness and dungeons (`assets/renewal/`) are not in the source. Use `assets\renewal\` from the download.
`python tools/package/build_solo_package.py` builds the same layout as the download.

### Licence

See [LICENSE](LICENSE) and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

- Hengband, Tangband, the screen, the shared code and the adapters are under the Moria/Angband licence. Non-commercial redistribution is allowed with the copyright notice and the licence text
- Some material textures for towns, the wilderness and dungeons are downscaled [Poly Haven](https://polyhaven.com/) assets (CC0)

### Acknowledgements

Thanks to the authors and contributors of Hengband and its ancestors ZAngband, Angband, Umoria and Moria, and of Tangband.
