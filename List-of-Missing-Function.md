# **Miscellaneous Function**  

* **hb_AnsiToOem( _< cAnsiText >_ ) ➜ cOemText**  
returns the tranlated ANSI Text into OEM Text.

* **hb_OEMToANSI( _< cOEMText >_ )  ➜ cANSIText**  
returns the tranlated OEM Text into ANSI Text.

* **hb_AsciiIsAlpha() ➜ lIsAlpha**  
return if < cString > string is Alpha

* **hb_AsciiIsDigit() ➜ lIsDigit**  
return if < cString > string is Digit

* **hb_AsciiIsLower() ➜ lIslower**  
return if < cString > string is Lower

* **hb_AsciiIsUpper() ➜ lIsUpper**  
return if < cString > string is Upper

* **hb_AsciiLower() ➜ cLower**  
return Upper < cString > string Alpha

* **hb_AsciiUpper() ➜ Upper**  
return if < cString > string is Upper

* **hb_AsciiIsAlpha() ➜ lIsAlpha**  
return if < cString > string is Alpha

* **hb_ClrArea() ➜ ?**

* **hb_ColorToN() ➜ ?**

    This is a test for code section  
    with multiple lines  
    see if it works  

* **hb_DisableWaitLocks()  ➜ ?**
* **hb_DynCall()  ➜ ?**
* **hb_FIsDevice()  ➜ ?**
* **hb_FLink()  ➜ ?**
* **hb_FLinkRead()  ➜ ?**
* **hb_FLinkSym()  ➜ ?**
* **hb_FSetDevMode()  ➜ ?**
* **hb_gfxPrimitive()  ➜ ?**
* **hb_gfxText()  ➜ ?**

# **HMAC Function**  

* **hb_HMAC_SHA1()  ➜ ?**
* **hb_HMAC_SHA224()  ➜ ?**
* **hb_HMAC_SHA256()  ➜ ?**
* **hb_HMAC_SHA384()  ➜ ?**
* **hb_HMAC_SHA512()  ➜ ?**

# **i18n Function** 
* **hb_i18n_AddText()  ➜ ?**
* **hb_i18n_Check()  ➜ ?**
* **hb_i18n_Codepage()  ➜ ?**
* **hb_i18n_Create()  ➜ ?**
* **hb_i18n_Description()  ➜ ?**
* **hb_i18n_gettext()  ➜ ?**
* **hb_i18n_gettext_strict()  ➜ ?**
* **hb_i18n_HeaderSize()  ➜ ?**
* **hb_i18n_LoadPOT()  ➜ ?**
* **hb_i18n_ngettext()  ➜ ?**
* **hb_i18n_ngettext_strict() ➜ ?**
* **hb_i18n_PluralForm()  ➜ ?**
* **hb_i18n_RestoreTable()  ➜ ?**
* **hb_i18n_SavePOT()  ➜ ?**
* **hb_i18n_SaveTable()  ➜ ?**
* **hb_i18n_Set()  ➜ ?**  

# **LPP Function (Length Prefix Protocol)**

* **hb_lppCreate()  ➜ ?**  
* **hb_lppDestroy()  ➜ ?**  
* **hb_lppError()  ➜ ?**  
* **hb_lppRecv()  ➜ ?**  
* **hb_lppRecvLen()  ➜ ?**  
* **hb_lppSend()  ➜ ?**  
* **hb_lppSendLen()  ➜ ?**  
* **hb_lppSetLimit()  ➜ ?**  

hb_lppCreate( hSocket ) --> hLPP

hb_lppDestroy( hNSTP )
    Destroys only LPP related structures. Socket remains open and
    it is possible to continue data transfers using hb_socket*()
    functions.

hb_lppError( hLPP ) --> nError
    nError value is compatible with Harbour socket error API,
    the only new error code (until now) is HB_LPP_ERROR_TOOLARGE

hb_lppSetLimit( hLPP, nLimit )
    Sets size limit for receiving data. Sending 4 bytes containing
    large 32-bit value makes receiving application to allocate a
    large memory block for storage of data to be received. It is very
    easy to crash  application (or system) using such protocol and
    logic. hb_lppSetLimit() helps to protect against such attacks.
    On hb_lppCreate() limit is set to 1024 bytes. This is enough
    for server/client authentication. After successful
    authentication server can increase size limit and large LPP
    packets can be used.

hb_lppSend( hLPP, cBuf [, nTimeout = FOREVER ] ) --> lSuccess  

hb_lppRecv( hLPP, @cBuf [, nTimeout = FOREVER ] ) --> lSuccess  

hb_lppSendLen( hLPP ) --> nBytesSent  
    Useful for drawing progress bars, etc.

hb_lppRecvLen( hLPP ) --> nBytesReceived  
    Useful for drawing progress bars, etc.

# **Other Function**

* **hb_matherBlock()  ➜ ?**  
* **hb_matherMode()  ➜ ?**  
* **hb_MGetBounds()  ➜ ?**  
* **hb_MilliSeconds()  ➜ ?**  
* **hb_MMiddleDown()  ➜ ?**  
* **hb_mutexQueueInfo()  ➜ ?**  
* **hb_NToColor()  ➜ ?**  
* **hb_PopupMenu()  ➜ ?**  
* **hb_rddGetTempAlias()  ➜ ?**  
* **hb_FAtEof()  ➜ ?**  
* **hb_FGoBottom()  ➜ ?**  
* **hb_FGoto()  ➜ ?**  
* **hb_FGoTop()  ➜ ?**  
* **hb_FInfo()  ➜ ?**  
* **hb_FLastRec()  ➜ ?**  
* **hb_FReadAndSkip()  ➜ ?**  
* **hb_FReadLn()  ➜ ?**  
* **hb_FRecNo()  ➜ ?**  
* **hb_FSelect()  ➜ ?**  
* **hb_FSkip()  ➜ ?**  
* **hb_FUse()  ➜ ?**  

# **Inet Function**
* **hb_inetConnect()  ➜ ?**  
* **hb_inetConnectIP()  ➜ ?**  
* **hb_inetCRLF()  ➜ ?**  
* **hb_inetDataReady()  ➜ ?**  
* **hb_inetDGram()  ➜ ?**  
* **hb_inetDGramBind()  ➜ ?**  
* **hb_inetDGramRecv()  ➜ ?**  
* **hb_inetDGramSend()  ➜ ?**  
* **hb_inetGetAlias()  ➜ ?**  
* **hb_inetGetHosts()  ➜ ?**  
* **hb_inetSetRcvBufSize()  ➜ ?**  
* **hb_inetSetSndBufSize()  ➜ ?**  

# **Ord\* Function**  

* **ordBagClear()  ➜ ?**  
* **ordBagExt()  ➜ ?**  
* **ordBagName()  ➜ ?**  
* **ordCustom()  ➜ ?**  
* **ordFindRec()  ➜ ?**  
* **ordFor()  ➜ ?**  
* **ordScope()  ➜ ?**  

# **Tracing Function**  

* **hb_traceFile()  ➜ ?**  
* **hb_traceFlush()  ➜ ?**  
* **hb_traceLevel()  ➜ ?**  
* **hb_traceLog()  ➜ ?**  
* **hb_traceLogAt()  ➜ ?**  
* **hb_traceLogLevel()  ➜ ?**  
* **hb_traceMode()  ➜ ?**  
* **hb_traceState()  ➜ ?**  
* **hb_traceString()  ➜ ?**  

# **Hash Function**  

* **hb_HSetAutoAdd()  ➜ ?**  
* **hb_HSetBinary()  ➜ ?**  
* **hb_HSetCaseMatch()  ➜ ?**  
* **hb_HSetOrder()  ➜ ?**  
