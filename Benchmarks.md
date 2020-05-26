# How to run benchmarks
```bash
cd ./src/Dodo.Primitives.Benchmarks
dotnet publish -c Release
cd ./bin/Release/netcoreapp3.1/publish
dotnet Dodo.Primitives.Benchmarks.dll
```
# Benchmark results
```
BenchmarkDotNet=v0.12.1, OS=Windows 10.0.19041.264 (2004/?/20H1)
AMD Ryzen 9 3950X, 1 CPU, 32 logical and 16 physical cores
.NET Core SDK=3.1.300
  [Host]     : .NET Core 3.1.4 (CoreCLR 4.700.20.20201, CoreFX 4.700.20.22101), X64 RyuJIT
  Job-NNEALT : .NET Core 3.1.4 (CoreCLR 4.700.20.20201, CoreFX 4.700.20.22101), X64 RyuJIT

Server=True  
```
**1ns = 1s / 1 000 000 000**

## ToString
|          Method |     Mean |    Error |   StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
|---------------- |---------:|---------:|---------:|-------:|------:|------:|----------:|
| guid_ToString_N | 46.52 ns | 0.753 ns | 0.704 ns | 0.0003 |     - |     - |      88 B |
| uuid_ToString_N | 20.21 ns | 0.104 ns | 0.092 ns | 0.0003 |     - |     - |      88 B |
| guid_ToString_D | 40.80 ns | 0.329 ns | 0.308 ns | 0.0003 |     - |     - |      96 B |
| uuid_ToString_D | 23.13 ns | 0.129 ns | 0.120 ns | 0.0003 |     - |     - |      96 B |
| guid_ToString_B | 42.91 ns | 0.694 ns | 0.649 ns | 0.0004 |     - |     - |     104 B |
| uuid_ToString_B | 26.60 ns | 0.083 ns | 0.077 ns | 0.0004 |     - |     - |     104 B |
| guid_ToString_P | 45.84 ns | 0.926 ns | 0.910 ns | 0.0004 |     - |     - |     104 B |
| uuid_ToString_P | 25.19 ns | 0.133 ns | 0.124 ns | 0.0004 |     - |     - |     104 B |
| guid_ToString_X | 49.26 ns | 0.445 ns | 0.416 ns | 0.0005 |     - |     - |     160 B |
| uuid_ToString_X | 32.52 ns | 0.245 ns | 0.229 ns | 0.0005 |     - |     - |     160 B |

## TryParse
|          Method |      Mean |    Error |   StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|---------------- |----------:|---------:|---------:|------:|------:|------:|----------:|
| guid_TryParse_P |  52.77 ns | 0.714 ns | 0.667 ns |     - |     - |     - |         - |
| uuid_TryParse_P |  28.02 ns | 0.125 ns | 0.105 ns |     - |     - |     - |         - |
| guid_TryParse_B |  54.90 ns | 0.446 ns | 0.417 ns |     - |     - |     - |         - |
| uuid_TryParse_B |  50.48 ns | 0.324 ns | 0.287 ns |     - |     - |     - |         - |
| guid_TryParse_X | 200.14 ns | 0.821 ns | 0.728 ns |     - |     - |     - |         - |
| uuid_TryParse_X |  55.26 ns | 0.338 ns | 0.316 ns |     - |     - |     - |         - |
| guid_TryParse_D |  57.12 ns | 0.808 ns | 0.756 ns |     - |     - |     - |         - |
| uuid_TryParse_D |  50.85 ns | 0.303 ns | 0.269 ns |     - |     - |     - |         - |
| guid_TryParse_N |  78.48 ns | 1.365 ns | 1.277 ns |     - |     - |     - |         - |
| uuid_TryParse_N |  47.66 ns | 0.235 ns | 0.208 ns |     - |     - |     - |         - |

## Ctor
|                Method |     Mean |     Error |    StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|---------------------- |---------:|----------:|----------:|------:|------:|------:|----------:|
|    guid_CtorByteArray | 2.843 ns | 0.0147 ns | 0.0131 ns |     - |     - |     - |         - |
|    uuid_CtorByteArray | 1.884 ns | 0.0638 ns | 0.0655 ns |     - |     - |     - |         - |
| guid_CtorReadOnlySpan | 1.836 ns | 0.0093 ns | 0.0087 ns |     - |     - |     - |         - |
| uuid_CtorReadOnlySpan | 1.854 ns | 0.0094 ns | 0.0083 ns |     - |     - |     - |         - |

## Overrides
|                          Method |     Mean |     Error |    StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|-------------------------------- |---------:|----------:|----------:|------:|------:|------:|----------:|
|  guid_EqualsWithSameValueObject | 2.623 ns | 0.0167 ns | 0.0157 ns |     - |     - |     - |         - |
|  uuid_EqualsWithSameValueObject | 2.205 ns | 0.0165 ns | 0.0154 ns |     - |     - |     - |         - |
| guid_EqualsDifferentTypesValues | 1.532 ns | 0.0082 ns | 0.0077 ns |     - |     - |     - |         - |
| uuid_EqualsDifferentTypesValues | 1.537 ns | 0.0124 ns | 0.0116 ns |     - |     - |     - |         - |
|                guid_GetHashCode | 1.294 ns | 0.0133 ns | 0.0125 ns |     - |     - |     - |         - |
|                uuid_GetHashCode | 1.291 ns | 0.0121 ns | 0.0113 ns |     - |     - |     - |         - |
|             guid_EqualsWithNull | 1.744 ns | 0.0046 ns | 0.0041 ns |     - |     - |     - |         - |
|             uuid_EqualsWithNull | 1.546 ns | 0.0122 ns | 0.0108 ns |     - |     - |     - |         - |

## Generator
|                 Method |      Mean |    Error |   StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|----------------------- |----------:|---------:|---------:|------:|------:|------:|----------:|
|               guid_New |  47.94 ns | 0.278 ns | 0.260 ns |     - |     - |     - |         - |
|      uuid_NewTimeBased | 133.40 ns | 0.779 ns | 0.728 ns |     - |     - |     - |         - |
| uuid_NewMySqlOptimized | 134.21 ns | 1.181 ns | 1.105 ns |     - |     - |     - |         - |

## Implemented interfaces
|                             Method |     Mean |     Error |    StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|----------------------------------- |---------:|----------:|----------:|------:|------:|------:|----------:|
|                    guid_EqualsSame | 1.309 ns | 0.0113 ns | 0.0106 ns |     - |     - |     - |         - |
|                    uuid_EqualsSame | 1.296 ns | 0.0110 ns | 0.0103 ns |     - |     - |     - |         - |
|      guid_CompareToSameValueObject | 4.863 ns | 0.0936 ns | 0.0782 ns |     - |     - |     - |         - |
|      uuid_CompareToSameValueObject | 7.067 ns | 0.1702 ns | 0.4045 ns |     - |     - |     - |         - |
|         guid_CompareTo_T_SameValue | 4.732 ns | 0.0370 ns | 0.0346 ns |     - |     - |     - |         - |
|         uuid_CompareTo_T_SameValue | 5.473 ns | 0.1378 ns | 0.1931 ns |     - |     - |     - |         - |
|               guid_EqualsDifferent | 1.495 ns | 0.0117 ns | 0.0104 ns |     - |     - |     - |         - |
|               uuid_EqualsDifferent | 1.499 ns | 0.0105 ns | 0.0093 ns |     - |     - |     - |         - |
| guid_CompareToDifferentValueObject | 2.827 ns | 0.0133 ns | 0.0117 ns |     - |     - |     - |         - |
| uuid_CompareToDifferentValueObject | 2.472 ns | 0.0730 ns | 0.0683 ns |     - |     - |     - |         - |
|    guid_CompareTo_T_DifferentValue | 1.924 ns | 0.0101 ns | 0.0084 ns |     - |     - |     - |         - |
|    uuid_CompareTo_T_DifferentValue | 1.486 ns | 0.0144 ns | 0.0135 ns |     - |     - |     - |         - |
|                 guid_CompareToNull | 1.315 ns | 0.0108 ns | 0.0101 ns |     - |     - |     - |         - |
|                 uuid_CompareToNull | 1.740 ns | 0.0164 ns | 0.0153 ns |     - |     - |     - |         - |

## Instance methods
|             Method |     Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------------- |---------:|----------:|----------:|-------:|------:|------:|----------:|
|   guid_ToByteArray | 5.592 ns | 0.0671 ns | 0.0628 ns | 0.0001 |     - |     - |      40 B |
|   uuid_ToByteArray | 5.116 ns | 0.0498 ns | 0.0466 ns | 0.0001 |     - |     - |      40 B |
| guid_TryWriteBytes | 2.129 ns | 0.0162 ns | 0.0152 ns |      - |     - |     - |         - |
| uuid_TryWriteBytes | 1.839 ns | 0.0117 ns | 0.0110 ns |      - |     - |     - |         - |