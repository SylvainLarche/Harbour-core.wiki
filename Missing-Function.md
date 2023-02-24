**hb_AnsiToOem( _< cAnsiText >_ ) ➜ cOemText**  
returns the name of day specified by <nDay>. Valid range [ 1 ... 7 ]. Returns empty string if <nDay> is out of valid range. RTE occurs if <nDay> is NIL (i.e. not passed).
Worth noting that the returned value is identical to that of CDoW() but the later accepts a date value as parameter.

**hb_AsciiIsAlpha() ➜ lIsAlpha**  
return if < cString > string is Alpha

**hb_AsciiIsDigit() ➜ lIsDigit**  
return if < cString > string is Digit

**hb_AsciiIsLower() ➜ lIslower**  
return if < cString > string is Lower

**hb_AsciiIsUpper() ➜ lIsUpper**  
return if < cString > string is Upper

**hb_AsciiLower() ➜ cLower**  
return Upper < cString > string Alpha

**hb_AsciiUpper() ➜ Upper**  
return if < cString > string is Upper

**hb_AsciiIsAlpha() ➜ lIsAlpha**  
return if < cString > string is Alpha

hb_cwd([<cNewDir>]) ➜ cCurrentDir|PrevDir
Get/Set the Current Working Directory.
If a <cNewDir> argument has been passed, the function attempts to set it as (current) working directory. Whether the new working directory setting was successful or not, can be checked either by using FError():

      cOldPath := hb_cwd( cNewPath )
      IF FError() != 0
         ? "Cannot set working directory to " + cNewPath
      ELSE
         ? "Working directory changed from " + cOldPath + " to " + cNewPath
      ENDIF

or by using hb_cwd() itself: 😉



