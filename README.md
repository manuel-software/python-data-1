# python-data-1

Arrays: numpy arrays from lists, BMI, slicing, and image processing by hand: crop, greyscale, transpose and colour filters.

Part 1 of five small Python modules. Docs for all five, with every recorded output and plot, and a browser runner for the pure-Python exercises: https://mlrcbsousa.github.io/python-data-0/

## Run

```sh
pip install -r requirements.txt   # numpy, pillow, matplotlib
(cd ex00 && python tester.py)
python tests/golden_run.py        # every case below, compared with tests/out/
python tests/golden_run.py --update  # record new outputs
flake8 .
```

Python 3.10 (`.python-version`); CI runs the cases and flake8 on every push.

## Cases

| Exercise | Command | What it shows |
| --- | --- | --- |
| `ex00` | `python tester.py` | BMI from two lists with numpy, a limit, and every kind of bad input |
| `ex01` | `python tester.py` | slicing a 2D list with numpy, shapes before and after, and bad input |
| `ex02` | `python tester.py` | an image loaded into an RGB array, and a missing file |
| `ex03` | `python zoom.py` | a 400×400 grey crop of the image, shown on its axes |
| `ex04` | `python rotate.py` | the crop transposed by hand, without numpy's transpose |
| `ex05` | `python tester.py` | invert, red, green, blue and grey filters with array operations only |

Outputs are in `tests/out/`; plots that `plt.show()` would open are saved to `tests/out/figures/`.

Personal learning project.

## AI usage

An AI assistant helped write the docs, the test runner and recorded cases, and the browser runner; the exercise code is my own.
