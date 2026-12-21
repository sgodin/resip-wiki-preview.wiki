# The Data class

`resip::Data` (`rutil/Data.hxx`) is reSIProcate's string class. It holds bytes, which may be binary, knows its length, and is not necessarily null terminated. It is named `Data` for historical reasons and is not reference counted.

## Basics

```cpp
resip::Data greeting("Hello");
resip::Data bytes(buffer, length);              // copies
std::string standard = greeting.c_str();

greeting.size();                                // number of bytes
greeting.empty();
greeting.data();                                // const char*, maybe not null terminated
greeting.c_str();                               // null terminated (copies if it has to)
greeting.lowercase();                           // in place; also uppercase()
```

Use `c_str` only where another interface needs a terminated string.

## Creating from other types

```cpp
resip::Data number(-75);                        // "-75"
resip::Data real(7.12345, resip::Data::TwoDigitPrecision);   // "7.12"
resip::Data flag(true);                         // "true"
resip::Data letter('a');                        // "a"
resip::Data copy(std::string("Hola"));
resip::Data text = resip::Data::from(uri);      // anything with operator<<
```

A `double` without a precision argument gets four decimal places, with trailing zeros omitted.

To build a string piece by piece, stream into it with `resip::DataStream` (`rutil/DataStream.hxx`), which is cheaper than repeated `Data::from`:

```cpp
resip::Data line;
{
   resip::DataStream stream(line);
   stream << "port " << 5060;
}                                               // flushed here
```

## Buffer ownership

A `Data` can use memory it does not own. This avoids copies; the parser relies on it.

| Mode | Who owns the buffer | May `Data` write to it? |
|---|---|---|
| `Share` | You | No: it copies on the first change |
| `Borrow` | You | Yes: it copies only if it must grow |
| `Take` | `Data`, which releases it with `delete[]` | Yes |

```cpp
char buffer[2048];
int bytes = static_cast<int>(fread(buffer, 1, sizeof(buffer), file));
resip::Data view(resip::Data::Share, buffer, bytes);              // no copy
resip::Data scratch(resip::Data::Borrow, buffer, bytes, sizeof(buffer));
resip::Data constant(resip::Data::Share, "text");
resip::Data owned(resip::Data::Take, new char[16], 16);
```

* A `Share` or `Borrow` `Data` **must not outlive the buffer**, and nothing else may change a shared buffer meanwhile.
* The length passed is the number of meaningful bytes. The four-argument form also gives the capacity.
* A buffer given with `Take` must come from `new char[]`.
* When a change needs more room, or writes to shared memory, `Data` allocates its own buffer, frees the old one only if it owned it, and is in `Take` mode from then on.

Short values do not use the heap: each `Data` has a 16-byte buffer of its own (`RESIP_DATA_LOCAL_SIZE`). That makes it larger than a `std::string`; if you need none of the above, `std::string` is a fine choice for your own data.

`reserve` allocates room in advance.

## Comparing and searching

```cpp
if (greeting == "hello") {}
if (resip::isEqualNoCase(greeting, "HELLO")) {}
if (greeting.prefix("he") && greeting.postfix("lo")) {}

resip::Data::size_type at = greeting.find("ll");
if (at != resip::Data::npos) {}
```

`<`, `<=`, `>`, `>=` work too, and `Data` can be a key in standard containers, including unordered ones.

## Changing

| Method | |
|---|---|
| `+`, `+=`, `append` | Concatenate |
| `substr(first, count)` | A copy of part |
| `truncate(length)` | Shorten |
| `replace(match, target)` | Replace occurrences; returns how many |
| `clear` | Empty |

## Encoding and conversion

| Method | |
|---|---|
| `hex`, `md5` | Hex text of the bytes; MD5 digest |
| `base64encode`, `base64decode` | Base64, with a URL-safe option |
| `urlEncoded`, `urlDecoded` | URL encoding |
| `charEncoded`, `charUnencoded`, `escaped` | SIP escaping and printable forms |
| `xmlCharDataEncode` | For XML text |
| `convertInt`, `convertSize`, `convertDouble`, `convertUInt64` | Text to number |
| `hash`, `caseInsensitivehash`, `Data::rawHash` | Hashes |
| `Data::fromFile` | The contents of a file |

`resip::Data::Empty` is a shared empty value.
