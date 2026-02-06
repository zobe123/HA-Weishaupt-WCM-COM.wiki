   # Troubleshooting & FAQ                                                                                                                                          
                                                                                                                                                                    
   This page lists common issues and how to solve them.                                                                                                             
                                                                                                                                                                    
   ## −100.0 °C and `unavailable` sensors                                                                                                                           
                                                                                                                                                                    
   If you see log entries like:                                                                                                                                     
                                                                                                                                                                    
   ```text                                                                                                                                                          
   Unplausibler Temperaturwert für HK1/HK2 Zirkulationstemperatur: -100.0.                                                                                          
   Nutze vorherigen Wert oder setze auf 'unavailable'.                                                                                                              
 ```                                                                                                                                                                
                                                                                                                                                                    
 and the corresponding sensors are unavailable:                                                                                                                     
                                                                                                                                                                    
 - The WCM-COM is actually reporting −100.0 °C as a “no value / invalid” marker.                                                                                    
 - The integration treats this as invalid and marks the sensor as unavailable instead of showing −100 °C.                                                           
                                                                                                                                                                    
 This is expected and mirrors the na display in the original web UI.                                                                                                
                                                                                                                                                                    
 Expert sensors are unavailable                                                                                                                                     
                                                                                                                                                                    
 If expert sensors (e.g. Expert Max Power Heating, Expert Corr Outside Sensor) show as unavailable:                                                                 
                                                                                                                                                                    
 - Not all installations support all expert parameters.                                                                                                             
 - The integration only sets a value when the WCM-COM returns a valid telegram for that parameter.                                                                  
 - If no data is returned, the sensor remains unavailable.                                                                                                          
                                                                                                                                                                    
 "Server busy" or HTML response                                                                                                                                     
                                                                                                                                                                    
 If the log shows warnings like:                                                                                                                                    
                                                                                                                                                                    
 ```text                                                                                                                                                            
   Received 'server busy' response, retrying...                                                                                                                     
 ```                                                                                                                                                                
                                                                                                                                                                    
 or the response contains HTML instead of JSON:                                                                                                                     
                                                                                                                                                                    
 - The WCM-COM can only handle a limited number of concurrent requests.                                                                                             
 - Reduce the scan interval or avoid very short polling intervals.                                                                                                  
 - Make sure no other tools are hammering the web interface in parallel.                                                                                            
                                                                                                                                                                    
 Debug logging                                                                                                                                                      
                                                                                                                                                                    
 To enable debug logging for this integration:                                                                                                                      
                                                                                                                                                                    
 ```yaml                                                                                                                                                            
   logger:                                                                                                                                                          
     default: warning                                                                                                                                               
     logs:                                                                                                                                                          
       custom_components.weishaupt_wcm_com: debug                                                                                                                   
 ```                                                                                                                                                                
                                                                                                                                                                    
 Then restart Home Assistant and check the logs for details.                                                                                                        