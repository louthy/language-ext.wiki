## Overview

A set of string parse functions that instead of using `out` return an `Option<T>`

### Examples

```C#
    int value1 = parseInt("123").Failure(() => 0);

    int value2 = failure(parseInt("123"), () => 0);

    int value3 = parseInt("123").Failure(0);

    int value4 = failure(parseInt("123"), 0);

    parseInt("123").Match(
        Some: UseTheInteger,
        None: () => failwith<int>("Not an integer")
        );

    match( parseInt("123"),
        Some: UseTheInteger,
        None: () => failwith<int>("Not an integer")
    );
```

## convert

`Option<T> convert<T>(string text)`

#### Description
Attempts to convert the `text` input to a type of `T`

## parseLong
`Option<long> parseLong(string value)`
#### Description
Attempts to convert the `value` input to a type of `long`.  Returns `None` if the parse fails.

## parseInt
`Option<int> parseInt(string value)`
#### Description
Attempts to convert the `value` input to a type of `int`.  Returns `None` if the parse fails.

## parseShort
`Option<short> parseShort(string value)`
#### Description
Attempts to convert the `value` input to a type of `short`.  Returns `None` if the parse fails.

## parseChar
`Option<char> parseChar(string value)`
#### Description
Attempts to convert the `value` input to a type of `char`.  Returns `None` if the parse fails.

## parseByte
`Option<byte> parseByte(string value)`
#### Description
Attempts to convert the `value` input to a type of `byte`.  Returns `None` if the parse fails.

## parseULong
`Option<ulong> parseULong(string value)`
#### Description
Attempts to convert the `value` input to a type of `ulong`.  Returns `None` if the parse fails.

## parseUInt
`Option<uint> parseUInt(string value)`
#### Description
Attempts to convert the `value` input to a type of `uint`.  Returns `None` if the parse fails.

## parseUShort
`Option<ushort> parseUShort(string value)`
#### Description
Attempts to convert the `value` input to a type of `ushort`.  Returns `None` if the parse fails.

## parseFloat
`Option<float> parseFloat(string value)`
#### Description
Attempts to convert the `value` input to a type of `float`.  Returns `None` if the parse fails.

## parseDouble
`Option<float> parseDouble(string value)`
#### Description
Attempts to convert the `value` input to a type of `double`.  Returns `None` if the parse fails.

## parseDecimal
`Option<decimal> parseDecimal(string value)`
#### Description
Attempts to convert the `value` input to a type of `decimal`.  Returns `None` if the parse fails.

## parseBool
`Option<bool> parseBool(string value)`
#### Description
Attempts to convert the `value` input to a type of `bool`.  Returns `None` if the parse fails.

## parseGuid
`Option<Guid> parseGuid(string value)`
#### Description
Attempts to convert the `value` input to a type of `Guid`.  Returns `None` if the parse fails.

## parseDateTime
`Option<DateTime> parseDateTime(string value)`
#### Description
Attempts to convert the `value` input to a type of `DateTime`.  Returns `None` if the parse fails.

