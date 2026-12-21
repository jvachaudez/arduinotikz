# arduinotikz

**Draw Arduino projects in LaTeX — boards, breadboards, components and wires — with TikZ.**

`arduinotikz` is a LaTeX package that draws realistic, top-view wiring diagrams of Arduino projects (in the spirit of Fritzing) directly inside your documents. Every board pin and every breadboard hole is a named TikZ coordinate, so you place a component by naming the holes its legs go into, and you draw a wire by naming its two ends.

![Blinking LED with an Arduino Uno](images/blink.png)

```latex
\begin{tikzpicture}
  \arduinoUNO{ard}
  \breadboard[at={(8.9,0.3)}]{bb}
  \resistor[ohms=220]{bb-b8}{bb-b12}
  \led[color=red]{bb-e12}{bb-e13}
  \wire[orange][up=1.2cm]{ard-D13}{bb-a8}
  \wire[black][up=0.7cm]{ard-GND}{bb-tn2}
  \wire[black]{bb-a13}{bb-tn13}
\end{tikzpicture}
```

## Features

- **Three Arduino boards**: Uno R3, Mega 2560 and Nano, drawn at real scale.
- **Breadboards** of any length (half-size by default, full-size with `columns=63`).
- **About 30 components**: LEDs, resistors with **automatic colour bands**, push buttons, potentiometers, capacitors, diodes, sensors, displays, motors, NeoPixels…
- **Wires** with automatic routing (`hv`, `vh`, `up`, `down`, `bend left`, …) or any free TikZ path.
- **Rotation, scaling and custom PCB colours** for every board. Components follow the orientation of their legs.
- **`align` option** that places a board so that a given pin lands exactly on a given hole, so you can plug a Nano into a breadboard with one line.
- **Real 2.54 mm (0.1 in) pitch** everywhere, so pins and holes always line up.
- Works with pdfLaTeX, LuaLaTeX and XeLaTeX.

## Boards

![Arduino Uno, Mega and Nano](images/boards.png)

| Command | Board | Example pins |
|---|---|---|
| `\arduinoUNO[opts]{name}` | Arduino Uno R3 | `name-D13`, `name-A0`, `name-5V`, `name-GND` |
| `\arduinoMEGA[opts]{name}` | Arduino Mega 2560 | `name-D0` … `name-D53`, `name-A0` … `name-A15` |
| `\arduinoNANO[opts]{name}` | Arduino Nano | `name-D0` … `name-D13`, `name-A0` … `name-A7` |
| `\breadboard[opts]{name}` | Solderless breadboard | holes `name-a1` … `name-j30`, rails `name-tp1`, `name-tn1`, `name-bp1`, `name-bn1` |

Options shared by all boards:

| Option | Description |
|---|---|
| `at={(x,y)}` | Position of the centre of the board |
| `rotate=<angle>` | Rotation in degrees (labels and pins follow) |
| `scale=<factor>` | Scale of the board |
| `labels=true\|false` | Show or hide the printed pin names |
| `board color=<colour>` | PCB colour (Uno, Mega, Nano) |
| `align={<pin>}{<coordinate>}` | Puts the given pin exactly on the given coordinate |
| `columns=<n>` | Number of columns (breadboard only) |

## Components

Every component uses the same syntax:

```latex
\component[options]{first leg}{last leg}
```

The component is oriented along the line from the first to the last leg, and the legs in between are spread evenly. Common options: `name=` (each leg becomes a coordinate such as `us-TRIG`), `label=`, `lift=`, `color=` and `flip`.

![Components on a breadboard](images/components.png)

| Category | Commands |
|---|---|
| Basic | `\led`, `\resistor`, `\pushbutton`, `\potentiometer` |
| Passive (2 legs) | `\capacitor`, `\ecapacitor`, `\diode`, `\photoresistor`, `\thermistor`, `\buzzer` |
| Inputs and sensors | `\rgbled`, `\tempsensor` (TMP36/LM35), `\transistor`, `\slideswitch`, `\ultrasonic` (HC-SR04), `\pir` (HC-SR501), `\dht` (DHT11/DHT22) |
| Outputs and displays | `\sevenseg`, `\lcd` (16×2), `\servo` (SG90), `\dcmotor`, `\relaymodule`, `\neopixel`, `\neopixelring`, `\trafficlight` |

![Modules and displays](images/modules.png)

A few examples of component options:

```latex
\resistor[ohms=4.7e3]{bb-c9}{bb-c13}                 % yellow, violet, red, gold
\sevenseg[digit=7]{bb-h22}{bb-h26}
\lcd[line1={Temp: 23.5 C}, line2={Hum: 48}]{0,0}{3.81,0}
\servo[angle=45]{bb-a24}{bb-a26}
\neopixelring[count=12, colors={red,green,off,blue}]{0,0}{0.508,0}
\trafficlight[lit={R,Y}]{bb-a10}{bb-a13}
```

## Wires

```latex
\wire[<colour>][<route>]{<from>}{<to>}
```

- `<colour>`: any `xcolor` expression (`red`, `green!60!black`, …)
- `<route>`: `hv`, `vh`, `up=1cm`, `down=1cm`, `bend left=30`, or any TikZ `to` option

For free-form routes, use the `wire` TikZ style:

```latex
\path[wire=red] (ard-5V) -- ++(0,-0.6) -| (bb-tp1);
```

## More examples

**Ultrasonic radar with a servo (Arduino Uno)**

![Ultrasonic radar](images/radar.png)

**Arduino Nano plugged into a breadboard**

![Arduino Nano on a breadboard](images/nano.png)

```latex
\breadboard{bb}
\arduinoNANO[align={D12}{bb-d3}]{nano}   % pin D12 on hole d3, D13 lands on h3
```

The full source of these examples is in [`doc/arduinotikz-doc.tex`](doc/arduinotikz-doc.tex) and [`examples/`](examples/).

## Installation

1. Download `arduinotikz.sty`.
2. Put it either:
   - in the same folder as your `.tex` file, or
   - in your local texmf tree, e.g. `~/texmf/tex/latex/arduinotikz/` (Linux/macOS) or the folder given by `kpsewhich -var-value TEXMFHOME` (then run `texhash` if needed).
3. Load it in your preamble:

```latex
\usepackage[T1]{fontenc}
\usepackage{lmodern}       % recommended: scalable fonts for the small pin labels
\usepackage{arduinotikz}   % loads tikz, xparse and the calc library
```

**Requirements:** a recent TeX distribution (TeX Live or MiKTeX) with `tikz`, `xparse` and `xfp` (all included in standard installations).

**Overleaf:** upload `arduinotikz.sty` to your project and load it as above.

## Documentation

The full reference manual, with every command, option and pin name and many examples, is in [`doc/arduinotikz-doc.pdf`](doc/arduinotikz-doc.pdf).

## Repository layout

```
arduinotikz/
├── arduinotikz.sty            the package
├── doc/
│   ├── arduinotikz-doc.tex    reference manual (English)
│   └── arduinotikz-doc.pdf
├── examples/
│   └── exemple-arduinotikz.tex
├── images/                    pictures used in this README
└── README.md
```

## Tips

- All lengths in component options (`lift`, `spacing`, `size`) are in **inches**: `lift=0.1` means one hole pitch.
- To scale a whole picture and its labels, use
  `\begin{tikzpicture}[scale=0.8, every node/.append style={transform shape}]`.
- Breadboard rails have no hole at columns that are multiples of 6, as on a real breadboard.
- Put the LCD text in braces when it contains a comma: `line2={Temp, 22 C}`.

## Contributing

Bug reports, new boards (ESP32, Raspberry Pi Pico, …) and new components are welcome. Please open an issue or a pull request, and include a minimal `.tex` example.

## License

This package is distributed under the [LaTeX Project Public License, version 1.3c](https://www.latex-project.org/lppl/lppl-1-3c/) or later.

Arduino is a trademark of Arduino SA. This project is not affiliated with or endorsed by Arduino.
