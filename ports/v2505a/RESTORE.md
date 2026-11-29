# V2505A restore notes

This branch restores the **old iQOO 15 (V2505A) port** from
`v2.5-en.14` for analysis. It is not merged into `main` and does not claim
support for any current firmware.

## Source

```text
tag      v2.5-en.14
commit   c6603cd
files    ports/v2505a, exploit/src/t61269_plant.c
```

The old port was removed in `eb878dc feat: remove vivo/iQOO support` and
`f2ccb0a feat: align with upstream 2.5.1`. The source and tag remain.

## Old exact kernels

```text
6.12.23-android16-5-g41f4cb1fa7c7-abogki465038634-4k
6.12.58-android16-6-g0a092cc0037a-abogki521987229-4k
6.12.58-android16-6-gdd6fd5c98918-abogki543627742-4k
6.12.58-android16-6-g690108013dcc-abogki576129896-4k
```

The current tester kernel is:

```text
6.12.58-android16-6-gdf8d34cadbf7-abogki584560711-4k
```

It matches none of the old profiles. Do not reuse the old constants.

## Analysis tools

Verified on Python 3.12 with a temporary venv and:

```bash
pip install capstone zstandard payload_dumper pyelftools
```

Working commands:

```bash
python ports/v2505a/tools/unpack_bootimg.py --help
python ports/v2505a/tools/payload_info.py --help
python ports/v2505a/tools/btf_inspect.py --help
python ports/v2505a/tools/kernel_analyze.py --help
python ports/v2505a/tools/zstd_unwrap.py --help
```

`recover.py` takes the raw kernel image as its only argument:

```bash
python ports/v2505a/recover.py kernel.bin
```

## Blocker

A matching `boot.img` / `boot_a` / `boot_b` for the tester's exact build is
still required. Without it, no new offsets or test build can be produced.

Do not flash the device. A root-only boot partition dump or the exact full OTA
is enough.
