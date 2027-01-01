# pidrum-sounds

ラズパイで動く電子ドラムの音源「PiDrum」で使う楽器、161個です。公開されているドラムの録音をもとに作りました（合計 3.00 GB）。

161 drum instruments for PiDrum, a drum module that runs on a Raspberry Pi. They are built from openly licensed recordings.

## 中身 / Contents

- `sounds/*.flac`: 1ファイルが楽器1つです。44.1kHz・16bit・ステレオの標準の FLAC で、弱い音から強い音までが1本の長い録音に並んでいます。
- FLAC の APPLICATION ブロック（ID `PDI1`）に、どこからどこまでが何の音かを書いた見出しが入っています。PiDrum の `pidrum --unpack 元.flac 先.pdi` でほどくと、音源が読む `.pdi` に、1ビットも変わらずに戻ります。
- [SOUNDS.md](SOUNDS.md): 全部の名前、元の録音、ライセンスの一覧です。

Each file is one instrument: a standard 44.1 kHz / 16-bit / stereo FLAC that holds every stroke from soft to loud in one stream. The index of the strokes is stored in an APPLICATION block (ID `PDI1`). See [SOUNDS.md](SOUNDS.md) for the name, source and license of every file.

## ライセンス / License

ファイルごとに違います。[SOUNDS.md](SOUNDS.md) と、各ファイルの `LICENSE` タグを見てください。使うときは、元の録音の作者を必ず書いてください（CC0 とパブリックドメインを除く）。

The license differs from file to file. See [SOUNDS.md](SOUNDS.md) or the `LICENSE` tag inside each file, and credit the original recordings where the license asks for it.

| 元の録音 / Source | 作者 / Author | ライセンス / License |
| --- | --- | --- |
| [CrocellKit](https://drumgizmo.org/wiki/doku.php?id=kits:crocellkit) | Lars Muldjord / DrumGizmo.org（ステレオへの混ぜ: RiffForge） | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [DRSKit](https://github.com/sfzinstruments/DrumGizmo.DRSKit) | DrumGizmo / DRSDrums | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [MuldjordKit](https://github.com/sfzinstruments/DrumGizmo.MuldjordKit) | Lars Muldjord / DrumGizmo | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Naked Drums](https://github.com/sfzinstruments/WilkinsonAudio.NakedDrums) | Wilkinson Audio | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [The Aasimonster](https://drumgizmo.org/wiki/doku.php?id=kits:the_aasimonster) | DrumGizmo.org（ステレオへの混ぜ: RiffForge） | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [The Black Freitag Rock and Metal Kit](https://musical-artifacts.com/artifacts/7379) | The Maledict (Karl Freitag, Joel Taylor, Ian McLean) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Big Rusty Drums](https://github.com/sfzinstruments/karoryfer.big-rusty-drums) | Karoryfer Samples | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [Frankensnare](https://github.com/sfzinstruments/karoryfer.frankensnare) | Karoryfer Samples | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [Gogodze Phu Vol II](https://github.com/sfzinstruments/karoryfer.gogodze-phu-vol-ii) | Karoryfer Samples | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [Swirly Drums](https://github.com/sfzinstruments/karoryfer.swirly-drums) | Karoryfer Samples | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [The Hat With The Phat](https://github.com/sfzinstruments/Karoryfer.TheHatWithThePhat) | Karoryfer Samples | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [Unruly Drums](https://github.com/sfzinstruments/karoryfer.unruly-drums) | Karoryfer Samples | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [VSCO 2 Community Edition](https://github.com/sgossner/VSCO-2-CE) | Versilian Studios | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [Virtuosity Drums](https://github.com/sfzinstruments/virtuosity_drums) | Versilian Studios | [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [SM Drums](https://github.com/sfzinstruments/SMDrums) | Scott McLean, Tod Stillwell, Suleiman Ali | パブリックドメイン / Public domain |
| [Tchimera Drum Kit](https://github.com/michaelwillis/tchimera-drum-kit) | Vincent "Tchackpoum" Sermone | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |

DRSKit、MuldjordKit、CrocellKit、The Aasimonster: Drum samples provided by DrumGizmo.org

**変えた所 / Changes made:** マイクの混ぜ方、音量、余韻を変え、録音にない強さの音を計算で補いました。
Microphones were mixed, levels and decays were changed, and the steps between recorded strengths were filled in by calculation.

楽器の名前は、録音に使われた実物の説明です。各メーカーとは関係ありません。
Instrument names describe the drums and cymbals that were recorded. This project is not affiliated with their makers.
