The speed of 2.1.0 against the releases 1.2.0 and 2.0.0, and of its lookup tables against its calculation with the classes of the JDK: JMH on JDK 8, 21 and 25, the median of 5 rounds per point (see [How it was measured](#how-it-was-measured)). The score of every round, the logs and the code of the benchmarks are in the notes of [#120](https://github.com/sftwnd/crayfish-common-crc/issues/120).

## Summary

- **2.1.0 calculates CRC-8, CRC-16, CRC-32 and CRC-32C 1.14–1.73 times as fast as 2.0.0**, mostly 1.2–1.4 times, on every JDK and length; on JDK 8 CRC-16, CRC-32 and CRC-32C of 4 KB only 1.06–1.11 times, within the noise.
- **CRC-64 keeps the speed of 2.0.0**: its calculation did not change, and CRC-64/ECMA-182 and CRC-64/XZ stay within 10%, except CRC-64/ECMA-182 of 256 bytes and 1 KB on JDK 21 (1.12–1.14 times as fast).
- **2.0.0 had about the speed of 1.2.0**: mostly within 10%, with the direction changing between the rounds; at 16 bytes 2.0.0 takes up to 1.19 times as long on JDK 8 and 21 (2–5 ns per call), at 64 bytes on JDK 8 it calculates CRC-8 and CRC-64/ECMA-182 1.18–1.21 times as fast. So 2.1.0 is 1.04–1.67 times as fast as 1.2.0 up to 32 bits and within 10% of it for CRC-64, except 16 bytes on JDK 8 (CRC-64/ECMA-182 27.3 → 34.9 ns, CRC-64/XZ 26.6 → 30.0 ns).
- **With the classes of the JDK** (`CrcModel.of(name, true)`) CRC-32C is 2.1–2.2 times as fast as with the lookup tables of 2.1.0 at 16 bytes, 5.3–6.4 times at 64 bytes, 9.9–11.4 times from 256 bytes to 1 KB and 11.6–15.8 times from 4 KB on (JDK 21 and 25), and CRC-32 2.4–2.7 times at 64 bytes (JDK 21 and 25), 2.8–6.0 times at 256 bytes, 7.4–10.5 times at 1 KB and 12–17 times from 4 KB on. The library adds 0.5–3 ns per call to `CRC32C` up to 1 KB, nothing from 4 KB on.
- **`CRC32` takes up to 2.7 times as long when the data does not start at an address divisible by 16** (64 bytes to 1 KB; about 15% at 4 KB, nothing at 1 MB). The JVM chooses the address. `CRC32C` does not depend on it.

## 2.1.0 against 1.2.0 and 2.0.0

1.2.0 and 2.0.0 calculate 8 bytes per step with 8 tables `long[256]` and the register of a `long`, from 24 bytes on. 2.1.0 calculates a CRC up to 32 bits wide with the register of an `int` and one table `int[2048]`, 8 bytes per step from 8 bytes on ([#108](https://github.com/sftwnd/crayfish-common-crc/issues/108)), and a wider CRC as before.

![The speed-up of 2.1.0 over 2.0.0 and 1.2.0 per CRC and JDK](images/2.1.0-versions.png)

A ratio is the median time of the older release over that of the newer one (above 1: the newer one is faster). The bar is the geometric mean of the ratios of the six lengths, 16 B to 1 MB; the line and the tables give the lowest and the highest of them.

2.0.0 → 2.1.0:

| CRC | JDK 8 | JDK 21 | JDK 25 |
|---|---|---|---|
| CRC-8/SMBUS | ×1.14–1.35 | ×1.25–1.29 | ×1.24–1.40 |
| CRC-16/ARC | ×1.06–1.39 | ×1.15–1.46 | ×1.28–1.52 |
| CRC-32/ISO-HDLC | ×1.11–1.39 | ×1.14–1.60 | ×1.31–1.66 |
| CRC-32/ISCSI | ×1.08–1.34 | ×1.20–1.46 | ×1.29–1.73 |
| CRC-64/ECMA-182 | ×0.91–0.94 | ×1.01–1.14 | ×0.96–1.10 |
| CRC-64/XZ | ×0.94–1.04 | ×0.98–1.10 | ×0.99–1.10 |

1.2.0 → 2.1.0:

| CRC | JDK 8 | JDK 21 | JDK 25 |
|---|---|---|---|
| CRC-8/SMBUS | ×1.19–1.41 | ×1.22–1.31 | ×1.19–1.39 |
| CRC-16/ARC | ×1.07–1.30 | ×1.21–1.39 | ×1.24–1.41 |
| CRC-32/ISO-HDLC | ×1.07–1.28 | ×1.19–1.43 | ×1.24–1.63 |
| CRC-32/ISCSI | ×1.04–1.31 | ×1.20–1.38 | ×1.23–1.67 |
| CRC-64/ECMA-182 | ×0.78–1.07 | ×1.00–1.10 | ×0.96–1.09 |
| CRC-64/XZ | ×0.89–1.09 | ×0.96–1.05 | ×0.96–1.05 |

1.2.0 → 2.0.0:

| CRC | JDK 8 | JDK 21 | JDK 25 |
|---|---|---|---|
| CRC-8/SMBUS | ×0.97–1.21 | ×0.96–1.03 | ×0.94–1.00 |
| CRC-16/ARC | ×0.90–1.03 | ×0.87–1.05 | ×0.92–0.99 |
| CRC-32/ISO-HDLC | ×0.85–0.99 | ×0.87–1.06 | ×0.93–0.99 |
| CRC-32/ISCSI | ×0.84–1.02 | ×0.86–1.03 | ×0.89–1.00 |
| CRC-64/ECMA-182 | ×0.85–1.18 | ×0.93–0.99 | ×0.90–1.05 |
| CRC-64/XZ | ×0.93–1.08 | ×0.87–1.04 | ×0.91–1.02 |

## The classes of the JDK

2.1.0 can calculate CRC-32 with `java.util.zip.CRC32` and, on Java 9+, CRC-32C with `java.util.zip.CRC32C` (see [CRC-32 and CRC-32C of the JDK](https://github.com/sftwnd/crayfish-common-crc/blob/develop/README.md#crc-32-and-crc-32c-of-the-jdk) in the README). The JDK way of 2.1.0 (*2.1.0 JDK* in the tables) is `CrcModel.of(name, true).value(data)`: the class of the JDK for CRC-32 from 64 bytes (128 on Java 8) and for CRC-32C from 8 bytes, the lookup tables for shorter data. The class of the JDK itself (*JDK class*) is `reset()`, `update(data, 0, data.length)` and `getValue()`.

![CRC-32 and CRC-32C: the lookup tables of 2.1.0, its JDK way and the class of the JDK](images/2.1.0-jdk.png)

The median time of the lookup tables of 2.1.0 over that of its JDK way ("~": the rounds do not agree on which one is faster):

| Model | JDK | 16 B | 64 B | 256 B | 1 KB | 4 KB | 1 MB |
|---|---|---|---|---|---|---|---|
| CRC-32/ISO-HDLC | 8 | ×1.03~ | ×1.01~ | ×2.75 | ×7.41 | ×14.57 | ×16.96 |
| CRC-32/ISO-HDLC | 21 | ×0.83~ | ×2.66 | ×5.87 | ×10.53 | ×13.36 | ×12.01 |
| CRC-32/ISO-HDLC | 25 | ×0.78~ | ×2.38~ | ×6.02 | ×9.13 | ×12.20 | ×12.68 |
| CRC-32/ISCSI | 21 | ×2.13 | ×5.33 | ×9.89 | ×11.37 | ×15.78 | ×15.33 |
| CRC-32/ISCSI | 25 | ×2.21 | ×6.36 | ×11.07 | ×11.15 | ×15.73 | ×11.62 |

Below 64 bytes (128 on Java 8) the JDK way calculates CRC-32 with the lookup tables as well. For CRC-32C the JDK way adds 0.5–3 ns per call to the class itself up to 1 KB and nothing from 4 KB on. For CRC-32 the two differ more, in both directions, although both call the same `CRC32.update`: on JDK 21 the JDK way was 1.4–2.4 times as fast as the class itself from 64 bytes to 1 KB in every round, and on JDK 8 and 25 the rounds of both split into a fast and a slow group (the wide bands of the chart). The address of the data decides.

Which way to choose for an application: [Lookup tables or the JDK](Lookup-tables-or-the-JDK).

## CRC32 and the address of the data

The speed of `java.util.zip.CRC32` depends on the address of the data in memory. A benchmark calculates `CRC32` of 64 bytes, 256 bytes and 1 KB at the offsets 0, 4, 8 and 12 of an array, every parameter set in a JVM of its own, and its setup prints the address of the data modulo 16. Only the address modulo 16 decides, whatever offset gives it:

![CRC32 of 64 bytes, 256 bytes and 1 KB by the address of the data modulo 16](images/2.1.0-crc32-address.png)

| Start of the data | 64 B | 256 B | 1 KB |
|---|---|---|---|
| at an address divisible by 16 | 15.1–17.2 ns | 20.8–24.4 ns | 48.0–49.8 ns |
| at any other address | 36.0–41.5 ns | 48.9–56.6 ns | 75.7–85.8 ns |

At 4 KB the difference is about 15%, at 1 MB there is none: likely the intrinsic of `CRC32.update` on x86 calculates byte by byte the data before the first address divisible by 16 and after the last one. `CRC32C` does not depend on the address: its rounds in the comparison never split into a fast and a slow group.

The JVM chooses the address of an array: the objects are aligned to 8 bytes, so the data of a `byte[]` starts at an address divisible by 16 or only by 8, and the garbage collector may move the array. Neither the application nor the library chooses it, so two arrays of the same length can differ in speed, and so can two runs of the same code. With `-XX:ObjectAlignmentInBytes=16` (more memory per object) every array starts at an address divisible by 16, and the offset alone decides (the hollow marks of the chart).

## The medians

The median time of a call of the 5 rounds per point. A ratio is the median of the left variant over that of the right one (above 1: the right one is faster), "~" where the rounds do not agree on which one is faster.

<details><summary>JDK 8</summary>

| CRC | Size | 1.2.0 | 2.0.0 | 2.1.0 | 2.1.0 JDK | JDK class | 1.2.0 → 2.0.0 | 2.0.0 → 2.1.0 | 1.2.0 → 2.1.0 | 2.1.0 → 2.1.0 JDK |
|---|---|---|---|---|---|---|---|---|---|---|
| CRC-8/SMBUS | 16 B | 24.1 ns | 24.0 ns | 17.7 ns | – | – | ×1.00~ | ×1.35 | ×1.36 | – |
| CRC-8/SMBUS | 64 B | 68.9 ns | 56.9 ns | 49.8 ns | – | – | ×1.21 | ×1.14 | ×1.38 | – |
| CRC-8/SMBUS | 256 B | 197 ns | 203 ns | 165 ns | – | – | ×0.97~ | ×1.23 | ×1.19 | – |
| CRC-8/SMBUS | 1 KB | 842 ns | 786 ns | 599 ns | – | – | ×1.07 | ×1.31 | ×1.41 | – |
| CRC-8/SMBUS | 4 KB | 3.41 µs | 3.31 µs | 2.63 µs | – | – | ×1.03~ | ×1.26 | ×1.30 | – |
| CRC-8/SMBUS | 1 MB | 814.2 µs | 827.6 µs | 655.5 µs | – | – | ×0.98~ | ×1.26 | ×1.24 | – |
| CRC-16/ARC | 16 B | 24.7 ns | 27.6 ns | 20.6 ns | – | – | ×0.90 | ×1.34 | ×1.20 | – |
| CRC-16/ARC | 64 B | 60.3 ns | 59.9 ns | 47.0 ns | – | – | ×1.01~ | ×1.27 | ×1.28 | – |
| CRC-16/ARC | 256 B | 201 ns | 205 ns | 155 ns | – | – | ×0.98~ | ×1.32 | ×1.30 | – |
| CRC-16/ARC | 1 KB | 748 ns | 797 ns | 574 ns | – | – | ×0.94~ | ×1.39 | ×1.30 | – |
| CRC-16/ARC | 4 KB | 2.95 µs | 2.93 µs | 2.75 µs | – | – | ×1.01~ | ×1.06~ | ×1.07~ | – |
| CRC-16/ARC | 1 MB | 838.1 µs | 812.8 µs | 674.0 µs | – | – | ×1.03~ | ×1.21 | ×1.24 | – |
| CRC-32/ISO-HDLC | 16 B | 23.4 ns | 27.5 ns | 19.7 ns | 19.2 ns | 13.9 ns | ×0.85 | ×1.39 | ×1.19 | ×1.03~ |
| CRC-32/ISO-HDLC | 64 B | 60.3 ns | 60.8 ns | 46.9 ns | 46.2 ns | 40.3 ns | ×0.99~ | ×1.30 | ×1.28 | ×1.01~ |
| CRC-32/ISO-HDLC | 256 B | 197 ns | 205 ns | 154 ns | 56.1 ns | 22.2 ns | ×0.96~ | ×1.33 | ×1.28 | ×2.75 |
| CRC-32/ISO-HDLC | 1 KB | 756 ns | 797 ns | 610 ns | 82.3 ns | 80.3 ns | ×0.95~ | ×1.31 | ×1.24 | ×7.41 |
| CRC-32/ISO-HDLC | 4 KB | 2.88 µs | 2.99 µs | 2.69 µs | 185 ns | 170 ns | ×0.96~ | ×1.11~ | ×1.07~ | ×14.57 |
| CRC-32/ISO-HDLC | 1 MB | 791.2 µs | 823.7 µs | 672.7 µs | 39.7 µs | 40.6 µs | ×0.96~ | ×1.22 | ×1.18~ | ×16.96 |
| CRC-32/ISCSI | 16 B | 23.7 ns | 28.1 ns | 21.5 ns | – | – | ×0.84 | ×1.31 | ×1.10 | – |
| CRC-32/ISCSI | 64 B | 60.6 ns | 61.0 ns | 46.3 ns | – | – | ×0.99~ | ×1.32 | ×1.31 | – |
| CRC-32/ISCSI | 256 B | 199 ns | 206 ns | 153 ns | – | – | ×0.97~ | ×1.34 | ×1.30 | – |
| CRC-32/ISCSI | 1 KB | 731 ns | 788 ns | 626 ns | – | – | ×0.93~ | ×1.26 | ×1.17 | – |
| CRC-32/ISCSI | 4 KB | 2.84 µs | 2.95 µs | 2.73 µs | – | – | ×0.96~ | ×1.08~ | ×1.04 | – |
| CRC-32/ISCSI | 1 MB | 823.9 µs | 811.0 µs | 688.0 µs | – | – | ×1.02~ | ×1.18~ | ×1.20 | – |
| CRC-64/ECMA-182 | 16 B | 27.3 ns | 32.3 ns | 34.9 ns | – | – | ×0.85 | ×0.92 | ×0.78 | – |
| CRC-64/ECMA-182 | 64 B | 67.9 ns | 57.3 ns | 63.3 ns | – | – | ×1.18 | ×0.91 | ×1.07~ | – |
| CRC-64/ECMA-182 | 256 B | 204 ns | 201 ns | 217 ns | – | – | ×1.01~ | ×0.93~ | ×0.94~ | – |
| CRC-64/ECMA-182 | 1 KB | 809 ns | 775 ns | 847 ns | – | – | ×1.04~ | ×0.92~ | ×0.96~ | – |
| CRC-64/ECMA-182 | 4 KB | 3.28 µs | 3.24 µs | 3.44 µs | – | – | ×1.01~ | ×0.94~ | ×0.95~ | – |
| CRC-64/ECMA-182 | 1 MB | 789.6 µs | 802.1 µs | 848.9 µs | – | – | ×0.98~ | ×0.94~ | ×0.93~ | – |
| CRC-64/XZ | 16 B | 26.6 ns | 28.5 ns | 30.0 ns | – | – | ×0.93 | ×0.95~ | ×0.89 | – |
| CRC-64/XZ | 64 B | 63.0 ns | 59.9 ns | 61.9 ns | – | – | ×1.05~ | ×0.97~ | ×1.02~ | – |
| CRC-64/XZ | 256 B | 201 ns | 215 ns | 207 ns | – | – | ×0.93~ | ×1.04~ | ×0.97~ | – |
| CRC-64/XZ | 1 KB | 765 ns | 748 ns | 798 ns | – | – | ×1.02~ | ×0.94~ | ×0.96~ | – |
| CRC-64/XZ | 4 KB | 3.12 µs | 2.89 µs | 2.86 µs | – | – | ×1.08 | ×1.01~ | ×1.09~ | – |
| CRC-64/XZ | 1 MB | 848.5 µs | 847.9 µs | 827.0 µs | – | – | ×1.00~ | ×1.03~ | ×1.03~ | – |

</details>

<details><summary>JDK 21</summary>

| CRC | Size | 1.2.0 | 2.0.0 | 2.1.0 | 2.1.0 JDK | JDK class | 1.2.0 → 2.0.0 | 2.0.0 → 2.1.0 | 1.2.0 → 2.1.0 | 2.1.0 → 2.1.0 JDK |
|---|---|---|---|---|---|---|---|---|---|---|
| CRC-8/SMBUS | 16 B | 19.8 ns | 20.8 ns | 16.1 ns | – | – | ×0.96~ | ×1.29 | ×1.23 | – |
| CRC-8/SMBUS | 64 B | 54.1 ns | 53.8 ns | 42.4 ns | – | – | ×1.00~ | ×1.27 | ×1.28 | – |
| CRC-8/SMBUS | 256 B | 181 ns | 177 ns | 141 ns | – | – | ×1.03~ | ×1.25 | ×1.29 | – |
| CRC-8/SMBUS | 1 KB | 660 ns | 677 ns | 542 ns | – | – | ×0.98~ | ×1.25 | ×1.22 | – |
| CRC-8/SMBUS | 4 KB | 2.61 µs | 2.66 µs | 2.10 µs | – | – | ×0.98~ | ×1.27 | ×1.24 | – |
| CRC-8/SMBUS | 1 MB | 680.5 µs | 674.5 µs | 521.2 µs | – | – | ×1.01~ | ×1.29 | ×1.31 | – |
| CRC-16/ARC | 16 B | 18.2 ns | 20.8 ns | 14.7 ns | – | – | ×0.87~ | ×1.42 | ×1.24 | – |
| CRC-16/ARC | 64 B | 52.6 ns | 50.1 ns | 43.4 ns | – | – | ×1.05 | ×1.15 | ×1.21 | – |
| CRC-16/ARC | 256 B | 174 ns | 166 ns | 131 ns | – | – | ×1.05 | ×1.27 | ×1.33 | – |
| CRC-16/ARC | 1 KB | 646 ns | 626 ns | 499 ns | – | – | ×1.03 | ×1.26 | ×1.30 | – |
| CRC-16/ARC | 4 KB | 2.54 µs | 2.57 µs | 2.07 µs | – | – | ×0.99 | ×1.24 | ×1.22 | – |
| CRC-16/ARC | 1 MB | 661.6 µs | 693.8 µs | 476.6 µs | – | – | ×0.95 | ×1.46 | ×1.39 | – |
| CRC-32/ISO-HDLC | 16 B | 18.2 ns | 20.8 ns | 13.0 ns | 15.6 ns | 19.3 ns | ×0.87 | ×1.60 | ×1.40 | ×0.83~ |
| CRC-32/ISO-HDLC | 64 B | 52.7 ns | 50.8 ns | 44.4 ns | 16.7 ns | 37.7 ns | ×1.04~ | ×1.14 | ×1.19 | ×2.66 |
| CRC-32/ISO-HDLC | 256 B | 176 ns | 166 ns | 131 ns | 22.3 ns | 51.4 ns | ×1.06~ | ×1.27 | ×1.34 | ×5.87 |
| CRC-32/ISO-HDLC | 1 KB | 651 ns | 627 ns | 520 ns | 49.4 ns | 78.9 ns | ×1.04~ | ×1.21 | ×1.25 | ×10.53 |
| CRC-32/ISO-HDLC | 4 KB | 2.54 µs | 2.58 µs | 2.13 µs | 160 ns | 184 ns | ×0.98~ | ×1.21 | ×1.19 | ×13.36 |
| CRC-32/ISO-HDLC | 1 MB | 674.5 µs | 674.3 µs | 471.8 µs | 39.3 µs | 39.8 µs | ×1.00~ | ×1.43 | ×1.43 | ×12.01 |
| CRC-32/ISCSI | 16 B | 18.0 ns | 20.8 ns | 14.3 ns | 6.7 ns | 5.7 ns | ×0.86 | ×1.46 | ×1.26 | ×2.13 |
| CRC-32/ISCSI | 64 B | 51.4 ns | 51.4 ns | 42.8 ns | 8.0 ns | 7.3 ns | ×1.00~ | ×1.20 | ×1.20 | ×5.33 |
| CRC-32/ISCSI | 256 B | 172 ns | 167 ns | 130 ns | 13.2 ns | 12.3 ns | ×1.03~ | ×1.28 | ×1.32 | ×9.89 |
| CRC-32/ISCSI | 1 KB | 645 ns | 630 ns | 511 ns | 45.0 ns | 42.2 ns | ×1.02~ | ×1.23 | ×1.26 | ×11.37 |
| CRC-32/ISCSI | 4 KB | 2.54 µs | 2.59 µs | 2.09 µs | 132 ns | 132 ns | ×0.98 | ×1.24 | ×1.22 | ×15.78 |
| CRC-32/ISCSI | 1 MB | 666.8 µs | 678.8 µs | 482.3 µs | 31.5 µs | 32.1 µs | ×0.98~ | ×1.41 | ×1.38 | ×15.33 |
| CRC-64/ECMA-182 | 16 B | 22.7 ns | 22.9 ns | 22.8 ns | – | – | ×0.99~ | ×1.01~ | ×1.00~ | – |
| CRC-64/ECMA-182 | 64 B | 52.3 ns | 54.3 ns | 52.2 ns | – | – | ×0.96~ | ×1.04~ | ×1.00~ | – |
| CRC-64/ECMA-182 | 256 B | 177 ns | 182 ns | 160 ns | – | – | ×0.97~ | ×1.14 | ×1.10~ | – |
| CRC-64/ECMA-182 | 1 KB | 663 ns | 684 ns | 613 ns | – | – | ×0.97~ | ×1.12 | ×1.08~ | – |
| CRC-64/ECMA-182 | 4 KB | 2.60 µs | 2.67 µs | 2.59 µs | – | – | ×0.97 | ×1.03~ | ×1.00~ | – |
| CRC-64/ECMA-182 | 1 MB | 680.9 µs | 735.7 µs | 678.6 µs | – | – | ×0.93~ | ×1.08 | ×1.00~ | – |
| CRC-64/XZ | 16 B | 18.1 ns | 20.8 ns | 18.9 ns | – | – | ×0.87 | ×1.10 | ×0.96~ | – |
| CRC-64/XZ | 64 B | 52.3 ns | 50.4 ns | 49.7 ns | – | – | ×1.04~ | ×1.01~ | ×1.05~ | – |
| CRC-64/XZ | 256 B | 170 ns | 168 ns | 165 ns | – | – | ×1.02~ | ×1.01~ | ×1.03~ | – |
| CRC-64/XZ | 1 KB | 649 ns | 635 ns | 617 ns | – | – | ×1.02~ | ×1.03~ | ×1.05~ | – |
| CRC-64/XZ | 4 KB | 2.55 µs | 2.57 µs | 2.54 µs | – | – | ×0.99~ | ×1.01~ | ×1.00~ | – |
| CRC-64/XZ | 1 MB | 670.3 µs | 660.7 µs | 672.7 µs | – | – | ×1.01~ | ×0.98~ | ×1.00~ | – |

</details>

<details><summary>JDK 25</summary>

| CRC | Size | 1.2.0 | 2.0.0 | 2.1.0 | 2.1.0 JDK | JDK class | 1.2.0 → 2.0.0 | 2.0.0 → 2.1.0 | 1.2.0 → 2.1.0 | 2.1.0 → 2.1.0 JDK |
|---|---|---|---|---|---|---|---|---|---|---|
| CRC-8/SMBUS | 16 B | 19.1 ns | 20.4 ns | 14.8 ns | – | – | ×0.94 | ×1.38 | ×1.29 | – |
| CRC-8/SMBUS | 64 B | 56.1 ns | 56.3 ns | 40.2 ns | – | – | ×1.00~ | ×1.40 | ×1.39 | – |
| CRC-8/SMBUS | 256 B | 181 ns | 189 ns | 144 ns | – | – | ×0.96~ | ×1.31 | ×1.25 | – |
| CRC-8/SMBUS | 1 KB | 693 ns | 720 ns | 560 ns | – | – | ×0.96~ | ×1.28 | ×1.24 | – |
| CRC-8/SMBUS | 4 KB | 2.66 µs | 2.76 µs | 2.22 µs | – | – | ×0.96~ | ×1.24 | ×1.19 | – |
| CRC-8/SMBUS | 1 MB | 695.1 µs | 739.1 µs | 536.4 µs | – | – | ×0.94~ | ×1.38 | ×1.30 | – |
| CRC-16/ARC | 16 B | 19.5 ns | 20.9 ns | 13.8 ns | – | – | ×0.93~ | ×1.52 | ×1.41 | – |
| CRC-16/ARC | 64 B | 54.3 ns | 58.2 ns | 42.5 ns | – | – | ×0.93 | ×1.37 | ×1.28 | – |
| CRC-16/ARC | 256 B | 175 ns | 180 ns | 140 ns | – | – | ×0.97~ | ×1.28 | ×1.24 | – |
| CRC-16/ARC | 1 KB | 658 ns | 717 ns | 525 ns | – | – | ×0.92~ | ×1.36 | ×1.25 | – |
| CRC-16/ARC | 4 KB | 2.66 µs | 2.81 µs | 2.12 µs | – | – | ×0.95~ | ×1.33 | ×1.25 | – |
| CRC-16/ARC | 1 MB | 695.5 µs | 704.3 µs | 499.1 µs | – | – | ×0.99~ | ×1.41 | ×1.39 | – |
| CRC-32/ISO-HDLC | 16 B | 20.2 ns | 20.7 ns | 12.4 ns | 15.9 ns | 19.5 ns | ×0.98~ | ×1.66 | ×1.63 | ×0.78~ |
| CRC-32/ISO-HDLC | 64 B | 54.6 ns | 58.5 ns | 39.2 ns | 16.5 ns | 37.7 ns | ×0.93~ | ×1.49 | ×1.39 | ×2.38~ |
| CRC-32/ISO-HDLC | 256 B | 174 ns | 187 ns | 139 ns | 23.2 ns | 51.1 ns | ×0.93~ | ×1.34 | ×1.24 | ×6.02 |
| CRC-32/ISO-HDLC | 1 KB | 667 ns | 690 ns | 527 ns | 57.7 ns | 77.7 ns | ×0.97~ | ×1.31 | ×1.27 | ×9.13 |
| CRC-32/ISO-HDLC | 4 KB | 2.68 µs | 2.72 µs | 2.07 µs | 169 ns | 186 ns | ×0.99~ | ×1.32 | ×1.30 | ×12.20 |
| CRC-32/ISO-HDLC | 1 MB | 681.5 µs | 721.9 µs | 503.6 µs | 39.7 µs | 39.5 µs | ×0.94~ | ×1.43 | ×1.35 | ×12.68 |
| CRC-32/ISCSI | 16 B | 20.0 ns | 20.7 ns | 12.0 ns | 5.4 ns | 5.0 ns | ×0.97 | ×1.73 | ×1.67 | ×2.21 |
| CRC-32/ISCSI | 64 B | 55.1 ns | 57.8 ns | 44.8 ns | 7.1 ns | 6.4 ns | ×0.95 | ×1.29 | ×1.23 | ×6.36 |
| CRC-32/ISCSI | 256 B | 177 ns | 198 ns | 138 ns | 12.5 ns | 11.2 ns | ×0.89~ | ×1.44 | ×1.28 | ×11.07 |
| CRC-32/ISCSI | 1 KB | 689 ns | 692 ns | 519 ns | 46.5 ns | 43.8 ns | ×1.00~ | ×1.33 | ×1.33 | ×11.15 |
| CRC-32/ISCSI | 4 KB | 2.68 µs | 2.72 µs | 2.10 µs | 133 ns | 132 ns | ×0.99~ | ×1.30 | ×1.28 | ×15.73 |
| CRC-32/ISCSI | 1 MB | 686.4 µs | 694.1 µs | 484.3 µs | 41.7 µs | 41.3 µs | ×0.99~ | ×1.43 | ×1.42 | ×11.62 |
| CRC-64/ECMA-182 | 16 B | 23.4 ns | 23.4 ns | 24.4 ns | – | – | ×1.00~ | ×0.96~ | ×0.96 | – |
| CRC-64/ECMA-182 | 64 B | 56.7 ns | 59.7 ns | 54.9 ns | – | – | ×0.95~ | ×1.09~ | ×1.03~ | – |
| CRC-64/ECMA-182 | 256 B | 190 ns | 180 ns | 174 ns | – | – | ×1.05~ | ×1.04 | ×1.09 | – |
| CRC-64/ECMA-182 | 1 KB | 661 ns | 731 ns | 665 ns | – | – | ×0.90~ | ×1.10 | ×0.99~ | – |
| CRC-64/ECMA-182 | 4 KB | 2.65 µs | 2.82 µs | 2.64 µs | – | – | ×0.94~ | ×1.07~ | ×1.00~ | – |
| CRC-64/ECMA-182 | 1 MB | 694.3 µs | 716.8 µs | 717.4 µs | – | – | ×0.97~ | ×1.00~ | ×0.97~ | – |
| CRC-64/XZ | 16 B | 20.2 ns | 19.8 ns | 19.1 ns | – | – | ×1.02~ | ×1.03 | ×1.05~ | – |
| CRC-64/XZ | 64 B | 54.8 ns | 57.4 ns | 57.0 ns | – | – | ×0.95~ | ×1.01~ | ×0.96~ | – |
| CRC-64/XZ | 256 B | 182 ns | 179 ns | 176 ns | – | – | ×1.01~ | ×1.02~ | ×1.03~ | – |
| CRC-64/XZ | 1 KB | 668 ns | 687 ns | 697 ns | – | – | ×0.97~ | ×0.99~ | ×0.96~ | – |
| CRC-64/XZ | 4 KB | 2.65 µs | 2.91 µs | 2.65 µs | – | – | ×0.91~ | ×1.10~ | ×1.00~ | – |
| CRC-64/XZ | 1 MB | 693.9 µs | 704.5 µs | 697.7 µs | – | – | ×0.99~ | ×1.01~ | ×0.99~ | – |

</details>

## How it was measured

- Intel Core i9-9980HK (8 cores, 16 threads, 2.4 GHz), 32 GB, macOS 26.6.2; no other heavy work during the runs.
- Oracle JDK 1.8.0_501, 21.0.12 and 25.0.4, HotSpot with the default options.
- JMH 1.37, the average time of a call: one fork per point, warm-up 3 × 500 ms, measurement 5 × 500 ms. Every fork calculates one CRC of one length, as an application with one kind of CRC (CRCs of other kinds in one JVM: see [Speed](https://github.com/sftwnd/crayfish-common-crc/blob/develop/README.md#speed) in the README).
- 5 rounds per JDK on 2026-10-17: in a round one JMH run per variant, the order of the variants shifted by one from round to round. Round 2 of JDK 21 and round 1 of JDK 25 were slower for every variant, which the median of 5 rounds leaves aside.
- 16, 64 and 256 bytes, 1 KB, 4 KB and 1 MB of `new Random(42).nextBytes(data)`, one array per fork; the CRC values of all the variants are equal.
- The benchmark of the address: JMH `-f 1` (`-f 2` on JDK 21 with the default options), warm-up 3 × 300 ms, measurement 3 × 300 ms. The setup derives the address of the data from the compressed reference of the array, shifted by 3 as for the default alignment of the objects; with `-XX:ObjectAlignmentInBytes=16` the address modulo 16 is the offset.
- One machine with an x86 processor: other processors can give other ratios.

| Variant | The call measured |
|---|---|
| 1.2.0 | `CrcModel.lookUp(name).getCRC(data).getCrc()`, the jar of Maven Central |
| 2.0.0 | `CrcModel.of(name).value(data)`, the jar of Maven Central |
| 2.1.0 | `CrcModel.of(name).value(data)`: the lookup tables, `develop` at [f2dfc89](https://github.com/sftwnd/crayfish-common-crc/commit/f2dfc89) |
| 2.1.0 JDK | `CrcModel.of(name, true).value(data)`: CRC-32 with `CRC32` from 64 bytes (128 on Java 8), CRC-32C with `CRC32C` from 8 bytes on Java 9+, the lookup tables below |
| JDK class | `java.util.zip.CRC32` or `CRC32C`: `reset()`, `update(data, 0, data.length)`, `getValue()` |
