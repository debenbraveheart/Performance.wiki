xperf -on Base+CSWITCH+PROFILE+DPC+INTERRUPT+DISK_IO+DISK_IO_INIT+FILE_IO+FILE_IO_INIT+Latency+NETWORKTRACE -stackwalk HeapAlloc+HeapRealloc+CSwitch+Profile+FileRead+FileWrite+FileDirEnum+DiskReadInit+DiskWriteInit+DiskFlushInit -buffersize 1024 -minbuffers 512 -maxbuffers 1536 -start PrefetchSession -on Microsoft-Windows-Win32K+Microsoft-Windows-Kernel-Prefetch


xperf -stop PrefetchSession -stop -d Prefetch_%COMPUTERNAME%.etl

----------------------------------------------------------------------------------------------------------------------------
with wpr

WPR.exe -start CPU -start DiskIO -start FIleIO -setprofint 1221 cached

setprofint 1221 -> timeinterval
