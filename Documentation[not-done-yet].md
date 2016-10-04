# Documentation
#### Contents:
* Random Generator
  1. [GetRandomBytes(uint)](#GetRandomBytes)
  2. [GetRandomString(uint, Encoding)](#GetRandomString)
* Random Utils
  1. Combinebytes(byte[][]);
  2. ByteArrayToInt(byte[4]);
  3. ByteArrayToHex(byte[];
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





