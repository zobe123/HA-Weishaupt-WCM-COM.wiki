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