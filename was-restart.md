root@A05GCBCNAPP1A/ # su - wascn                                                                                                                                                               
                                            
wascn@A05GCBCNAPP1A:/home/wascn>./stop_wascn.sh                                                                                                                                                
ADMU0116I: Tool information is being logged in file                                                                                                                                            
           /usr/IBM/WebSphere/AppServer/profiles/gcbcnapp1a-cn/logs/gcbcnapp1a-cn/stopServer.log                                                                                               
ADMU0128I: Starting tool with the gcbcnapp1a-cn profile                                                                                                                                        
ADMU3100I: Reading configuration for server: gcbcnapp1a-cn                                                                                                                                     
ADMU3201I: Server stop request issued. Waiting for stop status.                                                                                                                                
ADMU4000I: Server gcbcnapp1a-cn stop completed.                                                                                                                                                

ADMU0116I: Tool information is being logged in file                                                                                                                                            
           /usr/IBM/WebSphere/AppServer/profiles/gcbcnapp1a-cn/logs/nodeagent/stopServer.log                                                                                                   
ADMU0128I: Starting tool with the gcbcnapp1a-cn profile                                                                                                                                        
ADMU3100I: Reading configuration for server: nodeagent                                                                                                                                         
ADMU3201I: Server stop request issued. Waiting for stop status.                                                                                                                                
ADMU4000I: Server nodeagent stop completed.                                                                                                                                                    

RI profile, Country profile and nodeagent stopped successfully...2017-02-11T20-12-31                                                                                                           
wstemp,temp deleted....2017-02-11T20-12-31                                                                                                                                                     
Mtree Dat files deleted.....2017-02-11T20-12-31                                                                                                                                                
wascn@A05GCBCNAPP1A:/home/wascn>./cleantemp_wascn.sh                                                                                                                                           
cleaned up temp folder.                                                                                                                                                                        
cleaned up wstemp folder.                                                                                                                                                                      
cleaned up mtree folder.                                                                                                                                                                       
wascn@A05GCBCNAPP1A:/home/wascn>./start_wascn.sh                                                                                                                                               
ADMU0116I: Tool information is being logged in file                                                                                                                                            
           /usr/IBM/WebSphere/AppServer/profiles/gcbcnapp1a-cn/logs/nodeagent/startServer.log                                                                                                  
ADMU0128I: Starting tool with the gcbcnapp1a-cn profile                                                                                                                                        
ADMU3100I: Reading configuration for server: nodeagent                                                                                                                                         
ADMU3200I: Server launched. Waiting for initialization status.                                                                                                                                 
ADMU3000I: Server nodeagent open for e-business; process id is 21168368                                                                                                                        
ADMU0116I: Tool information is being logged in file                                                                                                                                            
           /usr/IBM/WebSphere/AppServer/profiles/gcbcnapp1a-cn/logs/gcbcnapp1a-cn/startServer.log                                                                                              
ADMU0128I: Starting tool with the gcbcnapp1a-cn profile                                                                                                                                        
ADMU3100I: Reading configuration for server: gcbcnapp1a-cn                                                                                                                                     
ADMU3200I: Server launched. Waiting for initialization status.                                                                                                                                 
ADMU3000I: Server gcbcnapp1a-cn open for e-business; process id is 22216836                                                                                                                    
/usr/IBM/WebSphere/AppServer/profiles/gcbcnapp1a-cn/logs/gcbcnapp1a-cn/SystemOut.log                                                                                                           
/usr/IBM/WebSphere/AppServer/profiles/gcbcnapp1a-cn/logs/gcbcnapp1a-cn/SystemErr.log                                                                                                           
WAS verify logs generated for CN.. Please check at /tmp/WASLogVerification/work/ .....2017-02-11T20-16-12                                                                                      
CN profile started succesfully...2017-02-11T20-16-19                                                                                                                                           
wascn@A05GCBCNAPP1A:/home/wascn>exit