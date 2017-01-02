# Other useful and inspiring implementations and documents

For the purpose of implementing CsBenc I read a lot of code to see how people have dealt with the problem. These are some of the documents and sources I've gone through.

## Base58

* [Bitcoin Base58](https://github.com/bitcoin/bitcoin/blob/master/src/base58.cpp) - Original Bitcoin C++ implementation of the Base58 algorithm. Apart from the encoding, there's also some code to work with Bitcoin addresses. Theses are the [test cases](https://github.com/bitcoin/bitcoin/blob/master/src/test/data/base58_encode_decode.json).
* [Base58Check encoding](https://en.bitcoin.it/wiki/Base58Check_encoding) - Wiki describing the Bitcoin version of the Base58 algorithm used to encode Bitcoin addresses.
* [libbase58](https://github.com/luke-jr/libbase58) - A C implementation of the Bitcoin's Base58 algorithm, quite complete.
* [Base58 in Perl](http://lenschulwitz.com/b58/base58perl.txt) - PERL also needs some love... It's basically a port of the C++ version.
* [Base58 in C#](https://gist.github.com/CodesInChaos/3175971) - An implementation of the Bitcoin algorithm in C# and a [library](https://github.com/adamcaudill/Base58Check) based on that Gist.
* [Base58 Encode, Decode and Validate](http://www.lenschulwitz.com/base58) - An online tool for Base58 encodings.

## Base64 - Base32 - Base16

* [RFC 4648](https://tools.ietf.org/html/rfc4648) - This RFC describes the Base64 algorithm and the not so used but also interesting Base32 and Base16. A comprehensive description.
* [.NET Core convert.cs](https://source.dot.net/#System.Private.CoreLib/src/System/Convert.cs,2152) - This class contains the methods to convert from and to Base64 with some cool optimizations. Worth reading. And it's MIT license.
* [Crockford's Base32](http://crockford.com/wrmg/base32.html) - This is a Base32 encoding proposed by Douglas Crockford to encode numbers in a human *readable* format.
* [Crockford's Base32 in Java](http://stackoverflow.com/a/22385614/58791) - An example implementation of the algorithm in Java
* [Crockford's Base32 in Python](https://github.com/jbittel/base32-crockford) - Python is everywhere.
* [Base32 in Javascript](https://github.com/agnoster/base32-js) - A Base32 implementation inspired in Crockford's.

## ASCII85

* [Ascii85](https://en.wikipedia.org/wiki/Ascii85) - Wikipedia article on this particular encoding and history.
* [Ascii85 in C#](https://github.com/coding-horror/ascii85/blob/master/Ascii85ConsoleSolution/Ascii85.cs) - Made some years ago by Jeff Atwood as an exercise. This is the Adobe variant.
* [encode85.c](http://www.stillhq.com/svn/trunk/ascii85/encode85.c) - The original -I think- C implementation of the ASCII85 algorithm (the original one, not Adobe variant). Also, the corresponding [decode85.c](http://www.stillhq.com/svn/trunk/ascii85/decode85.c).
* [Ascii85 tests](https://github.com/tcltk/tcllib/blob/master/modules/base64/ascii85.test) - Some Ascii85 tests used by the TCL encoder implementation. The Adobe version.
* [ascii85.go](https://golang.org/src/encoding/ascii85/ascii85.go) - Go has everything. This is the Adobe version. And has as well some [tests](https://github.com/golang/go/blob/master/src/encoding/ascii85/ascii85_test.go).

## General libraries

* [SimpleBase](https://github.com/ssg/SimpleBase) - A .NET library to encode/decode Base16, Base32 and Base58
* [BaseN Encoder/Decoder](https://github.com/mklemm/base-n-codec-net) - A .NET library that implements several encodings/decodings (Base32, Base36, Base52, Base62, Base64, Base85, Base91, Base94, Base98) and allows custom dictionaries with arbitrary bases.
* [basen.go](https://github.com/cmars/basen) - Arbitrary base encoding in Go. Concise and easy to read.
* [BaseNcoding](https://github.com/KvanTTT/BaseNcoding) - .NET encoding with base32, base85, base128 and others. It's quite interesting because describes the algorithm to find the optimal block size of the destination encoding (many other encodings use some magic number from the equations shown here). Also has some *exotic* encodings like Base1024 or Base4096 and arbitrary base encodings with custom dictionaries.



## Misc

* [List of binary to text encoding standards](https://en.wikipedia.org/wiki/Binary-to-text_encoding#Encoding_standards) - Well, it's Wikipedia.
* [Converting numbers from arbitary bases](http://wiki.tcl.tk/1067) - Some TCL implementations of arbitrary base converters.