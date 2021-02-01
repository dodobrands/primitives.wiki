# How to run benchmarks
```bash
cd ./src/Dodo.Primitives.Benchmarks
dotnet publish -c Release
cd ./bin/Release/net5.0/publish
dotnet Dodo.Primitives.Benchmarks.dll
```
# Benchmark results
```
BenchmarkDotNet=v0.12.1, OS=Windows 10.0.19042
AMD Ryzen 9 5950X, 1 CPU, 32 logical and 16 physical cores
.NET Core SDK=5.0.102
  [Host]     : .NET Core 5.0.2 (CoreCLR 5.0.220.61120, CoreFX 5.0.220.61120), X64 RyuJIT
  Job-QKTBZJ : .NET Core 5.0.2 (CoreCLR 5.0.220.61120, CoreFX 5.0.220.61120), X64 RyuJIT

Server=True  
```
**1ns = 1s / 1 000 000 000**

## ToString
|          Method |     Mean |    Error |   StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
|---------------- |---------:|---------:|---------:|-------:|------:|------:|----------:|
| guid_ToString_N | 29.04 ns | 0.397 ns | 0.372 ns | 0.0001 |     - |     - |      88 B |
| uuid_ToString_N | 12.96 ns | 0.084 ns | 0.079 ns | 0.0001 |     - |     - |      88 B |
| guid_ToString_D | 26.18 ns | 0.045 ns | 0.042 ns | 0.0001 |     - |     - |      96 B |
| uuid_ToString_D | 17.01 ns | 0.063 ns | 0.059 ns | 0.0001 |     - |     - |      96 B |
| guid_ToString_B | 27.39 ns | 0.056 ns | 0.047 ns | 0.0002 |     - |     - |     104 B |
| uuid_ToString_B | 21.92 ns | 0.081 ns | 0.076 ns | 0.0002 |     - |     - |     104 B |
| guid_ToString_P | 26.88 ns | 0.048 ns | 0.045 ns | 0.0002 |     - |     - |     104 B |
| uuid_ToString_P | 22.43 ns | 0.079 ns | 0.074 ns | 0.0002 |     - |     - |     104 B |
| guid_ToString_X | 36.65 ns | 0.188 ns | 0.176 ns | 0.0003 |     - |     - |     160 B |
| uuid_ToString_X | 25.48 ns | 0.098 ns | 0.087 ns | 0.0003 |     - |     - |     160 B |

## TryParse
|          Method |      Mean |    Error |   StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|---------------- |----------:|---------:|---------:|------:|------:|------:|----------:|
| guid_TryParse_P |  42.86 ns | 0.293 ns | 0.274 ns |     - |     - |     - |         - |
| uuid_TryParse_P |  11.56 ns | 0.010 ns | 0.009 ns |     - |     - |     - |         - |
| guid_TryParse_B |  46.29 ns | 0.140 ns | 0.131 ns |     - |     - |     - |         - |
| uuid_TryParse_B |  19.85 ns | 0.113 ns | 0.106 ns |     - |     - |     - |         - |
| guid_TryParse_X | 130.60 ns | 0.238 ns | 0.199 ns |     - |     - |     - |         - |
| uuid_TryParse_X |  23.52 ns | 0.027 ns | 0.024 ns |     - |     - |     - |         - |
| guid_TryParse_D |  44.39 ns | 0.123 ns | 0.115 ns |     - |     - |     - |         - |
| uuid_TryParse_D |  19.64 ns | 0.097 ns | 0.091 ns |     - |     - |     - |         - |
| guid_TryParse_N |  61.12 ns | 0.189 ns | 0.177 ns |     - |     - |     - |         - |
| uuid_TryParse_N |  18.15 ns | 0.019 ns | 0.016 ns |     - |     - |     - |         - |

## Ctor
|                Method |     Mean |     Error |    StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|---------------------- |---------:|----------:|----------:|------:|------:|------:|----------:|
|    guid_CtorByteArray | 2.828 ns | 0.0302 ns | 0.0283 ns |     - |     - |     - |         - |
|    uuid_CtorByteArray | 1.507 ns | 0.0048 ns | 0.0040 ns |     - |     - |     - |         - |
| guid_CtorReadOnlySpan | 1.570 ns | 0.0058 ns | 0.0055 ns |     - |     - |     - |         - |
| uuid_CtorReadOnlySpan | 1.570 ns | 0.0028 ns | 0.0024 ns |     - |     - |     - |         - |

## Overrides
|                          Method |      Mean |     Error |    StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|-------------------------------- |----------:|----------:|----------:|------:|------:|------:|----------:|
|  guid_EqualsWithSameValueObject | 1.8409 ns | 0.0119 ns | 0.0112 ns |     - |     - |     - |         - |
|  uuid_EqualsWithSameValueObject | 1.4991 ns | 0.0036 ns | 0.0034 ns |     - |     - |     - |         - |
| guid_EqualsDifferentTypesValues | 0.7610 ns | 0.0111 ns | 0.0104 ns |     - |     - |     - |         - |
| uuid_EqualsDifferentTypesValues | 0.8316 ns | 0.0017 ns | 0.0016 ns |     - |     - |     - |         - |
|                guid_GetHashCode | 0.4136 ns | 0.0015 ns | 0.0014 ns |     - |     - |     - |         - |
|                uuid_GetHashCode | 0.4384 ns | 0.0010 ns | 0.0009 ns |     - |     - |     - |         - |
|             guid_EqualsWithNull | 0.7627 ns | 0.0018 ns | 0.0015 ns |     - |     - |     - |         - |
|             uuid_EqualsWithNull | 0.6321 ns | 0.0025 ns | 0.0024 ns |     - |     - |     - |         - |

## Generator
|                 Method |      Mean |    Error |   StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|----------------------- |----------:|---------:|---------:|------:|------:|------:|----------:|
|               guid_New |  36.77 ns | 0.054 ns | 0.051 ns |     - |     - |     - |         - |
|      uuid_NewTimeBased | 109.81 ns | 0.184 ns | 0.172 ns |     - |     - |     - |         - |
| uuid_NewMySqlOptimized | 109.41 ns | 0.145 ns | 0.135 ns |     - |     - |     - |         - |

## Implemented interfaces
|                             Method |      Mean |     Error |    StdDev | Gen 0 | Gen 1 | Gen 2 | Allocated |
|----------------------------------- |----------:|----------:|----------:|------:|------:|------:|----------:|
|                    guid_EqualsSame | 1.0882 ns | 0.0063 ns | 0.0056 ns |     - |     - |     - |         - |
|                    uuid_EqualsSame | 0.4930 ns | 0.0036 ns | 0.0034 ns |     - |     - |     - |         - |
|      guid_CompareToSameValueObject | 4.6548 ns | 0.0204 ns | 0.0191 ns |     - |     - |     - |         - |
|      uuid_CompareToSameValueObject | 5.2834 ns | 0.0545 ns | 0.0483 ns |     - |     - |     - |         - |
|         guid_CompareTo_T_SameValue | 3.2991 ns | 0.0242 ns | 0.0226 ns |     - |     - |     - |         - |
|         uuid_CompareTo_T_SameValue | 4.2758 ns | 0.0241 ns | 0.0214 ns |     - |     - |     - |         - |
|               guid_EqualsDifferent | 0.6076 ns | 0.0024 ns | 0.0023 ns |     - |     - |     - |         - |
|               uuid_EqualsDifferent | 0.6294 ns | 0.0030 ns | 0.0027 ns |     - |     - |     - |         - |
| guid_CompareToDifferentValueObject | 1.3315 ns | 0.0073 ns | 0.0068 ns |     - |     - |     - |         - |
| uuid_CompareToDifferentValueObject | 1.3441 ns | 0.0015 ns | 0.0014 ns |     - |     - |     - |         - |
|    guid_CompareTo_T_DifferentValue | 0.8338 ns | 0.0016 ns | 0.0015 ns |     - |     - |     - |         - |
|    uuid_CompareTo_T_DifferentValue | 0.6286 ns | 0.0035 ns | 0.0033 ns |     - |     - |     - |         - |
|                 guid_CompareToNull | 0.5132 ns | 0.0032 ns | 0.0030 ns |     - |     - |     - |         - |
|                 uuid_CompareToNull | 0.8329 ns | 0.0020 ns | 0.0019 ns |     - |     - |     - |         - |

## Instance methods
|             Method |     Mean |     Error |    StdDev |  Gen 0 | Gen 1 | Gen 2 | Allocated |
|------------------- |---------:|----------:|----------:|-------:|------:|------:|----------:|
|   guid_ToByteArray | 4.763 ns | 0.0168 ns | 0.0157 ns | 0.0001 |     - |     - |      40 B |
|   uuid_ToByteArray | 4.966 ns | 0.0193 ns | 0.0171 ns | 0.0001 |     - |     - |      40 B |
| guid_TryWriteBytes | 1.607 ns | 0.0024 ns | 0.0021 ns |      - |     - |     - |         - |
| uuid_TryWriteBytes | 1.363 ns | 0.0009 ns | 0.0008 ns |      - |     - |     - |         - |