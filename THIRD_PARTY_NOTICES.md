# Third-party notices / 第三方说明

## Original work

The game code, interface, story text and all character/scene illustrations in
《团子的一天 / Tuantuan's Day》were created for this project and are released
under the MIT License in [LICENSE](LICENSE).

## Fonts

The single HTML file embeds the following subsetted WOFF2 fonts so that the game
works offline. Each font remains under the SIL Open Font License 1.1; the full
license texts are included in `game/licenses/`.

| Font | Project / copyright | License | License file in package |
|---|---|---|---|
| ZCOOL KuaiLe | Copyright 2018 The ZCOOL KuaiLe Project Authors | SIL OFL 1.1 | `game/licenses/ZCOOLKuaiLe-OFL.txt` |
| Noto Sans SC | Copyright 2014–2021 Adobe, with Reserved Font Name “Source” | SIL OFL 1.1 | `game/licenses/NotoSansSC-OFL.txt` |
| Fredoka | Copyright 2016 The Fredoka Project Authors | SIL OFL 1.1 | `game/licenses/Fredoka-OFL.txt` |

Only the glyph subsets needed by the interface, prompts and credits are embedded.

## Voice

The 29 spoken Mandarin prompts were generated locally with the Microsoft Huihui
Desktop voice through Windows SAPI, resampled to 16 kHz mono PCM, then encoded
to 32 kbps MP3 for embedding in the standalone HTML. The MP3 encoding used
@breezystack/lamejs 1.2.7 (LGPL-3.0) as a build-time tool only; no encoder code
is included in the package. No third-party recording or music is included. Use
of Microsoft voice output remains subject to any applicable Microsoft terms; no
Microsoft code is bundled.

## Code and art

No third-party JavaScript framework, runtime, analytics, external font service,
image hosting or audio hosting is used. The original character, icons and scenes
are drawn inline as SVG; the single HTML file makes no network requests while
playing.

## Educational note

The six activities introduce everyday self-care and safety habits for young
children and are not a substitute for adult supervision or medical advice.
