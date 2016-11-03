##node_search##

* node_search.py allows a user, while on the CRC's front end(or your own if you cloned it) to view information otherwise not easily obtained/ugly.

* Some examples are:


./node_search.py -l (displays information on the general_access Long Queue)
    
    general_access                                                                  
    --------------------------------------------------------------------------------
    Total Cores:                            2832                                    
    Used Cores:                             2792                                    
    Free Cores:                             40                                      
    Disabled Cores:                         312                                     
    
    Total Nodes:                            262                                     
    Used Nodes:                             260                                     
    Disabled Nodes:                         26                                      
    Empty Nodes:                            2
 
./node_search.py -d (displays information on the Debug Queue)

    debug                                                                           
    --------------------------------------------------------------------------------
    Total Cores:                            224                                     
    Used Cores:                             16                                      
    Free Cores:                             208                                     
    Disabled Cores:                         16                                      

    Total Nodes:                            30                                      
    Used Nodes:                             4                                       
    Disabled Nodes:                         2                                       
    Empty Nodes:                            26  

./node_search.py -u johndoe33 (displays information on John Doe)

    Job information for johndoe33.    Total Jobs: 2

    Node name                                         Used Cores  Total Cores       
    --------------------------------------------------------------------------------
    long@d16copt001.crc.nd.edu                                32  32                  
    Jobs on node: 1
        Job ID              Job Name            Num Cores       
         11111                  Job                  32                  

    Node name                                         Used Cores  Total Cores       
    --------------------------------------------------------------------------------
    long@d16copt030.crc.nd.edu                                32  32                  
    Jobs on node: 1
        Job ID              Job Name            Num Cores       
        111111                  Job               32        

./node_search.py -d -v (Visually represent the Debug Queue)

                                                debug Queue                                             
    ----------------------------------------------------------------------------------------------------
    Total Cores:                                      224                                               
    Used Cores:                                       16                                                
    Free Cores:                                       208                                               
    Disabled Cores:                                   16                                                
    Total Nodes:                                      30                                                
    ----------------------------------------------------------------------------------------------------
                         [0] = Open Core    [~] = Used Core    [#] = Disabled Core                      

    [O][O][O][O][O][O][O][O][~][~][~][~][~][~][~][~][O][O][O][O][O][O][O][O][O][O][O][O][O][O]
    [O][O][~][~][~][~][~][~][~][~][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O]
    [O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O]
    [O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O]
    [O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O]
    [O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O]
    [O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O][O]
    [O][O][O][O][O][O][O][O][O][O][O][O][O][O][#][#][#][#][#][#][#][#][#][#][#][#][#][#][#][#]

    ----------------------------------------------------------------------------------------------------
