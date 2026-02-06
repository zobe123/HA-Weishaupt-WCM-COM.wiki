   # Development Notes                                                                                                                                              
                                                                                                                                                                    
   This page collects technical notes about the internal mapping and implementation of the Weishaupt WCM-COM integration.                                           
                                                                                                                                                                    
   ## CoCo / OBJTELEGRAMM mapping                                                                                                                                   
                                                                                                                                                                    
   The integration closely follows the original WTC web application (`webApp.js`, `Form_WTC_G_Fachmann.js`, etc.).                                                  
   Requests are sent to `/parameter.json` using CoCo telegrams:                                                                                                     
                                                                                                                                                                    
   ```json                                                                                                                                                          
   {                                                                                                                                                                
     "prot": "coco",                                                                                                                                                
     "telegramm": [                                                                                                                                                 
       [modultyp, bus, cmd, infonr, index, prot, data_low, data_high],                                                                                              
       ...                                                                                                                                                          
     ]                                                                                                                                                              
   }                                                                                                                                                                
 ```                                                                                                                                                                
                                                                                                                                                                    
 Index mapping:                                                                                                                                                     
                                                                                                                                                                    
 - 0: TEL_MODULTYP (module type / destination)                                                                                                                      
 - 1: TEL_BUSKENNUNG (bus id, e.g. 0 = global, 1 = HK1, 2 = HK2)                                                                                                    
 - 2: TEL_COMMAND (1 = read)                                                                                                                                        
 - 3: TEL_INFONR (parameter id)                                                                                                                                     
 - 4: TEL_INDEX                                                                                                                                                     
 - 5: TEL_PROT                                                                                                                                                      
 - 6: TEL_DATA low                                                                                                                                                  
 - 7: TEL_DATA high                                                                                                                                                 
                                                                                                                                                                    
 The integration builds telegrams based on PARAMETERS in const.py.                                                                                                  
                                                                                                                                                                    
 Parameter mapping                                                                                                                                                  
                                                                                                                                                                    
 Global and heating circuit process values are mapped roughly as follows:                                                                                           
                                                                                                                                                                    
 - Global (boiler) values: id 1, 12, 14, 373, 466, 13, 2572, 325, 3101, 2, 118, 138, 3158, 3159, 700, …                                                             
 - HK1/HK2 values: id 2586, 17, 15, 14, 1257, 4, 2 with explicit bus and modultyp.                                                                                  
                                                                                                                                                                    
 Expert (Fachmann) parameters (Form_WTC_G_Fachmann) are mapped from:                                                                                                
                                                                                                                                                                    
 - Form_WTC_G_Fachmann.xml (P10…P52 list)                                                                                                                           
 - Form_WTC_G_Fachmann.js / webApp.js (OBJTELEGRAMM definitions)                                                                                                    
                                                                                                                                                                    
 Example from the web app (simplified):                                                                                                                             
                                                                                                                                                                    
 ```js                                                                                                                                                              
   objSiteInfo[2]  = new OBJTELEGRAMM(3102, 0, "idT0C1E", TEL_STD, TEL_MTYPE_WG, u8CurrentBuskennung, 0, 0, METH_TEMP, [ ... ]);                                    
   objSiteInfo[3]  = new OBJTELEGRAMM(3103, 0, "idT0C1F", TEL_STD, TEL_MTYPE_WG, u8CurrentBuskennung, 0, 0, METH_TEMP, [ ... ]);                                    
   // ...                                                                                                                                                           
   objSiteInfo[9]  = new OBJTELEGRAMM(319,  0, "idT0160", TEL_STD, TEL_MTYPE_WG, u8CurrentBuskennung, 0, 1, METH_CALC2, [ ... ]);                                   
   objSiteInfo[10] = new OBJTELEGRAMM(345,  0, "idT0159", TEL_STD, TEL_MTYPE_WG, u8CurrentBuskennung, 0, 1, METH_CALC2, [ ... ]);                                   
 ```                                                                                                                                                                
                                                                                                                                                                    
 These are mapped into const.py:                                                                                                                                    
                                                                                                                                                                    
 ```python                                                                                                                                                          
   PARAMETERS = [                                                                                                                                                   
       # Expert (global, Busk = 0)                                                                                                                                  
       {"id": 3794, "name": "Expert Device Conf",             "type": "value"},                                                                                     
       {"id": 376,  "name": "Expert Boiler Address",          "type": "value"},                                                                                     
       {"id": 3102, "name": "Expert Spec Level Heating Mode", "type": "temperature"},                                                                               
       {"id": 3103, "name": "Expert Corr Outside Sensor",     "type": "temp_delta"},  # K                                                                           
       {"id": 2560, "name": "Expert Facility Frost Cont",     "type": "temperature"},                                                                               
       {"id": 31,   "name": "Expert Min VL Target",           "type": "temperature"},                                                                               
       {"id": 39,   "name": "Expert Max VL Target",           "type": "temperature"},                                                                               
       {"id": 34,   "name": "Expert Switch Diff VL",          "type": "temperature"},  # K                                                                          
       {"id": 323,  "name": "Expert Burner Pulse Lock",       "type": "minutes"},                                                                                   
       {"id": 319,  "name": "Expert Max Power Heating",       "type": "percent"},                                                                                   
       {"id": 345,  "name": "Expert Max Power WW",            "type": "percent"},                                                                                   
       {"id": 384,  "name": "Expert Max Charge Time WW",      "type": "minutes"},                                                                                   
   ]                                                                                                                                                                
 ```                                                                                                                                                                
                                                                                                                                                                    
 Special cases                                                                                                                                                      
                                                                                                                                                                    
 - Device Conf (P10 / 3794)                                                                                                                                         
 Returns a text value like "WAP P3" instead of numeric data.                                                                                                        
 The integration detects this and exposes it as a text sensor.                                                                                                      
 - Max Power Heating/WW (P37/P38 / 319/345)                                                                                                                         
 Values come scaled as x10. The integration divides by 10 so the sensors show 0–100 %.                                                                              
 - Outside sensor correction (P20 / 3103)                                                                                                                           
 Treated as a temperature delta (K). Sensor type is temp_delta with unit K.                                                                                         
 - Invalid temperatures (−100 °C)                                                                                                                                   
 Interpreted as “no value”. The integration logs a warning and either:                                                                                              
     - reuses the last valid value, or                                                                                                                              
     - marks the sensor as unavailable if no previous value exists.                                                                                                 
                                                                                                                                                                    
 Extending the mapping                                                                                                                                              
                                                                                                                                                                    
 To add new parameters:                                                                                                                                             
                                                                                                                                                                    
 1. Find the parameter in the original web app:                                                                                                                     
     - XML: e.g. Form_WTC_G_… .xml lists P‑numbers and labels.                                                                                                      
     - JS: the corresponding OBJTELEGRAMM entries with infno, bus, MTyp, and scaling.                                                                               
 2. Add a matching PARAMETERS entry in const.py:                                                                                                                    
     - id = infno from OBJTELEGRAMM                                                                                                                                 
     - bus / modultyp where needed                                                                                                                                  
     - type = temperature, value, percent, minutes, binary, code, or a new type                                                                                     
 3. If necessary, adjust:                                                                                                                                           
     - weishaupt_api.py (for special scaling or text values)                                                                                                        
     - sensor.py (unit mapping)                                                                                                                                     
     - translations/de.json / en.json (human readable names)                                                                                                        
                                                                                                                                                                    
 This keeps the integration consistent with the original web UI while exposing values in a Home Assistant‑friendly way.                                             