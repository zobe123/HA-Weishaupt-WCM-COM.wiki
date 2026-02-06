   # Installation & Setup                                                                                                                                           
                                                                                                                                                                    
   This page summarizes how to install and configure the **Weishaupt WCM-COM** integration in Home Assistant.                                                       
                                                                                                                                                                    
   ## Installation via HACS (recommended)                                                                                                                           
                                                                                                                                                                    
   Until the integration is included in the HACS default store, you can install it as a *custom repository*.                                                        
                                                                                                                                                                    
   1. In Home Assistant, go to **HACS → Integrations**.                                                                                                             
   2. Click the three dots in the top right → **Custom repositories**.                                                                                              
   3. Add:                                                                                                                                                          
      - **Repository**: `https://github.com/zobe123/HA-Weishaupt-WCM-COM`                                                                                           
      - **Category**: `Integration`                                                                                                                                 
   4. After adding the custom repository, search for **Weishaupt WCM-COM** in HACS and install it.                                                                  
   5. Restart Home Assistant.                                                                                                                                       
                                                                                                                                                                    
   ## Manual installation                                                                                                                                           
                                                                                                                                                                    
   1. Clone this repository into your `custom_components` folder:                                                                                                   
                                                                                                                                                                    
      ```bash                                                                                                                                                       
      git clone https://github.com/zobe123/HA-Weishaupt-WCM-COM \                                                                                                   
        ~/.homeassistant/custom_components/weishaupt_wcm_com                                                                                                                                                                                                                                                                            
 2. Restart Home Assistant.                                                                                                                                         
                                                                                                                                                                    
 # Initial configuration                                                                                                                                              
                                                                                                                                                                    
 1. Open Home Assistant and go to Settings → Devices & Services.                                                                                                    
 2. Click Add Integration and search for Weishaupt WCM-COM.                                                                                                         
 3. Enter:                                                                                                                                                          
     - the IP address of your WCM-COM,                                                                                                                              
     - optional username and password (if configured on the device).                                                                                                
 4. Confirm to create the integration.                                                                                                                              
                                                                                                                                                                    
 Reconfigure (change IP / credentials / scan interval)                                                                                                              
                                                                                                                                                                    
 You can later change connection details without removing the integration:                                                                                          
                                                                                                                                                                    
 1. Go to Settings → Devices & Services.                                                                                                                            
 2. Find Weishaupt WCM-COM and click Configure (wrench icon / „Reconfigure“).                                                                                       
 3. Adjust:                                                                                                                                                         
     - Host (IP)                                                                                                                                                    
     - Username                                                                                                                                                     
     - Password                                                                                                                                                     
     - Scan interval (seconds)                                                                                                                                      
 4. Save the changes. The integration will use the new settings on the next update.                                                                                 