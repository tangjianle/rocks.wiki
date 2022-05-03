Welcome to the rocks wiki!

|参数名=默认值 | 含义 | 说明 |
| --- | --- | ---- |
|**[Version]** |  |  |
| rocksdb_version=6.28.0  |  |  |
| options_file_version=1.1  |  |  |
|**[DBOptions]** |  |  |
| max_background_jobs=2|最大的后台线程数目 <br> = max_background_flushes + max_background_compactions  | |
| base_background_compactions=-1|(该选项已不使用) | |
| max_background_compactions=-1 |后台并发compaction线程的最大数量, <br>实际是线程池的最大线程数, compaction的线程池默认为低优先级| |
| strict_bytes_per_sync=false|rocksdb把数据写入到硬盘时为了性能考虑默认情况没有同步flush，<BR>因此异常情况下存在丢失数据的可能，为了对丢失数据数量的可控，需要一些参数来设定刷新的动作。<BR>如果设置true，那么Rocksdb将严格的按照wal_bytes_per_sync和bytes_per_sync的刷盘 <br> 实际的区别在于调用sync_file_range刷盘时<br> 如果为true，每次都刷新完整的一个文件，并且设置 SYNC_FILE_RANGE_WAIT_BEFORE<BR>(sync_file_range函数的一个选项)<BR>如果为false，每次只刷新部分数据 | |
| max_subcompactions=1 | subcompaction的线程最大数,<br>subcompaction用于L0到Ln的压缩控制，由于L0的SST文件大概率key相互覆盖没法采用通用多线程压缩(max_background_compactions), 所以这个参数值只控制L0到Ln的线程数 | |
| avoid_flush_during_shutdown=false |默认情况下，DB关闭时会刷新所有的memtable，<br>如果设置了该选项那么将不会强制刷新，可能造成数据丢失 | |
| writable_file_max_buffer_size=1048576 |WritableFileWriter使用的最大缓冲区大小rocksdb的写缓存，<BR>对于Direct IO模式的话，调优该参数很重要。 | |
| max_background_flushes=-1| 后台flush线程的最大数量, <BR>FLUSH的线程池默认为高优先级(对比max_background_compactions) | |
| wal_bytes_per_sync=0| wal文件每次写满wal_bytes_per_sync文件大小时， <BR>会通过调用sync_file_range来刷新文件，默认值为0表示不生效| |
| delayed_write_rate=16777216|如果发生write stall， 写入的速度将被限制在delayed_write_rate以下| |
|  max_total_wal_size=0|一旦wal的文件超过了max_total_wal_size会强制创建新的wal文件，默认值为0时，<BR>max_total_wal_size = [write_buffer_size *max_write_buffer_number] * 4   ||
| delete_obsolete_files_period_micros=21600000000 |删除过期文件的周期，过期的文件包含sst文件和wal 文件， 默认是6小时(6ULL * 60 * 60 * 1000000) | |
| compaction_readahead_size=0| 压缩过程中预读取硬盘的数据量。如果在非SSD磁盘上运行RocksDB，为了性能考虑则应将其设置为至少2MB。<BR>如果是非零，同时会强制new_table_reader_for_compaction_inputs=true | |