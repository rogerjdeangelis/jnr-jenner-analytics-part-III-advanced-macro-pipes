# jnr-jenner-analytics-part-III-advanced-macro-pipes
Jenner Analytics part III Advanced Macro Pipes
    /*--- save program here
    c:/utl/jnr-jenner-analytics-part-III-advanced-macro-pipes.sas
    ---*/

    Jenner Analytics part III Advanced Macro Pipes

    see
    https://tinyurl.com/5fswbr8b
    https://github.com/rogerjdeangelis/jnr-jenner-analytics-part-III-advanced-macro-pipes

     PROBLEM   
      Pipe variable names that end with 'ght' into a macro array.  
      Pipe the result of macro jnr_varlist into macro jnr_array and create 
      the following macro variables 
      
        var1 = weight
        var2 = height
        varn = 2
        
      CONTENTS
        A  Show the result of inner macro jnr_varlist
        B  Show the result of outer macro jnr_array
        C  Pipe jnr_varlist into jnr_array
      
    A  Show the result of inner macro jnr_varlist 
    ---------------------------------------------- 
    %put inner=%jnr_varlist(libname=SASHELP,memname=CLASS,prx='/ght/i');
    inner=HEIGHT WEIGHT 

    B  Show result of outer macro jnr_array. 
       Hardcoded values for demonstration only.
    --------------------------------------------
    %jnr_array(case=list,arrayname=var,values=HEIGHT WEIGHT);
    %put &=var1; * var1 = weight ;
    %put &=var2; * var2 = height ;
    %put &=varn; * varn = 2      ;                                                                                                            

    C  Pipe jnr_varlist into jnr_array
    -----------------------------------   
    %jnr_array(
       case=list
      ,arrayname=var
      ,values=%jnr_varlist(libname=SASHELP,memname=CLASS,prx='/ght/i'));   
    %put &=var1; * var1 = weight ;     
    %put &=var2; * var2 = height ;  
    %put &=varn; * varn = 2    

    FINAL LOG
    ---------
    NOTE: Copyright (c) 2026 Jenner Analytics Ltd., London, England.
    NOTE: Jenner v1.5.148 (build v1.5.148+df0e79d6b4.20261223T214943Z)
          Licensed to Roger DeAngelis, Serial 3BF7B3E6.
    NOTE: Option VALIDVARNAME changed to UPCASE.
    NOTE: Option FORMCHAR changed to |----|+|---+=|-/\<>*.
    autoexec started  29DEC2026:15:34:53

    NOTE: DATA statement used (Total process time):
          real time           0.05 seconds
          cpu time            0.04 seconds
          
    NOTE: Libref WORKX was successfully assigned as follows:
          Engine:        PARQUET
          Physical Name: d:\wpswrkx
    NOTE: Libref LIBRARY refers to the same physical library as WORKX.
    NOTE: Libref LIBRARY was successfully assigned as follows:
          Engine:        PARQUET
          Physical Name: d:\wpswrkx

    NOTE: The data set WORKX.CLASS has 19 observations and 5 variables.
    NOTE: DATA statement used (Total process time):
          real time           0.03 seconds
          cpu time            0.04 seconds
          
    LOG:  29DEC2026:15:34:54

    NOTE: DATA statement used (Total process time):
          real time           0.03 seconds
          cpu time            0.03 seconds
          
    NOTE: Option SASAUTOS changed to c:/otojnr.
    autoexec completed  29DEC2026:15:34:54

    NOTE: DATA statement used (Total process time):
          real time           0.03 seconds
          cpu time            0.03 seconds
          
    1          %jnr_array(
    2             case=list
    3            ,arrayname=var
    4            ,values=%jnr_varlist(libname=SASHELP,memname=CLASS,prx='/ght/i'));

    NOTE: There were 1 observations read from the data set SASHELP.CLASS.
    NOTE: The data set WORK.__KEEPDROP__ has 1 observations and 5 variables.
    NOTE: DATA statement used (Total process time):
          real time           0.04 seconds
          cpu time            0.04 seconds
          
    NOTE: The query as specified involves ordering by an item that doesn't appear in its SELECT clause.
    The Jenner System
    ------
    HEIGHT
    WEIGHT
    NOTE: PROCEDURE SQL used (Total process time):
          real time           1.54 seconds
          cpu time            1.54 seconds
          
    NOTE: DATA statement used (Total process time):
          real time           0.03 seconds
          cpu time            0.03 seconds
         
    5          %put &=var1; * var1 = weight ;
    6          %put &=var2; * var2 = height ;
    7          %put &=varn; * varn = 2
    VAR1=HEIGHT
    VAR2=WEIGHT
    VARN=2
