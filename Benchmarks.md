# How to run benchmarks
```bash
cd ./src/Dodo.Primitives.Benchmarks
dotnet publish -c Release
cd ./bin/Release/net6.0/publish
dotnet Dodo.Primitives.Benchmarks.dll
```
# Benchmark results
```
BenchmarkDotNet=v0.13.1, OS=Windows 10.0.22000
AMD Ryzen 9 5950X, 1 CPU, 32 logical and 16 physical cores
.NET SDK=6.0.100
  [Host]     : .NET 6.0.0 (6.0.21.52210), X64 RyuJIT
  Job-XJGKOQ : .NET 6.0.0 (6.0.21.52210), X64 RyuJIT

Server=True
```
**1ns = 1s / 1 000 000 000**

## ToString
|          Method |     Mean |    Error |   StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
|---------------- |---------:|---------:|---------:|-------:|------:|------:|----------:|
| guid_ToString_N | 19.81 ns | 0.090 ns | 0.084 ns | 0.0001 |     - |     - |      88 B |
| uuid_ToString_N | 12.90 ns | 0.109 ns | 0.102 ns | 0.0001 |     - |     - |      88 B |
| guid_ToString_D | 20.58 ns | 0.126 ns | 0.118 ns | 0.0001 |     - |     - |      96 B |
| uuid_ToString_D | 16.71 ns | 0.144 ns | 0.134 ns | 0.0001 |     - |     - |      96 B |
| guid_ToString_B | 23.20 ns | 0.132 ns | 0.123 ns | 0.0002 |     - |     - |     104 B |
| uuid_ToString_B | 22.48 ns | 0.134 ns | 0.125 ns | 0.0002 |     - |     - |     104 B |
| guid_ToString_P | 22.41 ns | 0.148 ns | 0.138 ns | 0.0002 |     - |     - |     104 B |
| uuid_ToString_P | 22.54 ns | 0.081 ns | 0.072 ns | 0.0002 |     - |     - |     104 B |
| guid_ToString_X | 41.17 ns | 0.188 ns | 0.176 ns | 0.0003 |     - |     - |     160 B |
| uuid_ToString_X | 25.43 ns | 0.151 ns | 0.141 ns | 0.0003 |     - |     - |     160 B |

## TryParse
|          Method |      Mean |    Error |   StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|---------------- |----------:|---------:|---------:|------:|------:|------:|----------:|
| guid_TryParse_P |  21.49 ns | 0.073 ns | 0.068 ns |     - |     - |     - |         - |
| uuid_TryParse_P |  11.07 ns | 0.044 ns | 0.041 ns |     - |     - |     - |         - |
| guid_TryParse_B |  24.98 ns | 0.059 ns | 0.055 ns |     - |     - |     - |         - |
| uuid_TryParse_B |  17.42 ns | 0.087 ns | 0.082 ns |     - |     - |     - |         - |
| guid_TryParse_X | 126.32 ns | 0.476 ns | 0.422 ns |     - |     - |     - |         - |
| uuid_TryParse_X |  20.54 ns | 0.108 ns | 0.096 ns |     - |     - |     - |         - |
| guid_TryParse_D |  23.14 ns | 0.102 ns | 0.095 ns |     - |     - |     - |         - |
| uuid_TryParse_D |  17.20 ns | 0.076 ns | 0.071 ns |     - |     - |     - |         - |
| guid_TryParse_N |  22.90 ns | 0.097 ns | 0.091 ns |     - |     - |     - |         - |
| uuid_TryParse_N |  15.72 ns | 0.059 ns | 0.052 ns |     - |     - |     - |         - |

## Ctor
|                Method |     Mean |     Error |    StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|---------------------- |---------:|----------:|----------:|------:|------:|------:|----------:|
|    guid_CtorByteArray | 1.256 ns | 0.0036 ns | 0.0033 ns |     - |     - |     - |         - |
|    uuid_CtorByteArray | 1.459 ns | 0.0064 ns | 0.0057 ns |     - |     - |     - |         - |
| guid_CtorReadOnlySpan | 1.544 ns | 0.0016 ns | 0.0013 ns |     - |     - |     - |         - |
| uuid_CtorReadOnlySpan | 1.543 ns | 0.0029 ns | 0.0027 ns |     - |     - |     - |         - |

## Overrides
|                          Method |      Mean |     Error |    StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|-------------------------------- |----------:|----------:|----------:|------:|------:|------:|----------:|
|  guid_EqualsWithSameValueObject | 1.8433 ns | 0.0043 ns | 0.0040 ns |     - |     - |     - |         - |
|  uuid_EqualsWithSameValueObject | 1.3044 ns | 0.0065 ns | 0.0060 ns |     - |     - |     - |         - |
| guid_EqualsDifferentTypesValues | 0.2223 ns | 0.0057 ns | 0.0054 ns |     - |     - |     - |         - |
| uuid_EqualsDifferentTypesValues | 0.6193 ns | 0.0024 ns | 0.0020 ns |     - |     - |     - |         - |
|                guid_GetHashCode | 0.4210 ns | 0.0042 ns | 0.0039 ns |     - |     - |     - |         - |
|                uuid_GetHashCode | 0.2765 ns | 0.0028 ns | 0.0026 ns |     - |     - |     - |         - |
|             guid_EqualsWithNull | 0.2392 ns | 0.0056 ns | 0.0052 ns |     - |     - |     - |         - |
|             uuid_EqualsWithNull | 0.3035 ns | 0.0025 ns | 0.0024 ns |     - |     - |     - |         - |

## Generator
|                 Method |     Mean |    Error |   StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|----------------------- |---------:|---------:|---------:|------:|------:|------:|----------:|
|               guid_New | 39.68 ns | 0.392 ns | 0.367 ns |     - |     - |     - |         - |
|      uuid_NewTimeBased | 77.92 ns | 0.284 ns | 0.265 ns |     - |     - |     - |         - |
| uuid_NewMySqlOptimized | 76.66 ns | 0.135 ns | 0.126 ns |     - |     - |     - |         - |

## Implemented interfaces
|                             Method |      Mean |     Error |    StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|----------------------------------- |----------:|----------:|----------:|------:|------:|------:|----------:|
|                    guid_EqualsSame | 1.8544 ns | 0.0058 ns | 0.0054 ns |     - |     - |     - |         - |
|                    uuid_EqualsSame | 1.1305 ns | 0.0057 ns | 0.0053 ns |     - |     - |     - |         - |
|      guid_CompareToSameValueObject | 3.9367 ns | 0.0129 ns | 0.0115 ns |     - |     - |     - |         - |
|      uuid_CompareToSameValueObject | 4.9652 ns | 0.0177 ns | 0.0157 ns |     - |     - |     - |         - |
|         guid_CompareTo_T_SameValue | 3.4754 ns | 0.0093 ns | 0.0082 ns |     - |     - |     - |         - |
|         uuid_CompareTo_T_SameValue | 4.4895 ns | 0.0094 ns | 0.0083 ns |     - |     - |     - |         - |
|               guid_EqualsDifferent | 1.0692 ns | 0.0128 ns | 0.0120 ns |     - |     - |     - |         - |
|               uuid_EqualsDifferent | 0.2931 ns | 0.0056 ns | 0.0052 ns |     - |     - |     - |         - |
| guid_CompareToDifferentValueObject | 1.8474 ns | 0.0041 ns | 0.0039 ns |     - |     - |     - |         - |
| uuid_CompareToDifferentValueObject | 1.4468 ns | 0.0045 ns | 0.0037 ns |     - |     - |     - |         - |
|    guid_CompareTo_T_DifferentValue | 0.8261 ns | 0.0070 ns | 0.0066 ns |     - |     - |     - |         - |
|    uuid_CompareTo_T_DifferentValue | 0.6152 ns | 0.0022 ns | 0.0021 ns |     - |     - |     - |         - |
|                 guid_CompareToNull | 0.4921 ns | 0.0029 ns | 0.0027 ns |     - |     - |     - |         - |
|                 uuid_CompareToNull | 0.6197 ns | 0.0048 ns | 0.0042 ns |     - |     - |     - |         - |

## Instance methods
|             Method |      Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------------- |----------:|----------:|----------:|-------:|------:|------:|----------:|
|   guid_ToByteArray | 4.6329 ns | 0.0233 ns | 0.0218 ns | 0.0001 |     - |     - |      40 B |
|   uuid_ToByteArray | 4.8548 ns | 0.0410 ns | 0.0384 ns | 0.0001 |     - |     - |      40 B |
| guid_TryWriteBytes | 0.4027 ns | 0.0015 ns | 0.0014 ns |      - |     - |     - |         - |
| uuid_TryWriteBytes | 0.4015 ns | 0.0015 ns | 0.0014 ns |      - |     - |     - |         - |