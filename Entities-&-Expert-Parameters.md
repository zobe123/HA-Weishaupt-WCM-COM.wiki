   The integration exposes various sensors for the WCM-COM controller. This page gives an overview of the most important entities, especially the expert parameters 
 (Fachmann menu).                                                                                                                                                   
                                                                                                                                                                    
   ## Standard entities (examples)                                                                                                                                  
                                                                                                                                                                    
   Depending on your installation you will see sensors like:                                                                                                        
                                                                                                                                                                    
   - `Status` – error / warning code (mapped to text)                                                                                                               
   - `Außentemperatur` – outside temperature                                                                                                                        
   - `Gedämpfte Außentemperatur` – smoothed outside temperature                                                                                                     
   - `Vorlauftemperatur` – boiler flow temperature                                                                                                                  
   - `Vorlauftemperatur Zone` – zone flow temperature                                                                                                               
   - `Warmwassertemperatur` – hot water temperature                                                                                                                 
   - `Kesseltemperatur` – boiler temperature                                                                                                                        
   - `Pumpe` – pump running (binary)                                                                                                                                
   - `Flamme` – burner flame present (binary)                                                                                                                       
   - `Heizung` – heating active (binary)                                                                                                                            
   - `Warmwasser` – hot water active (binary)                                                                                                                       
   - `Wärmeanforderung` – heat demand                                                                                                                               
   - `Zeit seit letzter Wartung` – days since last maintenance                                                                                                      
   - `Schaltspielzahl Brenner` – burner cycle count                                                                                                                 
   - `Betriebsstunden Brenner` – burner hours                                                                                                                       
                                                                                                                                                                    
   ### Heating circuits (HK1/HK2)                                                                                                                                   
                                                                                                                                                                    
   For each heating circuit (if available):                                                                                                                         
                                                                                                                                                                    
   - `HK1/HK2 Gemischte Außentemperatur`                                                                                                                            
   - `HK1/HK2 Raumtemperatur`                                                                                                                                       
   - `HK1/HK2 Vorlauftemperatur`                                                                                                                                    
   - `HK1/HK2 Warmwassertemperatur`                                                                                                                                 
   - `HK1/HK2 Zirkulationstemperatur`                                                                                                                               
   - `HK1/HK2 Solltemperatur`                                                                                                                                       
   - `HK1/HK2 Solltemperatur System`                                                                                                                                
                                                                                                                                                                    
   Note: If the controller reports invalid values (e.g. −100 °C) for circulation temperatures, these sensors are marked as `unavailable`.                           
                                                                                                                                                                    
   ## Expert parameters (Fachmann menu)                                                                                                                             
                                                                                                                                                                    
   The integration also maps several expert parameters from the WTC expert menu (`Form_WTC_G_Fachmann`).                                                            
   These sensors are marked as **diagnostic entities** in Home Assistant.                                                                                           
                                                                                                                                                                    
   Below is an overview of the most important expert sensors:                                                                                                       
                                                                                                                                                                    
   | P‑No | ID   | Sensor name                         | Unit | Description                              |                                                          
   |-----:|------|--------------------------------------|------|------------------------------------------|                                                         
   | P10  | 3794 | Expert Device Conf                   | text | Device configuration, e.g. `WAP P3`      |                                                         
   | P12  | 376  | Expert Boiler Address                | –    | Boiler address (internal code)           |                                                         
   | P18  | 3102 | Expert Spec Level Heating Mode       | °C   | Special level heating setpoint           |                                                         
   | P20  | 3103 | Expert Corr Outside Sensor           | K    | Outside sensor correction (−4…+4 K)      |                                                         
   | P23  | 2560 | Expert Facility Frost Cont           | °C   | Facility frost protection temperature    |                                                         
   | P30  | 31   | Expert Min VL Target                 | °C   | Minimum flow setpoint                    |                                                         
   | P31  | 39   | Expert Max VL Target                 | °C   | Maximum flow setpoint                    |                                                         
   | P32  | 34   | Expert Switch Diff VL                | K    | Flow switch differential                 |                                                         
   | P34  | 323  | Expert Burner Pulse Lock             | min  | Burner pulse lock time                   |                                                         
   | P37  | 319  | Expert Max Power Heating             | %    | Maximum power for heating (0–100 %)      |                                                         
   | P38  | 345  | Expert Max Power WW                  | %    | Maximum power for hot water (0–100 %)    |                                                         
   | P52  | 384  | Expert Max Charge Time WW           | min  | Maximum DHW charge time                  |                                                          
                                                                                                                                                                    
   > Note:                                                                                                                                                          
   > - Not all installations expose all expert parameters.                                                                                                          
   > - If a parameter is not supported by your device, the corresponding sensor will be `unavailable`.