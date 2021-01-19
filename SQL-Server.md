
## TEMPDB FOR SQL SERVER TIPS
* Configure one volume/drive for TempDB, divide the total space by 9 and this is the size number you need
* Create 8 equally sized data files and one log file, each the same size
     * Avoids GAM/SGAM/PFS page contention issues
     * Used to have to create one data file per core
     * Start with 8 add more if having page contention issues
     * Size the data and log files to fill up drive
* Create a volume/drive/array for TempDB
     * Separate volume from your user database and log files
     * Users can dump a ton of stuff into your TempDB if not and SQL Server will not open quickly
* If using SAN-backed cluster use local SSD's for TempDB
     * Benefits:
          * Cheaper
          * Faster
          * Keeps SAN path traffic freed up for user data files and log files reading and writing
