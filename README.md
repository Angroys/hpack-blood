# hpack-blood: a port of the Python library hpack in Blood

hpack-blood is an independent port of part of the Python library [hpack](https://github.com/python-hyper/hpack) 4.2.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: compression of HTTP/2 headers. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/encoding.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`Encoder`, `Decoder` with their size limits, `HeaderTuple`, `NeverIndexedHeaderTuple`, `decode_huffman`, and `huffman_encode` for the encoder of the Huffman code

**Limits:** After an error a `Decoder` refuses further blocks, because HTTP/2 closes the connection there. The table cannot be read or changed directly, and `Encoder.add` is missing. Tables up to 1 GB.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/hpack-blood.git
cd hpack-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("hpack")
```

## Tests

4 tests in Blood, and 1511 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Encode the first request, 10 headers | 0.0795 | 0.0141 | 5.6 times faster |
| Decode it | 0.0898 | 0.0143 | 6.3 times faster |
| Encode the same request again | 0.0205 | 0.0123 | 1.7 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can hpack-blood replace the Python library hpack?

Only for the part it covers: `Encoder`, `Decoder` with their size limits, `HeaderTuple`, `NeverIndexedHeaderTuple`, `decode_huffman`, and `huffman_encode` for the encoder of the Huffman code. After an error a `Decoder` refuses further blocks, because HTTP/2 closes the connection there. The table cannot be read or changed directly, and `Encoder.add` is missing. Tables up to 1 GB. For input it does not cover it stops with an error. You build it yourself, and importing hpack still loads the original.

### Is hpack-blood faster than hpack?

In the main task (Encode the first request, 10 headers) this project measured 0.0795 ms for the original and 0.0141 ms for the Blood version, which is 5.6 times faster. No measured task was slower.

### Does hpack-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
