aee_exp 中 android log

Line 2094: 06-14 07:33:27.233 31165 31165 D AEE_AED : ==================================================================== 
Line 2104: 06-14 07:33:27.537 31165 31165 D AEE_AED :  0, 1002,  1346,  1497396806,  /system/bin/audioserver 
Line 2113: 06-14 07:33:27.714 31165 31165 D AEE_AED :  1,  8,     1,  1497364778,  com.android.systemui 
Line 2124: 06-14 07:33:27.817 31165 31165 D AEE_AED :  2,  8,     1,  1497372261,  com.android.phone 
Line 2133: 06-14 07:33:27.992 31165 31165 D AEE_AED :  3,  5,     1,  1497396807,  system_server 
               06-14 07:34:10.434   243   243 I lowmemorykiller: ActivityManager disconnected
   06-14 07:34:10.442   244   244 I ServiceManager: service 'bluetooth_manager' died
   06-14 07:34:10.493   350  1244 D fingerprintd: binder died
   
这个是由于/system/bin/audioserver  挂了导致系统的一系列服务挂了，同时导致 system_server 挂了，这个时候触发lowmemorykiller，导致内存回收。
这时fingerprintd 挂了