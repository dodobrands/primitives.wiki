# How to run benchmarks

```bash
cd ./src/Dodo.Primitives.Benchmarks
dotnet publish -c Release
cd ./bin/Release/net7.0/publish
dotnet Dodo.Primitives.Benchmarks.dll
```

# Benchmark results

```
BenchmarkDotNet=v0.13.2, OS=Windows 11 (10.0.22621.755)
AMD Ryzen 9 7950X, 1 CPU, 32 logical and 16 physical cores
.NET SDK=7.0.100
  [Host]     : .NET 7.0.0 (7.0.22.51805), X64 RyuJIT AVX2
  Job-UCZQWT : .NET 7.0.0 (7.0.22.51805), X64 RyuJIT AVX2

Server=True
```

**1ns = 1s / 1 000 000 000**

## ToString

| Method          |     Mean |    Error |   StdDev |  Gen 0 | Allocated |
| --------------- | -------: | -------: | -------: | -----: | --------: |
| guid_ToString_N | 15.25 ns | 0.323 ns | 0.302 ns | 0.0001 |      88 B |
| uuid_ToString_N | 10.45 ns | 0.085 ns | 0.076 ns | 0.0001 |      88 B |
| guid_ToString_D | 15.36 ns | 0.205 ns | 0.171 ns | 0.0002 |      96 B |
| uuid_ToString_D | 11.96 ns | 0.175 ns | 0.164 ns | 0.0002 |      96 B |
| guid_ToString_B | 16.64 ns | 0.269 ns | 0.252 ns | 0.0002 |     104 B |
| uuid_ToString_B | 14.89 ns | 0.326 ns | 0.320 ns | 0.0002 |     104 B |
| guid_ToString_P | 16.95 ns | 0.251 ns | 0.234 ns | 0.0002 |     104 B |
| uuid_ToString_P | 15.09 ns | 0.329 ns | 0.323 ns | 0.0002 |     104 B |
| guid_ToString_X | 23.14 ns | 0.354 ns | 0.331 ns | 0.0003 |     160 B |
| uuid_ToString_X | 17.29 ns | 0.370 ns | 0.396 ns | 0.0003 |     160 B |

## TryParse

| Method          |      Mean |     Error |    StdDev | Allocated |
| --------------- | --------: | --------: | --------: | --------: |
| guid_TryParse_N | 23.645 ns | 0.0585 ns | 0.0489 ns |         - |
| uuid_TryParse_N | 10.063 ns | 0.0167 ns | 0.0157 ns |         - |
| guid_TryParse_D | 26.749 ns | 0.0469 ns | 0.0392 ns |         - |
| uuid_TryParse_D | 10.752 ns | 0.0123 ns | 0.0102 ns |         - |
| guid_TryParse_B | 21.026 ns | 0.0441 ns | 0.0368 ns |         - |
| uuid_TryParse_B | 11.016 ns | 0.0239 ns | 0.0200 ns |         - |
| guid_TryParse_P | 27.442 ns | 0.0415 ns | 0.0388 ns |         - |
| uuid_TryParse_P |  8.078 ns | 0.0151 ns | 0.0126 ns |         - |
| guid_TryParse_X | 80.103 ns | 0.3367 ns | 0.2812 ns |         - |
| uuid_TryParse_X | 14.208 ns | 0.1256 ns | 0.0981 ns |         - |

## Ctor

| Method                |      Mean |     Error |    StdDev | Allocated |
| --------------------- | --------: | --------: | --------: | --------: |
| guid_CtorByteArray    | 0.5268 ns | 0.0022 ns | 0.0020 ns |         - |
| uuid_CtorByteArray    | 1.1356 ns | 0.0037 ns | 0.0035 ns |         - |
| guid_CtorReadOnlySpan | 1.3643 ns | 0.0020 ns | 0.0017 ns |         - |
| uuid_CtorReadOnlySpan | 0.0097 ns | 0.0001 ns | 0.0001 ns |         - |

## Overrides

| Method                          |      Mean |     Error |    StdDev |    Median | Allocated |
| ------------------------------- | --------: | --------: | --------: | --------: | --------: |
| guid_EqualsWithSameValueObject  | 0.9077 ns | 0.0026 ns | 0.0024 ns | 0.9083 ns |         - |
| uuid_EqualsWithSameValueObject  | 0.5610 ns | 0.0065 ns | 0.0061 ns | 0.5584 ns |         - |
| guid_EqualsDifferentTypesValues | 0.1817 ns | 0.0011 ns | 0.0010 ns | 0.1818 ns |         - |
| uuid_EqualsDifferentTypesValues | 0.3674 ns | 0.0061 ns | 0.0057 ns | 0.3707 ns |         - |
| guid_GetHashCode                | 0.0826 ns | 0.0034 ns | 0.0032 ns | 0.0838 ns |         - |
| uuid_GetHashCode                | 0.2038 ns | 0.0013 ns | 0.0010 ns | 0.2040 ns |         - |
| guid_EqualsWithNull             | 0.0010 ns | 0.0020 ns | 0.0019 ns | 0.0000 ns |         - |
| uuid_EqualsWithNull             | 0.8771 ns | 0.0065 ns | 0.0060 ns | 0.8785 ns |         - |

## Generator

| Method                 |     Mean |    Error |   StdDev | Allocated |
| ---------------------- | -------: | -------: | -------: | --------: |
| guid_New               | 29.09 ns | 0.064 ns | 0.060 ns |         - |
| uuid_NewTimeBased      | 58.41 ns | 0.057 ns | 0.048 ns |         - |
| uuid_NewMySqlOptimized | 58.53 ns | 0.030 ns | 0.023 ns |         - |

## Implemented interfaces

| Method                             |      Mean |     Error |    StdDev | Allocated |
| ---------------------------------- | --------: | --------: | --------: | --------: |
| guid_EqualsSame                    | 0.7628 ns | 0.0046 ns | 0.0043 ns |         - |
| uuid_EqualsSame                    | 0.1036 ns | 0.0025 ns | 0.0023 ns |         - |
| guid_CompareToSameValueObject      | 3.2188 ns | 0.0134 ns | 0.0125 ns |         - |
| uuid_CompareToSameValueObject      | 4.1791 ns | 0.0070 ns | 0.0066 ns |         - |
| guid_CompareTo_T_SameValue         | 2.4359 ns | 0.0063 ns | 0.0059 ns |         - |
| uuid_CompareTo_T_SameValue         | 3.4821 ns | 0.0316 ns | 0.0295 ns |         - |
| guid_EqualsDifferent               | 0.7597 ns | 0.0023 ns | 0.0019 ns |         - |
| uuid_EqualsDifferent               | 0.0940 ns | 0.0020 ns | 0.0017 ns |         - |
| guid_CompareToDifferentValueObject | 1.1093 ns | 0.0036 ns | 0.0033 ns |         - |
| uuid_CompareToDifferentValueObject | 0.7558 ns | 0.0034 ns | 0.0030 ns |         - |
| guid_CompareTo_T_DifferentValue    | 0.3614 ns | 0.0013 ns | 0.0012 ns |         - |
| uuid_CompareTo_T_DifferentValue    | 0.3743 ns | 0.0014 ns | 0.0013 ns |         - |
| guid_CompareToNull                 | 0.2144 ns | 0.0013 ns | 0.0012 ns |         - |
| uuid_CompareToNull                 | 0.1943 ns | 0.0020 ns | 0.0018 ns |         - |

## Instance methods

| Method             |      Mean |     Error |    StdDev |   Gen0 | Allocated |
| ------------------ | --------: | --------: | --------: | -----: | --------: |
| guid_ToByteArray   | 4.6915 ns | 0.0470 ns | 0.0440 ns | 0.0001 |      40 B |
| uuid_ToByteArray   | 3.3547 ns | 0.1020 ns | 0.0954 ns | 0.0001 |      40 B |
| guid_TryWriteBytes | 0.1711 ns | 0.0003 ns | 0.0002 ns |      - |         - |
| uuid_TryWriteBytes | 0.1707 ns | 0.0002 ns | 0.0002 ns |      - |         - |
