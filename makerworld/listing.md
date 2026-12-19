# MakerWorld listing

Everything needed to publish the model on MakerWorld. MakerWorld wants photos of a real print for the cover and for each print profile: add them before publishing.

| MakerWorld field | Content |
|---|---|
| Upload type | Original |
| Name | Polynesian Paper Towel Holder: carved Tahitian walls, 10 poles |
| Category | Household (kitchen) |
| Tags | paper towel holder, kitchen roll, kitchen, Polynesian, Tahiti, honu, sea turtle, tiare, hibiscus, PETG, no supports |
| Cover | photos of the printed holder, then `../img/hero-spine.jpg`, `../img/back-spine.jpg`, `../img/hero-tall.jpg`, `../img/back-tall.jpg`, `../img/walls-spine.jpg`, `../img/walls-tall.jpg`, `../img/poles.jpg`, `../img/parts.jpg` |
| Print profile | `Polynesian-Paper-Towel-Holder_H2C_PETG.3mf` (built from `../parts/`, not in the repository): 4 plates, see below. It holds the model and the settings but no G-code: MakerWorld slices it in the cloud, and someone with another printer can switch the printer in Bambu Studio and keep every object |
| Raw model files | every file in `../parts/` (14 bases, 10 poles, the disc, 2 core brakes) |
| Bill of materials | 6 self-adhesive rubber bumpers, 12.7 mm (1/2 in) across, up to 3 mm thick. Optional: a bag of dry sand (about 0.5 kg) or steel shot |
| Licence | CC BY-NC-SA 4.0 |

All 14 bases in one profile would pass MakerWorld's file size limit, so the profile has the featured combination and the other patterns go in as raw model files: each opens in Bambu Studio and slices with the settings below.

## Print profile plates

Sliced for the H2C with Bambu's own presets (Generic PETG, 0.20 mm Standard), filament colour Bone white, 240 °C, 4 walls, 15 % gyroid:

1. Base: spine wall, Tattoo honu and aute. 0.20 mm, 207 g, 11 h 27.
2. Pole: shark teeth spiral. 0.12 mm, 5 mm brim, 55 g, 7 h 58.
3. Disc. 0.20 mm, 21 g, 43 min.
4. Core brakes, firm and light (optional). 0.16 mm, 3 mm brim.

Weights and times above are from slicing the same parts with the same settings. Before uploading, open the profile in Bambu Studio, check the plates and save it once (Ctrl+S), without slicing: a project saved after slicing still keeps its objects, but an exported sliced plate file (G-code only) would not, and MakerWorld refuses those.

## Description

I designed this vertical paper towel holder with carved Tahitian patterns: sea turtles (honu), tiare flowers, hibiscus and tattoo motifs. Choose a wall and a pole in 3D, with the weight and print time of each part: https://mayerwin.github.io/polynesian-paper-towel-holder/

**What you print**

- **Base**: the wall, a floor with ballast bays, and a threaded stud for the pole. Two wall shapes: the **spine**, low at the front and rising round the back to 280 mm, or the **tall wall**, high all round the back. Seven patterns each: Tattoo honu and aute, Tattoo honu and tiare, Tatau, Honu and aute, Honu and tiare, Honu pa'oti and Honu family.
- **Disc**: a thin plate with 30 rays that the roll stands on. Two notches in its centre hole sit over two tabs on the base, so it doesn't turn with the roll.
- **Pole**: screws onto the stud and ends in a ball carved with a tiare. Ten patterns: shark teeth spiral, shark teeth rings, turtle shell, twisted flutes, bamboo, drum lashing, spearheads, ocean curls, sennit binding and fish scales.
- **Core brake** (optional): a clip on the pole with sprung fingers that press the inside of the cardboard core, so a sheet tears off with one hand. Firm or light.

**Fits** rolls up to 160 mm across and 280 mm tall, with a core at least 34 mm across (the ball on the pole is 33 mm). The brake is made for 40 mm cores; on 38 mm it presses about a third harder, on 42 mm about half as hard.

**Printing**

- Needs up to 280 mm of build height.
- PETG, no supports, 4 walls, 15 % gyroid.
- Base and disc at 0.20 mm. Pole at 0.12 mm with a 5 mm brim (0.16 mm saves about 2 hours). Core brake at 0.16 mm with a 3 mm brim.
- Bases weigh about 185 to 217 g depending on the pattern, poles 55 to 74 g, the disc 21 g.

**Assembly**

1. Stick the six rubber bumpers into the recesses under the base.
2. Optional: a bag of dry sand or steel shot in the bays, if the holder tips when you tear a sheet. Use it with the core brake.
3. Drop the disc in, rays up, its two notches over the two tabs beside the stud.
4. Screw the pole on.
5. Optional: push the core brake onto the pole just above the lower collar, its pin in the small hole.
6. Lift the roll over the pole (about 560 mm of free height above the counter), or unscrew the pole, stand the roll on the disc and screw the pole back on through the core.

To reach the bays later, unscrew the pole, put a fingertip into one of the two notches in the centre and lift the disc.

**Files**: `base-spine-<pattern>`, `base-tall-<pattern>`, `pole-<pattern>`, `disc`, `brake-firm`, `brake-light`, all 3MF in print orientation. Source and print files: https://github.com/mayerwin/polynesian-paper-towel-holder
