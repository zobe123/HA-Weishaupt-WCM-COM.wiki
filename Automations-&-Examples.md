   # Automations & Examples                                                                                                                                         
                                                                                                                                                                    
   This page shows practical automations using the Weishaupt WCM-COM integration.                                                                                   
                                                                                                                                                                    
   ## Alarm on error codes                                                                                                                                          
                                                                                                                                                                    
   You can create an automation that triggers when the controller reports an error code.                                                                            
                                                                                                                                                                    
   ### Example automation (YAML)                                                                                                                                    
                                                                                                                                                                    
   ```yaml                                                                                                                                                          
   alias: Weishaupt – Alarm on error code                                                                                                                           
   description: Trigger an alarm when the Weishaupt controller reports an error code                                                                                
   mode: single                                                                                                                                                     
                                                                                                                                                                    
   trigger:                                                                                                                                                         
     - platform: numeric_state                                                                                                                                      
       entity_id: sensor.weishaupt_status                                                                                                                           
       above: 0   # Trigger on any error/warning code > 0                                                                                                           
                                                                                                                                                                    
   condition: []                                                                                                                                                    
                                                                                                                                                                    
   action:                                                                                                                                                          
     - service: notify.notify                                                                                                                                       
       data:                                                                                                                                                        
         message: >                                                                                                                                                 
           Weishaupt error alarm: Code {{ states('sensor.weishaupt_status') }}                                                                                      
                                                                                                                                                                    
     - service: persistent_notification.create                                                                                                                      
       data:                                                                                                                                                        
         title: "Weishaupt error alarm"                                                                                                                             
         message: >                                                                                                                                                 
           The Weishaupt heating system reported an error.                                                                                                          
           Error code: {{ states('sensor.weishaupt_status') }}.                                                                                                     
 ```                                                                                                                                                                
                                                                                                                                                                    
 ### Explanation                                                                                                                                                    
                                                                                                                                                                    
 - Trigger: The automation is triggered when sensor.weishaupt_status becomes greater than 0.                                                                        
 - Actions:                                                                                                                                                         
     - Send a notification via the default notify.notify service.                                                                                                   
     - Create a persistent notification in the Home Assistant UI.                                                                                                   
                                                                                                                                                                    
 You can adjust the entity_id to match your actual status sensor and restrict the trigger to specific codes or ranges (e.g. only fatal errors).