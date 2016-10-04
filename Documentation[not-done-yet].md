# Documentation
#### Contents:
* Random Generator
  1. [GetRandomBytes(uint) -> byte[]](#GetRandomBytes)
  2. [GetRandomString(uint, Encoding) -> string](#GetRandomString)
* Random Utils
  1. [Combinebytes(byte[][]) -> byte[]](#Combinebytes)
  2. [ByteArrayToInt(byte[4]) -> int](#ByteArrayToInt)
  3. [ByteArrayToHex(byte[]) -> string](#ByteArrayToHex)
  4. ByteArrayToString(byte[]);
  5. InefficientRandomInt(int.MinValue, int.MaxValue);
  6. EfficientRandomInt(int.MinValue, int.MaxValue);
* Random Constants
  1. None

## Random Generator
### <a name="GetRandomBytes"></a> byte[] GetRandomBytes(uint)
**Output(s):** 
* array of random bytes

**Argument(s):**
* Uint(32) for the amount of random bytes it should return

**Info**
* Might have a slight overhead compared for certain tasks (See last Array.Resize in the function) 

### <a name="GetRandomString"></a> string GetRandomString(uint, Encoding)
**Output(s):** 
* string with the selected options

**Argument(s):**
* Uint(32) for the amount of characters
* System.Text.Encoding type

**Info**
* Supported Encodings(by default): UTF-8, Unicode(UTF-16, LittleEndian/BigEndian)
* Uses "GetRandomBytes" and converts it to the selected Encoding

## Random Utils
### <a name="Combinebytes"></a> byte[] Combinebyte(byte[][])
**Output(s):** 
* byte array containing all values of the input

**Argument(s):**
* byte-array array or a 2-dimensional array

**Info**
* Mostly used internally

### <a name="ByteArrayToInt"></a> int ByteArrayToInt(byte[4])
**Output(s):** 
* Int32 from 4 bytes

**Argument(s):**
* (as of writing) the function only accepts a byte-array containing 4 bytes

**Info**
* Used more as a demo than an actual function

### <a name="ByteArrayToHex"></a> string ByteArrayToHex(byte[])
**Output(s):** 
* string using mask 0-9|a-f

**Argument(s):**
* byte array any length, string-length equals byte-array-length

**Info**
* Used in specific situations like color spaces
* Not internally used, more as a demo






