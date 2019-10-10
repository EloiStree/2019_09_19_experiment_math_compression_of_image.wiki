## Math compression of a image o_O ?   
_what the fuck are your talking about ? You will probably ask_  

I am currently working on the compression of a huge number to super short math equations.  
(PS: I am a game creator and not a mathematician)  

Can't sleep well since weeks because I wondering why we don't use A^B+C variant (or other) to compress images and information.

My utopia goal is to compress an number of 4.600.000 digit by using the less possible combination of A^B+C formula created from the GPU of the computer. Basically I try to do that because it would allows to store/stream small image under ( <100 character) without lost of quality of it at 30 fps through the Wifi and without killing the bandwidth.

My realistic goal is to compress a 200 digit to <5 character under 5 ms  

PS: To do that I already created the "Base Chinais" If you want to use it :  
- https://github.com/EloiStree/2019_09_19_MathCompressionOfImage/wiki/SouthChinais  
- https://gitlab.com/eloistree/2019_09_06_UnicodeBasedId  

Base(Chinais) 䶯 = 38727  
It allows to transform 2307^200+32450 in 碸^災+㔩  
If you try to use is raw to compress BigInteger the base Chinais offert 4-4.5x of
compression:  
1413546486463454579816416416416462324833676542  
4钉澻둲觋㷬乮䄠櫡䒤갱  

So now I need to compress <200 digit to 9999^9999+99999999  
If you have any idea or alternative to A^B+C feel free to warn me.  
I am spending lot's of time on it. Experimenting through Unity3D.  

I am not sure what I am doing is possible...   
But welcome on this wiki where I try to do it.  

Find me on Discord if you want to talk about it.  
https://eloistree.page.link/discord  

---------------------------------------------
# Reminder
## Max Lenght in C# 
Type | Max Value  | Length
:- | -:| :-
Byte |  255   | 3
Short |  32767  | 5  
Integer |  2147483647    | 10
Long |  9223372036854775807    | 19
SByte |  127    | 3
UShort |  65535    | 5
UInt |  4294967295    | 10
SLong |  18446744073709551615    | 20
Float |  3,402823E+38    | 7/Nan
Double |  1,79769313486232E+308    | 15/Nan
Decimal |  79228162514264337593543950335  | 29
``` cs 
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

//https://www.programiz.com/csharp-programming/variables-primitive-data-types
public class MaxLenghtCSharp : MonoBehaviour
{
    public byte m_byte= byte.MaxValue;
    public short m_short= short.MaxValue;
    public int m_integer=int.MaxValue;
    public long m_long= long.MaxValue;

    public sbyte m_sbyte = sbyte.MaxValue;
    public ushort m_ushort = ushort.MaxValue;
    public uint m_uint= uint.MaxValue;
    public ulong m_slong = ulong.MaxValue;

    public float m_float = float.MaxValue;
    public double m_double = double.MaxValue;
    public decimal m_decimal = decimal.MaxValue;
    [TextArea(0,30)]
    public string m_copyPast;

    private void Reset()
    {
        m_copyPast = "";
        m_copyPast += "\nByte:\t "+ m_byte;
        m_copyPast += "\nShort:\t " + m_short;
        m_copyPast += "\nInteger:\t " + m_integer;
        m_copyPast += "\nLong:\t " + m_long;
        m_copyPast += "\nSByte:\t " + m_sbyte;
        m_copyPast += "\nUShort:\t " + m_ushort;
        m_copyPast += "\nUInt:\t " + m_uint;
        m_copyPast += "\nSLong:\t " + m_slong;
        m_copyPast += "\nFloat:\t " + m_float;
        m_copyPast += "\nDouble:\t " + m_double;
        m_copyPast += "\nDecimal:\t " + m_decimal;
    }
}

```

