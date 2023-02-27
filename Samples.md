## **File reading using TFileRead Class  **

    cFile := "UPCSPEC.CSV"
    oFile := TFileRead():New( cFile )
    oFile:Open()
      
    IF oFile:Error()
       MsgStop( oFile:ErrorMsg( "FILEREAD: " ), "ERROR" )
      
    ELSE    
       
         nLine := 0
         DO WHILE oFile:MoreToRead()
             
             // READ 1 LINE OF THE CSV FILE         
             cLine := HB_Utf8ToStr( oFile:ReadLine() )
             
             aAdd( baUPCSpecial, cLine )
             LogInfo( "  " + cLine + CRLF )
             
             nLine++
         ENDDO 
             
         oFile:Close()
    ENDIF