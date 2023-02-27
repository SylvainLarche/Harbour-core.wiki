## Reading File in UTF8 format using TFileRead Class
    LOCAL cFile AS STRING := "UPCSPEC.CSV"
    LOCAL oFile AS OBJECT
    LOCAL nLine AS NUMERIC 
    LOCAL a

    oFile := TFileRead():New( cFile )
    oFile:Open()
      
    IF oFile:Error()
       MsgStop( oFile:ErrorMsg( "FILEREAD: " ), "ERROR" )
      
    ELSE    
       
         nLine := 0
         DO WHILE oFile:MoreToRead()
             
             // READ 1 LINE OF THE CSV FILE         
             cLine := HB_Utf8ToStr( oFile:ReadLine() )
             
             aAdd( aResult, cLine )
             
             nLine++
         ENDDO 
             
         oFile:Close()
    ENDIF

    MsgInfo( "Number of line in CSV is " + AllTrim( Str( nLine, 8, 0 ) )

## Another example