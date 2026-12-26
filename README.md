# swalign-blood: a port of the Python library swalign in Blood

swalign-blood is an independent port of part of the Python library [swalign](https://github.com/mbreese/swalign) 0.3.7 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: alignment of DNA and protein sequences. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/science.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`LocalAlignment.align` (local, global and full query, with gap runs, decay and wildcards), `NucleotideScoringMatrix`, `ScoringMatrix` and the numbers and cigar texts of an `Alignment`

**Limits:** ASCII letters only. No `dump`, `match` or `verbose` output, no FASTA reader and no scoring classes of your own. A whole score is an int, also where the original gives a float. Scores may differ in the last digits (1e-12).

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/swalign-blood.git
cd swalign-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("swalign")
```

## Tests

4 tests in Blood, and 341 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Find a read of 158 letters in 300 | 60.5 | 0.54 | 112 times faster |
| Align 5 letters with 8 | 0.0498 | 0.0118 | 4.2 times faster |
| The same with a new scoring matrix | 0.0898 | 0.0919 | about the same |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can swalign-blood replace the Python library swalign?

Only for the part it covers: `LocalAlignment.align` (local, global and full query, with gap runs, decay and wildcards), `NucleotideScoringMatrix`, `ScoringMatrix` and the numbers and cigar texts of an `Alignment`. ASCII letters only. No `dump`, `match` or `verbose` output, no FASTA reader and no scoring classes of your own. A whole score is an int, also where the original gives a float. Scores may differ in the last digits (1e-12). For input it does not cover it stops with an error. You build it yourself, and importing swalign still loads the original.

### Is swalign-blood faster than swalign?

In the main task (Find a read of 158 letters in 300) this project measured 60.5 ms for the original and 0.54 ms for the Blood version, which is 112 times faster. No measured task was slower.

### Does swalign-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under BSD-3-Clause, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
