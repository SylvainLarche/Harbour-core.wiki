_**See sample in**_  
_Minigui\samples\advanced\HMG_Zebra_  
_and Minigui\samples\advanced\HaruPDF_

* **hb_zebra_create_codabar( _< cCode >, < nFlags >_ ) ➜ hZebra** 
  
* **hb_zebra_create_code11( _< cCode >, < nFlags >_ ) ➜ hZebra**  

* **hb_zebra_create_code128( _< cCode >, < nFlags >_ ) ➜ hZebra**  

* **hb_zebra_create_code39( _< cCode >, < nFlags >_ ) ➜ hZebra**  

* **hb_zebra_create_code93( _< cCode >, < nFlags >_ ) ➜ hZebra**  

* **hb_zebra_create_datamatrix( _< cCode >, < nFlags >_ ) ➜ hZebra**  

* **hb_zebra_create_ean13( _< cCode >, < nFlags >_ ) ➜ hZebra** 
 
* **hb_zebra_create_ean8( _< cCode >, < nFlags >_ ) ➜ hZebra**  

* **hb_zebra_create_itf( _< cCode >, < nFlags >_ ) ➜ hZebra**  

* **hb_zebra_create_msi( _< cCode >, < nFlags >_ ) ➜ hZebra**  

* **hb_zebra_create_pdf417( _< cCode >, < nFlags >_ ) ➜ hZebra**  

* **hb_zebra_create_qrcode( _< cCode >, < nFlags >_ ) ➜ hZebra**  

* **hb_zebra_create_upca( _< cCode >, < nFlags >_ ) ➜ hZebra**  

* **hb_zebra_create_upce( _< cCode >, < nFlags >_ ) ➜ hZebra**  

* **hb_zebra_destroy() ➜**  

* **hb_zebra_draw( _< hZebra >, < bCodeBlock >, < nRow >, < nCol >, < nLineWidth >, < nLineHeight >, < nFlags > _ ) ➜**  
Draw Code using Handle of BarCode <hZebra> 


* **hb_zebra_getcode( _< hZebra >_ ) ➜ cCode**  

* **hb_zebra_geterror( _< hZebra >_ ) ➜ nError**  
   Returns 0 if no error