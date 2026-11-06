# Reverse Engineering Values (WCM-COM)

This is an experimental evidence table extracted from the original WCM-COM
WebUI. It is intended for protocol research, not as a list of supported Home
Assistant entities. Rows can be incomplete, model-specific or ambiguous until
verified against hardware and the surrounding WebUI page.

Before implementing a row, verify its page, parameter ID, bus, module type,
request group, conversion and WTC-G/WTC-OB applicability. The integration code
and tests are the source of truth for supported behavior.

Total: **138** entries.

|script|P|text_id|word_keys|bezeichnung|dom_id|weishaupt_id|unit|method|coco_address|
|---|---|---|---|---|---|---|---|---|---|
|Form_Heizkreis_Benutzer.js||111|op_type hk|Betriebsart HK|idT0112HK|274|raw|METH_CALC2|[6,u8CurrentBuskennung,1,274,0,2,0,0]|
|Form_Heizkreis_Benutzer.js||112|normal_raumtemp|Normal Raumtemp|idT0005|5|°C|METH_TEMP|[6,u8CurrentBuskennung,1,5,0,2,0,0]|
|Form_Heizkreis_Benutzer.js||113|absenk_raumtemp|Absenk Raumtemp|idT0008|8|°C|METH_TEMP|[6,u8CurrentBuskennung,1,8,0,2,0,0]|
|Form_Heizkreis_Benutzer.js||114|normal vl target|Normal VL Soll|idT0129|297|°C|METH_TEMP|[6,u8CurrentBuskennung,1,297,0,2,0,0]|
|Form_Heizkreis_Benutzer.js||115|absenk vl target|Absenk VL Soll|idT012A|298|°C|METH_TEMP|[6,u8CurrentBuskennung,1,298,0,2,0,0]|
|Form_Heizkreis_Benutzer.js||116|steilheit|Steilheit|idT010E|270|°C|METH_TEMP|[6,u8CurrentBuskennung,1,270,0,2,0,0]|
|Form_Heizkreis_Benutzer.js||117|raumfrosttemp|Raumfrosttemp|idT0A14|2580|°C|METH_TEMP|[6,u8CurrentBuskennung,1,2580,0,3,0,0]|
|Form_Heizkreis_Benutzer.js||118|so_wi_umsch_temp|So/Wi Umschaltung|idT0116|278|°C|METH_TEMP|[6,u8CurrentBuskennung,1,278,0,3,0,0]|
|Form_Heizkreis_Benutzer.js||131|op_type ww|Betriebsart WW|idT0112WW|274|raw|METH_CALC2|[6,u8CurrentBuskennung,1,274,0,3,0,0]|
|Form_Heizkreis_Benutzer.js||132|normal ww target|Normal WW Soll|idT0013|19|°C|METH_TEMP|[6,u8CurrentBuskennung,1,19,0,3,0,0]|
|Form_Heizkreis_Benutzer.js||133|absenk ww target|Absenk WW Soll|idT028A|650|°C|METH_TEMP|[6,u8CurrentBuskennung,1,650,0,3,0,0]|
|Form_Heizkreis_Benutzer.js||161|vorverlegung|Vorverlegung|idT0972|2418|raw|METH_CALC2|[6,u8CurrentBuskennung,1,2418,0,3,0,0]|
|Form_Heizkreis_Datum.js||141|holidays begin2|Urlaub Anfang|idT011B|283|date|METH_DATE|[6,u8CurrentBuskennung,1,283,0,0,0,0]|
|Form_Heizkreis_Datum.js||141|holidays end|Urlaub Anfang|idT011C|284|date|METH_DATE|[6,u8CurrentBuskennung,1,284,0,0,0,0]|
|Form_Heizkreis_Datum.js||142|holidays_temp_level|Urlaub Anfang|idT011D|285|raw|METH_APPL|[6,u8CurrentBuskennung,1,285,0,0,0,0]|
|Form_Heizkreis_Datum.js||151|date|Urlaub Ende|idT011E|286|date|METH_DATE|[6,u8CurrentBuskennung,1,286,0,0,0,0]|
|Form_Heizkreis_Datum.js||152|time|Urlaub Ende|idT011F|287|date|METH_DATE|[6,u8CurrentBuskennung,1,287,0,0,0,0]|
|Form_Heizkreis_Datum.js||153|summertime begin|Urlaub Ende|idT0120|288|raw|METH_APPL|[6,u8CurrentBuskennung,1,288,0,0,0,0]|
|Form_Heizkreis_Datum.js||154|summertime end|Temp-Niveau|idT013D|317|raw|METH_CALC2|[6,u8CurrentBuskennung,1,317,0,1,0,0]|
|Form_Heizkreis_Datum.js||||Datum|idT0122|290|date|METH_DATE|[6,u8CurrentBuskennung,1,290,0,1,0,0]|
|Form_Heizkreis_Datum.js||||Datum|idT0123|291|date|METH_DATE|[6,u8CurrentBuskennung,1,291,0,1,0,0]|
|Form_Heizkreis_Datum.js||||Datum|idT0124|292|raw|METH_APPL|[6,u8CurrentBuskennung,1,292,0,1,0,0]|
|Form_Heizkreis_Datum.js||||Uhrzeit|idT0125|293|date|METH_DATE|[6,u8CurrentBuskennung,1,293,0,1,0,0]|
|Form_Heizkreis_Datum.js||||Uhrzeit|idT0126|294|date|METH_DATE|[6,u8CurrentBuskennung,1,294,0,1,0,0]|
|Form_Heizkreis_Datum.js||||Sommerzeit Start|idTFDDE|64990|date|METH_DATE|[6,u8CurrentBuskennung,1,64990,0,2,0,0]|
|Form_Heizkreis_Datum.js||||Sommerzeit Start|idTFDDF|64991|date|METH_DATE|[6,u8CurrentBuskennung,1,64991,0,2,0,0]|
|Form_Heizkreis_Datum.js||||Sommerzeit Ende|idTFDE0|64992|date|METH_DATE|[6,u8CurrentBuskennung,1,64992,0,2,0,0]|
|Form_Heizkreis_Datum.js||||Sommerzeit Ende|idTFDE1|64993|date|METH_DATE|[6,u8CurrentBuskennung,1,64993,0,2,0,0]|
|Form_Heizkreis_Fachmann.js||381|red_op|Reduziertbetrieb|idT0132|306|raw|METH_CALC2|[6,u8CurrentBuskennung,1,306,0,0,0,0]|
|Form_Heizkreis_Fachmann.js||382|frost_heating_limit|Frostheizgrenze|idT02BE|702|raw|METH_APPL|[6,u8CurrentBuskennung,1,702,0,0,0,0]|
|Form_Heizkreis_Fachmann.js||383|on2 opti max2|Ein Opti MAX|idT0110|272|raw|METH_APPL|[6,u8CurrentBuskennung,1,272,0,0,0,0]|
|Form_Heizkreis_Fachmann.js||383|on2 opti actual|Ein Opti IST|idT096E|2414|raw|METH_APPL|[6,u8CurrentBuskennung,1,2414,0,0,0,0]|
|Form_Heizkreis_Fachmann.js||388|roomthermostat|Raumthermostat #1|idT0A1C|2588|raw|METH_CALC2|[6,u8CurrentBuskennung,1,2588,0,0,0,0]|
|Form_Heizkreis_Fachmann.js||394|max ww charge_time|Max. WW Ladezeit|idT0180|384|raw|METH_CALC2|[12,u8CurrentBuskennung,1,384,0,0,0,0]|
|Form_Heizkreis_Konfiguration.js||315|pump||idT0973|2419|raw|METH_PROZ|[6,u8CurrentBuskennung,1,2419,0,0,0,0]|
|Form_Heizkreis_Konfiguration.js||315|voltage||idT0141|321|raw|METH_PROZ|[6,u8CurrentBuskennung,1,321,0,0,0,0]|
|Form_WCM_KA_Fachmann.js||524|spec_level|Sonderniveau|idTFDEE|65006|°C|METH_TEMP|[9,u8CurrentBuskennung,1,65006,0,0,0,0]|
|Form_WCM_KA_Fachmann.js||531|folgewechselmodus|Folgewechsel|idTFDED|65005|raw|METH_CALC2|[9,u8CurrentBuskennung,1,65005,0,0,0,0]|
|Form_WCM_KA_Fachmann.js||532|wechselzeit|Wechsel Zeit|idTFDEC|65004|raw|METH_CALC2|[9,u8CurrentBuskennung,1,65004,0,0,0,0]|
|Form_WCM_KA_Fachmann.js||533|kesselfolge|Kesselfolge 1|idTFDCE|64970|raw|METH_APPL|[9,u8CurrentBuskennung,1,64970,0,1,0,0]|
|Form_WCM_KA_Fachmann.js||534|kesselfolge|Kesselfolge 1|idTFDCD|64971|raw|METH_APPL|[9,u8CurrentBuskennung,1,64971,0,1,0,0]|
|Form_WCM_KA_Fachmann.js||535|modulation min2|Kesselfolge 1|idTFDCC|64972|raw|METH_APPL|[9,u8CurrentBuskennung,1,64972,0,1,0,0]|
|Form_WCM_KA_Fachmann.js||536|modulation max2|Kesselfolge 1|idTFDCB|64973|raw|METH_APPL|[9,u8CurrentBuskennung,1,64973,0,1,0,0]|
|Form_WCM_KA_Fachmann.js||537|sperrzeit|Kesselfolge 1|idTFDCA|64974|raw|METH_APPL|[9,u8CurrentBuskennung,1,64974,0,1,0,0]|
|Form_WCM_KA_Fachmann.js||538|abregeldiff|Kesselfolge 2|idTFDD8|64980|raw|METH_APPL|[9,u8CurrentBuskennung,1,64980,0,2,0,0]|
|Form_WCM_KA_Fachmann.js||539|1_p_regler|Kesselfolge 2|idTFDD7|64981|raw|METH_APPL|[9,u8CurrentBuskennung,1,64981,0,2,0,0]|
|Form_WCM_KA_Fachmann.js||540|i_regler|Kesselfolge 2|idTFDD6|64982|raw|METH_APPL|[9,u8CurrentBuskennung,1,64982,0,2,0,0]|
|Form_WCM_KA_Fachmann.js||551|gate ueberhoehung|Kesselfolge 2|idTFDD5|64983|raw|METH_APPL|[9,u8CurrentBuskennung,1,64983,0,2,0,0]|
|Form_WCM_KA_Fachmann.js||552|gate min|Kesselfolge 2|idTFDD4|64984|raw|METH_APPL|[9,u8CurrentBuskennung,1,64984,0,2,0,0]|
|Form_WCM_KA_Fachmann.js||553|gate max|P WEZ Aus|idTFDEB|65003|raw|METH_CALC2|[9,u8CurrentBuskennung,1,65003,0,0,0,0]|
|Form_WCM_KA_Fachmann.js||572|normal ww target|P WEZ Ein|idTFDEA|65002|raw|METH_CALC2|[9,u8CurrentBuskennung,1,65002,0,0,0,0]|
|Form_WCM_KA_Fachmann.js||573|absenk ww target|Sperrzeit|idT0025|37|raw|METH_CALC2|[9,u8CurrentBuskennung,1,37,0,3,0,0]|
|Form_WCM_KA_Fachmann.js||577|max charge_time ww|Abregeldiff|idTFDE9|65001|°C|METH_TEMP|[9,u8CurrentBuskennung,1,65001,0,3,0,0]|
|Form_WCM_KA_Fachmann.js||578|max power ww|1/P Regler|idT029F|671|raw|METH_CALC2|[9,u8CurrentBuskennung,1,671,0,3,0,0]|
|Form_WCM_KA_Fachmann.js||591|date|I Regler|idT029E|670|raw|METH_CALC2|[9,u8CurrentBuskennung,1,670,0,3,0,0]|
|Form_WCM_KA_Fachmann.js||592|time|Weiche Überhöh|idTFDE8|65000|°C|METH_TEMP|[9,u8CurrentBuskennung,1,65000,0,3,0,0]|
|Form_WCM_KA_Fachmann.js||593|summertime begin|Weiche Min.|idTFDE7|64999|°C|METH_TEMP|[9,u8CurrentBuskennung,1,64999,0,3,0,0]|
|Form_WCM_KA_Fachmann.js||594|summertime end|Weiche Max|idTFDE6|64998|°C|METH_TEMP|[9,u8CurrentBuskennung,1,64998,0,3,0,0]|
|Form_WCM_KA_Fachmann.js||||Normal WW Soll|idT0013|19|°C|METH_TEMP|[9,u8CurrentBuskennung,1,19,0,4,0,0]|
|Form_WCM_KA_Fachmann.js||||Absenk WW Soll|idT028A|650|°C|METH_TEMP|[9,u8CurrentBuskennung,1,650,0,4,0,0]|
|Form_WCM_KA_Fachmann.js||||Max. WW-Ladezeit|idT0180|384|raw|METH_CALC2|[9,u8CurrentBuskennung,1,384,0,4,0,0]|
|Form_WCM_KA_Fachmann.js||||Max. Leistung WW|idT13F2|5106|raw|METH_CALC2|[9,u8CurrentBuskennung,1,5106,0,4,0,0]|
|Form_WCM_KA_Fachmann.js||||Datum Tag|idT0122|290|date|METH_DATE|[9,u8CurrentBuskennung,1,290,0,4,0,0]|
|Form_WCM_KA_Fachmann.js||||Datum Monat|idT0123|291|date|METH_DATE|[9,u8CurrentBuskennung,1,291,0,4,0,0]|
|Form_WCM_KA_Fachmann.js||||Datum Jahr|idT0124|292|raw|METH_APPL|[9,u8CurrentBuskennung,1,292,0,4,0,0]|
|Form_WCM_KA_Fachmann.js||||Uhrzeit Stunden|idT0125|293|date|METH_DATE|[9,u8CurrentBuskennung,1,293,0,5,0,0]|
|Form_WCM_KA_Fachmann.js||||Uhrzeit Minuten|idT0126|294|date|METH_DATE|[9,u8CurrentBuskennung,1,294,0,5,0,0]|
|Form_WCM_KA_Fachmann.js||||Sommerzeit Start Tag|idTFDDE|64990|date|METH_DATE|[9,u8CurrentBuskennung,1,64990,0,5,0,0]|
|Form_WCM_KA_Fachmann.js||||Sommerzeit Start Monat|idTFDDF|64991|date|METH_DATE|[9,u8CurrentBuskennung,1,64991,0,5,0,0]|
|Form_WCM_KA_Fachmann.js||||Sommerzeit Ende Tag|idTFDE0|64992|date|METH_DATE|[9,u8CurrentBuskennung,1,64992,0,5,0,0]|
|Form_WCM_KA_Fachmann.js||||Sommerzeit Ende Monat|idTFDE1|64993|date|METH_DATE|[9,u8CurrentBuskennung,1,64993,0,5,0,0]|
|Form_WCM_SOL_Fachmann.js||317|solar_scheme||idT64994|64994|°C|METH_TEMP|[3,u8CurrentBuskennung,1,64994,0,1,0,0]|
|Form_WCM_SOL_Fachmann.js||319|collectorfield||idT64995|64995|°C|METH_TEMP|[3,u8CurrentBuskennung,1,64995,0,1,0,0]|
|Form_WCM_SOL_Fachmann.js||321|ap max||idT1729|1729|raw|METH_CALC2|[3,u8CurrentBuskennung,1,1729,0,1,0,0]|
|Form_WCM_SOL_Fachmann.js||322|ap min||idT1730|1730|°C|METH_TEMP|[3,u8CurrentBuskennung,1,1730,0,1,0,0]|
|Form_WCM_SOL_Fachmann.js||333|configuration sol||idT1731|1731|°C|METH_TEMP|[3,u8CurrentBuskennung,1,1731,0,1,0,0]|
|Form_WCM_SOL_Fachmann.js||821|buffer switch_diff||idT0949|949|°C|METH_TEMP|[3,u8CurrentBuskennung,1,949,0,1,0,0]|
|Form_WCM_SOL_Fachmann.js||822|buffer ueberhoehung||idT0951|951|°C|METH_TEMP|[3,u8CurrentBuskennung,1,951,0,2,0,0]|
|Form_WCM_SOL_Fachmann.js||823|umsch_temp||idT0404|404|°C|METH_TEMP|[3,u8CurrentBuskennung,1,404,0,2,0,0]|
|Form_WCM_SOL_Fachmann.js||841|min2 volume_current||idT0440|440|°C|METH_TEMP|[3,u8CurrentBuskennung,1,440,0,2,0,0]|
|Form_WCM_SOL_Fachmann.js||842|max2 volume_current||idT0405|405|°C|METH_TEMP|[3,u8CurrentBuskennung,1,405,0,2,0,0]|
|Form_WCM_SOL_Fachmann.js||845|min2 power collector||idT0948|948|°C|METH_TEMP|[3,u8CurrentBuskennung,1,948,0,2,0,0]|
|Form_WCM_SOL_Fachmann.js||861|min2 collector||idT0956|956|raw|METH_CALC2|[3,u8CurrentBuskennung,1,956,0,2,0,0]|
|Form_WCM_SOL_Fachmann.js||862|switch_diff on2||idT0946|946|°C|METH_TEMP|[3,u8CurrentBuskennung,1,946,0,2,0,0]|
|Form_WCM_SOL_Fachmann.js||863|regeldiff||idT0947|947|°C|METH_TEMP|[3,u8CurrentBuskennung,1,947,0,2,0,0]|
|Form_WTC_G_Fachmann.js|||device_conf|Sonderniveau Heizbetrieb|idT0C1E|3102|°C|METH_TEMP|[10,u8CurrentBuskennung,1,3102,0,0,0,0]|
|Form_WTC_G_Fachmann.js|||boiler_adress|Außenfühler-Korrektur|idT0C1F|3103|°C|METH_TEMP|[10,u8CurrentBuskennung,1,3103,0,0,0,0]|
|Form_WTC_G_Fachmann.js|||spec_level heating_mode|Min. VL Soll|idT001F|31|°C|METH_TEMP|[10,u8CurrentBuskennung,1,31,0,0,0,0]|
|Form_WTC_G_Fachmann.js|||corr_outside_sensor|Max. VL Soll|idT0027|39|°C|METH_TEMP|[10,u8CurrentBuskennung,1,39,0,1,0,0]|
|Form_WTC_G_Fachmann.js|||facility_frost_cont|Schaltdifferenz|idT0022|34|°C|METH_TEMP|[10,u8CurrentBuskennung,1,34,0,1,0,0]|
|Form_WTC_G_Fachmann.js|||min vl target|Brenner Taktsperre|idT0143|323|raw|METH_CALC2|[10,u8CurrentBuskennung,1,323,0,1,0,0]|
|Form_WTC_G_Fachmann.js|||max vl target|Max. Leistung Heizung|idT0160|319|raw|METH_CALC2|[10,u8CurrentBuskennung,1,319,0,1,0,0]|
|Form_WTC_G_Fachmann.js|||switch_diff vl|Max. Leistung WW|idT0159|345|raw|METH_CALC2|[10,u8CurrentBuskennung,1,345,0,1,0,0]|
|Form_WTC_G_Fachmann.js|||burner pulse_lock|Max. WW- Ladezeit|idT0180|384|raw|METH_CALC2|[10,u8CurrentBuskennung,1,384,0,1,0,0]|
|Form_WTC_O_Fachmann.js|||device_conf|Sonderniveau Heizbetrieb|idT0C1E|3102|°C|METH_TEMP|[10,u8CurrentBuskennung,1,3102,0,0,0,0]|
|Form_WTC_O_Fachmann.js|||boiler_adress|Außenfühler-Korrektur|idT0C1F|3103|°C|METH_TEMP|[10,u8CurrentBuskennung,1,3103,0,0,0,0]|
|Form_WTC_O_Fachmann.js|||spec_level heating_mode|Anlagenfrostschutz|idT0A00|2560|°C|METH_TEMP|[10,u8CurrentBuskennung,1,2560,0,0,0,0]|
|Form_WTC_O_Fachmann.js|||corr_outside_sensor|Min. VL Soll|idT001F|31|°C|METH_TEMP|[10,u8CurrentBuskennung,1,31,0,0,0,0]|
|Form_WTC_O_Fachmann.js|||facility_frost_cont|Max. VL Soll|idT0027|39|°C|METH_TEMP|[10,u8CurrentBuskennung,1,39,0,1,0,0]|
|Form_WTC_O_Fachmann.js|||min vl target|Schaltdifferenz|idT0022|34|°C|METH_TEMP|[10,u8CurrentBuskennung,1,34,0,1,0,0]|
|Form_WTC_O_Fachmann.js|||max vl target|Brenner Taktsperre|idT0143|323|raw|METH_CALC2|[10,u8CurrentBuskennung,1,323,0,1,0,0]|
|Form_WTC_O_Fachmann.js|||switch_diff|Max. Leistung Heizung|idT0160|4148|raw|METH_CALC2|[10,u8CurrentBuskennung,1,4148,0,1,0,0]|
|Form_WTC_O_Fachmann.js|||burner pulse_lock|Max. WW- Ladezeit|idT0180|384|raw|METH_CALC2|[10,u8CurrentBuskennung,1,384,0,1,0,0]|
|Form_WTC_G_Prozesswerte.js|-|0051|flame|Flamme|idT0051|81|bool|METH_CHECKBOX_RO|[10,u8CurrentBuskennung,1,81,0,0,0,0]|
|Form_WTC_G_Prozesswerte.js|-|05D9|gasvalve|Gasventil 1|idT05D9|1497|bool|METH_CHECKBOX_RO|[10,u8CurrentBuskennung,1,1497,0,0,0,0]|
|Form_WTC_G_Prozesswerte.js|-|05DA|gasvalve|Gasventil 2|idT05DA|1498|bool|METH_CHECKBOX_RO|[10,u8CurrentBuskennung,1,1498,0,0,0,0]|
|Form_WTC_G_Prozesswerte.js|-|01D2|pump|Pumpe|idT01D2|466|bool|METH_CHECKBOX_RO|[10,u8CurrentBuskennung,1,466,0,0,0,0]|
|Form_WTC_G_Prozesswerte.js|-|I10|working_state|Betriebszustand|idT0176|373|raw|METH_CALC_WOP|[10,u8CurrentBuskennung,1,373,0,0,0,0]|
|Form_WTC_G_Prozesswerte.js|-|I10|error|Status|idT0001|1|raw|METH_CALC_WOP|[10,u8CurrentBuskennung,1,1,0,0,0,0]|
|Form_WTC_G_Prozesswerte.js|-|I11|load_state|Laststellung|idT008A|138|raw|METH_CALC|[10,u8CurrentBuskennung,1,138,0,1,0,0]|
|Form_WTC_G_Prozesswerte.js|-|I12|damped_outsidetemp|Gedämpfte Außentemperatur|idT0A0C|2572|°C|METH_TEMP2|[10,u8CurrentBuskennung,1,2572,0,1,0,0]|
|Form_WTC_G_Prozesswerte.js|-|I13|heatexpectation|Wärmeanforderung|idT0002|2|°C|METH_TEMP2|[10,u8CurrentBuskennung,1,2,0,1,0,0]|
|Form_WTC_G_Prozesswerte.js|-|I30|pretemp estb|Vorlauftemperatur (ESTB)|idT0C1D|3101|°C|METH_TEMP2|[10,u8CurrentBuskennung,1,3101,0,1,0,0]|
|Form_WTC_G_Prozesswerte.js|-|I31|exhausttemp|Abgastemperatur|idT0145|325|°C|METH_TEMP2|[10,u8CurrentBuskennung,1,325,0,1,0,0]|
|Form_WTC_G_Prozesswerte.js|-|I33|outsidetemp|Außentemperatur|idT000C|12|°C|METH_TEMP2|[10,u8CurrentBuskennung,1,12,0,1,0,0]|
|Form_WTC_G_Prozesswerte.js|-|I34|hotwater_temp|Warmwassertemperatur|idT000E|14|°C|METH_TEMP2|[10,u8CurrentBuskennung,1,14,0,1,0,0]|
|Form_WTC_G_Prozesswerte.js|-|I38|buffersensor|Puffersensor B10|idT0076|118|°C|METH_TEMP2|[10,u8CurrentBuskennung,1,118,0,1,0,0]|
|Form_WTC_G_Prozesswerte.js|-|I42|opcyclecount burner|Schaltspielzahl Brenner|idT0C56|3158|raw|METH_CALC_WOP|[10,u8CurrentBuskennung,1,3158,0,2,0,0]|
|Form_WTC_G_Prozesswerte.js|-|I43|op_hours burner|Betriebsstunden Brenner|idT0C57|3159|raw|METH_CALC_WOP|[10,u8CurrentBuskennung,1,3159,0,2,0,0]|
|Form_WTC_G_Prozesswerte.js|-|I45|time_since_last_check|Zeit seit letzter Wartung|idT02BC|700|raw|METH_CALC_UNSIGNED_NO_DEC_POINT|[10,u8CurrentBuskennung,1,700,0,2,0,0]|
|Form_WTC_O_Prozesswerte.js|-|0051|flame|Flamme|idT0051|81|bool|METH_CHECKBOX_RO|[10,u8CurrentBuskennung,1,81,0,0,0,0]|
|Form_WTC_O_Prozesswerte.js|-|05D9|magnetvalve|Magnetventil 1|idT05D9|1497|bool|METH_CHECKBOX_RO|[10,u8CurrentBuskennung,1,1497,0,0,0,0]|
|Form_WTC_O_Prozesswerte.js|-|05DA|magnetvalve|Magnetventil 2|idT05DA|1498|bool|METH_CHECKBOX_RO|[10,u8CurrentBuskennung,1,1498,0,0,0,0]|
|Form_WTC_O_Prozesswerte.js|-|01D2|pump|Pumpe|idT01D2|466|bool|METH_CHECKBOX_RO|[10,u8CurrentBuskennung,1,466,0,0,0,0]|
|Form_WTC_O_Prozesswerte.js|-|I10|working_state|Betriebszustand|idT0176|373|raw|METH_CALC_WOP|[10,u8CurrentBuskennung,1,373,0,0,0,0]|
|Form_WTC_O_Prozesswerte.js|-|I10|error|Status|idT0001|1|raw|METH_CALC_WOP|[10,u8CurrentBuskennung,1,1,0,0,0,0]|
|Form_WTC_O_Prozesswerte.js|-|I11|load_state|Laststellung|idT008A|4176|raw|METH_CALC|[10,u8CurrentBuskennung,1,4176,0,1,0,0]|
|Form_WTC_O_Prozesswerte.js|-|I12|damped_outsidetemp|Gedämpfte Außentemperatur|idT0A0C|2572|°C|METH_TEMP2|[10,u8CurrentBuskennung,1,2572,0,1,0,0]|
|Form_WTC_O_Prozesswerte.js|-|I13|heatexpectation|Wärmeanforderung|idT0002|2|°C|METH_TEMP2|[10,u8CurrentBuskennung,1,2,0,1,0,0]|
|Form_WTC_O_Prozesswerte.js|-|I30|pretemp estb|Vorlauftemperatur (ESTB)|idT0C1D|3101|°C|METH_TEMP2|[10,u8CurrentBuskennung,1,3101,0,1,0,0]|
|Form_WTC_O_Prozesswerte.js|-|I31|exhausttemp|Abgastemperatur|idT0145|325|°C|METH_TEMP2|[10,u8CurrentBuskennung,1,325,0,1,0,0]|
|Form_WTC_O_Prozesswerte.js|-|I33|outsidetemp|Außentemperatur|idT000C|12|°C|METH_TEMP2|[10,u8CurrentBuskennung,1,12,0,1,0,0]|
|Form_WTC_O_Prozesswerte.js|-|I34|hotwater_temp|Warmwassertemperatur|idT000E|14|°C|METH_TEMP2|[10,u8CurrentBuskennung,1,14,0,1,0,0]|
|Form_WTC_O_Prozesswerte.js|-|I38|buffertemp|Puffertemperatur|idT0076|118|°C|METH_TEMP2|[10,u8CurrentBuskennung,1,118,0,1,0,0]|
|Form_WTC_O_Prozesswerte.js|-||opcyclecounter burner|Schaltspielzahl Brenner|idT3196|3196|raw|METH_APPL|[10,u8CurrentBuskennung,1,3196,0,2,0,0]|
|Form_WTC_O_Prozesswerte.js|-||op_hours burner|Betriebsstunden Brenner|idT3198|3198|raw|METH_APPL|[10,u8CurrentBuskennung,1,3198,0,2,0,0]|
|Form_WTC_O_Prozesswerte.js|-||time_since_last_check|Zeit seit letzter Wartung|idT02BC|700|raw|METH_CALC_UNSIGNED_NO_DEC_POINT|[10,u8CurrentBuskennung,1,700,0,2,0,0]|
|Form_WTC_O_Prozesswerte.js|-||oil_meter|Ölzähler|idT3793|3793|raw|METH_APPL|[10,u8CurrentBuskennung,1,3793,0,2,0,0]|
