<span style="font-family: 'Lucida Console';">foo</span>
Benchmark generated using `openssl speed -evp streebog256`. Рекомендую указывать коммит, название процессора с частотой, нестандартные опции сборки.

* Intel(R) Xeon(R) CPU           E5630  @ 2.53GHz

|type|             16 bytes|     64 bytes|    256 bytes|   1024 bytes|   8192 bytes|  16384 bytes|
|----|---------------------|-------------|-------------|-------------|-------------|-------------|
| CFLAGS='-m32' (32-bit no SIMD) | 1384.62k | 4540.25k | 10463.83k | 16137.90k | 19032.75k | 19283.97k |
| CFLAGS='-m32 -march=pentium4' (32-bit SIMD) | 1597.26k |    5245.21k |   12707.07k |   19215.36k |   22593.54k |  22877.53k |
