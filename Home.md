Welcome to the pubone wiki!

|参数名=默认值 | 含义 | 说明 |
| --- | --- | --- |
|**[Version]** |  |  |
| rocksdb_version=6.28.0  |  |  |
| options_file_version=1.1  |  |  |
|**[DBOptions]** |  |  |
| max_background_jobs=2|最大的后台线程数目 <br> = max_background_flushes + max_background_compactions  |  |
| base_background_compactions=-1|(该选项已不使用) | |
| max_background_compactions=-1 |后台并发compaction线程的最大数量, <br>实际是线程池的最大线程数, compaction的线程池默认为低优先级| |
| strict_bytes_per_sync=false|如果设置true，那么Rocksdb将严格的按照wal_bytes_per_sync和bytes_per_sync的刷盘 <br> 实际的区别在于调用sync_file_range刷盘时<br> 如果为true，每次都刷新完整的一个文件，并且设置 SYNC_FILE_RANGE_WAIT_BEFORE(sync_file_range函数的一个选项)，<br> 如果为false，每次只刷新部分数据 | |
| max_subcompactions=1 | subcompaction的线程最大数| |