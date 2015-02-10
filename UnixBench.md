
{{{
========================================================================
   BYTE UNIX Benchmarks (Version 5.1.3)

   System: isokaze: GNU/Linux
   OS: GNU/Linux -- 3.8.0-42-generic -- #63~precise1-Ubuntu SMP Fri Jul 4 21:16:26 UTC 2014
   Machine: x86_64 (x86_64)
   Language: en_US.utf8 (charmap="UTF-8", collate="UTF-8")
   CPU 0: Intel(R) Core(TM)2 Quad CPU Q6600 @ 2.40GHz (4799.6 bogomips)
          x86-64, MMX, Physical Address Ext, SYSENTER/SYSEXIT, SYSCALL/SYSRET
   CPU 1: Intel(R) Core(TM)2 Quad CPU Q6600 @ 2.40GHz (4799.6 bogomips)
          x86-64, MMX, Physical Address Ext, SYSENTER/SYSEXIT, SYSCALL/SYSRET
   23:45:55 up 51 days,  7:22,  1 user,  load average: 0.38, 0.19, 0.12; runlevel 2

------------------------------------------------------------------------
Benchmark Run: Tue Feb 10 2015 23:45:55 - 00:14:28
2 CPUs in system; running 1 parallel copy of tests

Dhrystone 2 using register variables       22107183.0 lps   (10.0 s, 7 samples)
Double-Precision Whetstone                     2718.4 MWIPS (9.9 s, 7 samples)
Execl Throughput                                142.6 lps   (29.4 s, 2 samples)
File Copy 1024 bufsize 2000 maxblocks        564755.2 KBps  (30.0 s, 2 samples)
File Copy 256 bufsize 500 maxblocks          181037.9 KBps  (30.0 s, 2 samples)
File Copy 4096 bufsize 8000 maxblocks        929122.8 KBps  (30.0 s, 2 samples)
Pipe Throughput                             1169762.1 lps   (10.0 s, 7 samples)
Pipe-based Context Switching                  81216.4 lps   (10.0 s, 7 samples)
Process Creation                                822.6 lps   (30.0 s, 2 samples)
Shell Scripts (1 concurrent)                   1069.6 lpm   (60.1 s, 2 samples)
Shell Scripts (8 concurrent)                    217.3 lpm   (60.1 s, 2 samples)
System Call Overhead                        1589229.2 lps   (10.0 s, 7 samples)

System Benchmarks Index Values               BASELINE       RESULT    INDEX
Dhrystone 2 using register variables         116700.0   22107183.0   1894.4
Double-Precision Whetstone                       55.0       2718.4    494.3
Execl Throughput                                 43.0        142.6     33.2
File Copy 1024 bufsize 2000 maxblocks          3960.0     564755.2   1426.1
File Copy 256 bufsize 500 maxblocks            1655.0     181037.9   1093.9
File Copy 4096 bufsize 8000 maxblocks          5800.0     929122.8   1601.9
Pipe Throughput                               12440.0    1169762.1    940.3
Pipe-based Context Switching                   4000.0      81216.4    203.0
Process Creation                                126.0        822.6     65.3
Shell Scripts (1 concurrent)                     42.4       1069.6    252.3
Shell Scripts (8 concurrent)                      6.0        217.3    362.1
System Call Overhead                          15000.0    1589229.2   1059.5
                                                                   ========
System Benchmarks Index Score                                         461.6

------------------------------------------------------------------------
Benchmark Run: Wed Feb 11 2015 00:14:28 - 00:43:10
2 CPUs in system; running 2 parallel copies of tests

Dhrystone 2 using register variables       44153307.8 lps   (10.0 s, 7 samples)
Double-Precision Whetstone                     5480.5 MWIPS (9.9 s, 7 samples)
Execl Throughput                                767.8 lps   (29.7 s, 2 samples)
File Copy 1024 bufsize 2000 maxblocks        524800.3 KBps  (30.0 s, 2 samples)
File Copy 256 bufsize 500 maxblocks          163826.7 KBps  (30.0 s, 2 samples)
File Copy 4096 bufsize 8000 maxblocks       1050360.7 KBps  (30.0 s, 2 samples)
Pipe Throughput                             2329482.7 lps   (10.0 s, 7 samples)
Pipe-based Context Switching                 160457.8 lps   (10.0 s, 7 samples)
Process Creation                               2183.3 lps   (30.0 s, 2 samples)
Shell Scripts (1 concurrent)                   1490.3 lpm   (60.1 s, 2 samples)
Shell Scripts (8 concurrent)                    204.1 lpm   (60.2 s, 2 samples)
System Call Overhead                        2130359.9 lps   (10.0 s, 7 samples)

System Benchmarks Index Values               BASELINE       RESULT    INDEX
Dhrystone 2 using register variables         116700.0   44153307.8   3783.5
Double-Precision Whetstone                       55.0       5480.5    996.4
Execl Throughput                                 43.0        767.8    178.6
File Copy 1024 bufsize 2000 maxblocks          3960.0     524800.3   1325.3
File Copy 256 bufsize 500 maxblocks            1655.0     163826.7    989.9
File Copy 4096 bufsize 8000 maxblocks          5800.0    1050360.7   1811.0
Pipe Throughput                               12440.0    2329482.7   1872.6
Pipe-based Context Switching                   4000.0     160457.8    401.1
Process Creation                                126.0       2183.3    173.3
Shell Scripts (1 concurrent)                     42.4       1490.3    351.5
Shell Scripts (8 concurrent)                      6.0        204.1    340.2
System Call Overhead                          15000.0    2130359.9   1420.2
                                                                   ========
System Benchmarks Index Score                                         756.9

}}}