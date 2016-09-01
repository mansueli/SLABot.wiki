## We use two files in this software: 

 - Text file (UTF-8) with the cURL command ( extracted on Google Chrome).
 - Excel Workbook that has the following specifications

Excel File
=============
  B2 cell is the start tracking the date and all calculations will be based on it. 
  The first column (A) is used only to identify the corresponding hours. This is optional and can be blank although this usage is discouraged. 
  All the even cells in the rows 2 and 28 **must have the corresponding dates** to be tracked. 
### Examples Files

 - *[SLA_template(2002).xls](https://github.com/mansueli/SLABot/blob/master/input%20example/SLA_template(2002).xls)* is in the old Excel format
 - **[SLA_template.xlsx](https://github.com/mansueli/SLABot/blob/master/input%20example/SLA_template.xlsx)** is the new version which is now support in this version. 

CURL File
=============

The cURL must be exported with the Google Chrome software for best chances of success with the (cmd) option on Windows.
For other systems (MacOS / Linux) please export as cURL. 
The text file must be an ordinary UTF-8 encoded message i.e like the one you make in Notepad & save as UTF-8. 

Curl code example (Windows)  
> curl "https://mnfe.helpshift.com/xhr/search/?type=issue&page=1&view_id=mnfe_group_view_20160831124339653-022544dbefef4c6&view_type=group_view&is_mentions_view=false" -H "Cookie: hsfirstvisit=https"%"3A"%"2F"%"2Fwww.helpshift.com"%"2Fblog"%"2Fhelpshift-product-advanced-search"%"2F||1458740844551; _biz_dfsA="%"5B"%"5D; _biz_uid=4bd28633e0224a92de4553ff9ce96aa3; _biz_nA=1; _biz_pendingA="%"5B"%"22m"%"2Fipv"%"3F_biz_r"%"3D"%"26_biz_h"%"3D802059049"%"26_biz_u"%"3D4bd28633e0224a92de4553ff9ce96aa3"%"26_biz_s"%"3D2bf7eb"%"26_biz_l"%"3Dhttps"%"253A"%"252F"%"252Fwww.helpshift.com"%"252F"%"26_biz_t"%"3D1461691505450"%"26_biz_i"%"3DHelpshift"%"2520-"%"2520Mobile"%"2520Customer"%"2520Service"%"2520Software"%"2520and"%"2520In-app"%"2520Help"%"2520Desk"%"26_biz_n"%"3D0"%"26rnd"%"3D59161"%"22"%"5D; __hs=LKIRktTGI7yS5xqULIOH6up"%"2BtKZP3nDtSsIUoVb92vVf6VymGVAENL8iP0DZVyuq4nfXGrY4GJzkscKaoyPZOVJNf2mUYvIc2BShokm62LNRHrAvxRvNmpvrCzDENSRd"%"2FxfyYmFTfM3SsibfogWw"%"2FX7xa7HOjNUsZSlB5Ljf2aPPF8VtiJVMf"%"2Bj1E1PNlk17JmAPs8H4THcU73ZMevtw"%"2BzsICh"%"2FL43AfOCDlQPakYp8"%"3D--TlSTyuazOt84V3Zme6H7ywwyT6rFjzXTh3vo0OdYf1o"%"3D; __ar_v4="%"7C6CNY643Q7FG5XKYSRR2WFI"%"3A20160830"%"3A1"%"7CBVVRSZCXXRE7JL6IT35MTM"%"3A20160830"%"3A1"%"7CHESGRDHOLBGLVGCNKMVFAP"%"3A20160830"%"3A1; __distillery=v20150227_1fdead1e-c04e-45bb-a39f-b64fae523937; __utma=148167982.980662971.1458740841.1472648181.1472648181.1; __utmz=148167982.1472648181.1.1.utmcsr=(direct)|utmccn=(direct)|utmcmd=(none); _ga=GA1.2.980662971.1458740841; __hstc=88263556.1263d157e3251c8e64cee28f316b6fbb.1458740844553.1468262362665.1472646805810.4; hubspotutk=1263d157e3251c8e64cee28f316b6fbb; _dc_gtm_UA-33692972-1=1; _csrf_support_token=lo-pz6EZxHBiAbukucqStraCeUGGAs4owm2ENrTsOhU; _ga=GA1.3.980662971.1458740841; _gat_UA-33692972-1=1; _csrf_token=22sfwYrWGVt6_PavlHkrK6pVOtGImzH25AxJiWYQoKo" -H "Accept-Encoding: gzip, deflate, sdch, br" -H "Accept-Language: en-US,en;q=0.8,pt-BR;q=0.6,pt;q=0.4,da;q=0.2,de-DE;q=0.2,de;q=0.2,es;q=0.2" -H "User-Agent: Mozilla/5.0 (Windows NT 6.3; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/52.0.2743.116 Safari/537.36" -H "Accept: */*" -H "Referer: https://mnfe.helpshift.com/admin/issues/" -H "X-Requested-With: XMLHttpRequest" -H "Connection: keep-alive" --compressed
