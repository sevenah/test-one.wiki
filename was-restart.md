root@A05GCBCNAPP1A/ # su - wascn                                                                                                                                                               
                                                                                                                   
wascn@A05GCBCNAPP1A:/home/wascn>ls
0106/                                        ad_infosys.txt                               fatal_FI_requests.sh                         oradiag_wascn/
CRMJars/                                     all_row_count.sql                            finacleinstall.sh.cache                      pbp_rpt.jsf
Cache/                                       app.lst                                      finb.lst                                     profile.txt
ErrorAuditlogs/                              app0.lst                                     globle.css                                   rc.wascn
HTTP/                                        backup/                                      intobficonPackProc_cm.com_safe_prod          rc.wascn_11DEC2016FROMETC
InstallerWork/                               chksum.lst                                   intobficonbo001_wms_china.sql_safe_prod      rc.wascn_WITHRI                                         
JASPER.tar                                   cleantemp_wascn.sh                           listrib.txt                                  rib.lst                                                 
JRXML.tar                                    close.html                                   mipmiscdet_custom.jsp_safe_prod              ribtme.lst                                              
LicenseBackup.dat                            crm_jars.txt                                 mipmiscdet_custom_INFENG.js_safe_prod        ribtw.lst                                               
MdbFatals.txt                                custom-map_safe_prod                         mnprt_mnprtTabResource_INFENG.js_safe_prod   rowcount.sql                                            
Rajiv.tar                                    customhelp.properties_safe_prod              mnprtprops.js_safe_prod                      start_wascn.sh                                          
RibFatals.txt                                customtab.js_safe_prod                       mrpt_mrptTabResource_INFENG.js_safe_prod     stop_wascn.sh                                           
TASK_1680.sh                                 error.html                                   mrptprops.js_safe_prod                       timeout_FI_requests.sh                                  
TEST/                                        error.html_safe_ssoadmin                     mtree/                                       tran_rpt.jsf                                            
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