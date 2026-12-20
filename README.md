# Piano Spiral — Guitar ↔ Sound Wavelength Spiral

**[Live demo](https://bertrandbke.github.io/piano-spiral/)**

Interactive web application (single `index.html` file) that connects guitar notes to **sound wavelengths**.

- **Range:** C1 (65.41 Hz) → C6 (2093 Hz), 61 notes.
- **Idea:** one octave = wavelength ×2. The 2D spiral / 3D cone places each note at a distance proportional to λ = 344/f.
- **Views:** Piano / Iso keyboard and a linear/logarithmic-style frequency scale.
- **Inputs:** mouse/touch, computer keyboard, and Web MIDI (Chrome/Edge).
- **Audio:** 13 real guitar samples (author's personal bank), with transposition for the highest notes; Web Audio synthesis as fallback.

## Usage

Open `index.html` in a browser (Chrome recommended for Web MIDI).

Computer keyboard (Piano mode): `Z X C V B N M , ; : !` = C3–B3, `Q W E R T Y U` = C4–B4, `I 9 O 0 P` = C5–E5. `Caps Lock` lowers by 2 octaves.

## Online

Live demo: https://bertrandbke.github.io/piano-spiral/

## License

Code and concept: to be specified by the author. The audio samples are guitar recordings made by the author (BertrandBKE) — personal/demo use.
