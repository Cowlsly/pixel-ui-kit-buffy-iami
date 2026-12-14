<!-- cowlsly-labs-animated-banner -->
<p align="center"><img src="https://raw.githubusercontent.com/Cowlsly-Labs/cowlsly-labs-public-repository-template/02a22cec35154fa4c033c3008b0e090cea65b01c/assets/branding/animations/cowlsly-labs-beach-trio.gif" width="540" alt="Cowlsly Labs: Marla, Ussylia and Sascha on the beach" /></p>
<!-- /cowlsly-labs-animated-banner -->

# Pixel UI Kit — Buffy × I-AM-Auth (Panels & Bars)

Pixel-art game UI kit for dialog panels and progress bars, themed from investigation of **buffy.ai** (Freebuff AI assistant energy) and **I-AM-Auth.com** / useiami.com (I Am I Authentications trustless MFA / sovereign cyber UI).

## Style contract
- **Style**: Pixel art — crisp pixel grid, limited retro palette, hard edges, no anti-aliasing, readable at small sizes
- **Outline**: Hard 1–2 px dark outline
- **Palette**: Deep navy frames · cyan corner ornaments · magenta/pink accents (auth) · lime green fills (Buffy/Freebuff)
- **Lighting**: Flat, even, non-directional
- **No text** on any asset (localize in-engine)

## Contents

### panels/ (transparent RGBA PNG, 9-slice friendly)
| File | Role |
|------|------|
| `panel_dialog_large.png` | Large blank dialog / message frame |
| `panel_square.png` | Square blank modal / icon panel |
| `panel_tall.png` | Tall vertical status / side panel |

### bars/ (transparent RGBA PNG)
| File | Role |
|------|------|
| `bar_frame_thin.png` | Empty thin progress bar frame |
| `bar_frame_chunky.png` | Empty thicker HP-style frame |
| `bar_fill_lime.png` | Solid lime fill strip (any %) |
| `bar_fill_magenta.png` | Solid magenta fill strip (auth / AI) |
| `bar_example_lime_filled.png` | Example lime fill inside frame |
| `bar_example_magenta_filled.png` | Example partial magenta fill inside frame |

### sheet/
| File | Role |
|------|------|
| `kit_sheet_hero.jpg` | Combined polished kit presentation sheet |

### source-raw/
Generation sources kept for reference / re-edits.

## Engine notes
- Panels: uniform edges + corner ornaments → 9-slice safe.
- Bars: use **frame + fill** separately; scale fill width for progress %.
- Recommended display: panels 256–512 px, bars 128–256 px wide.
- All sprites are background-removed transparent cutouts.

## License / usage
Generated with Grok Imagine for Cowlsly. Free to use in your games/apps; keep attribution optional but appreciated.

## Origin brief
Kit contents: Panels and bars. Items investigated: buffy.ai + I-AM-Auth.com.
