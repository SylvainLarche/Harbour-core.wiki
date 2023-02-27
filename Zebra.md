_**See sample in**_  
_Minigui\samples\advanced\HMG_Zebra_  
_and Minigui\samples\advanced\HaruPDF_

* **hb_zebra_create_codabar( `<cCode>, <nFlags>` ) ➜ hZebra** 
  
* **hb_zebra_create_code11( `<cCode>, <nFlags>` ) ➜ hZebra**  

* **hb_zebra_create_code128( `<cCode>, <nFlags>` ) ➜ hZebra**  

* **hb_zebra_create_code39( `<cCode>, <nFlags>` ) ➜ hZebra**  

* **hb_zebra_create_code93( `<cCode>, <nFlags>` ) ➜ hZebra**  

* **hb_zebra_create_datamatrix( `<cCode>, <nFlags>` ) ➜ hZebra**  

* **hb_zebra_create_ean13( `<cCode>, <nFlags>` ) ➜ hZebra** 
 
* **hb_zebra_create_ean8( `<cCode>, <nFlags>` ) ➜ hZebra**  

* **hb_zebra_create_itf( `<cCode>, <nFlags>` ) ➜ hZebra**  

* **hb_zebra_create_msi( `<cCode>, <nFlags>` ) ➜ hZebra**  

* **hb_zebra_create_pdf417( `<cCode>, <nFlags>` ) ➜ hZebra**  

* **hb_zebra_create_qrcode( `<cCode>, <nFlags>` ) ➜ hZebra**  

* **hb_zebra_create_upca( `<cCode>, <nFlags>` ) ➜ hZebra**  

* **hb_zebra_create_upce( `<cCode>, <nFlags>` ) ➜ hZebra**  

* **hb_zebra_destroy( `<hZebra>` ) ➜ NIL**  

* **hb_zebra_draw(`<hZebra> [, <bCodeBlock>] [, <nRow> ] [, <nCol> ] [, <nLineWidth> ] [, <nLineHeight> ]  
 [, <nFlags> ]`) ➜ ?**  
Draw Code using Handle of BarCode < hZebra > 


* **hb_zebra_getcode( `<hZebra>` ) ➜ cCode**  

* **hb_zebra_geterror( `<hZebra>` ) ➜ nError**  
   Returns 0 if no error