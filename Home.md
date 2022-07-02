Welcome to the rocks wiki!

|参数名=默认值 | 含义 | 说明 |
| --- | --- | ---- |
|**[Version]** |  |  |
| rocksdb_version=6.28.0  | rocksdb 版本 |  |
| | | |
|**[DBOptions]** |  |  |
| max_background_jobs=2|最大的后台线程数目 <br> = max_background_flushes + max_background_compactions  | |
| max_background_compactions=-1 |后台并发compaction线程的最大数量, <br>实际是线程池的最大线程数, compaction的线程池默认为低优先级| |
| strict_bytes_per_sync=false|rocksdb把数据写入到硬盘时为了性能考虑默认情况没有同步flush，<BR>因此异常情况下存在丢失数据的可能，为了对丢失数据数量的可控，需要一些参数来设定刷新的动作。<BR>如果设置true，那么Rocksdb将严格的按照wal_bytes_per_sync和bytes_per_sync的刷盘 <br> 实际的区别在于调用sync_file_range刷盘时<br> 如果为true，每次都刷新完整的一个文件，并且设置 SYNC_FILE_RANGE_WAIT_BEFORE<BR>(sync_file_range函数的一个选项)<BR>如果为false，每次只刷新部分数据 | |
| max_subcompactions=1 | subcompaction的线程最大数,<br>subcompaction用于L0到Ln的压缩控制，<BR>由于L0的SST文件大概率keys相互覆盖(L0的文件不是默认就所有sst合并的也是需要计算范围)没法采用通用多线程压缩(max_background_compactions), 所以这个参数值只控制L0到Ln的线程数 (n>=1)| |
| avoid_flush_during_shutdown=false |默认情况下，DB关闭时会刷新所有的memtable，<br>如果设置了该选项那么将不会强制刷新，可能造成数据丢失 | |
| writable_file_max_buffer_size=1048576 |WritableFileWriter使用的最大缓冲区大小rocksdb的写缓存，<BR>对于Direct IO模式的话，调优该参数很重要。 | |
| max_background_flushes=-1| 后台flush线程的最大数量, <BR>FLUSH的线程池默认为高优先级(对比max_background_compactions) | |
| wal_bytes_per_sync=0| wal文件每次写满wal_bytes_per_sync文件大小时， <BR>会通过调用sync_file_range来刷新文件，默认值为0表示不生效| |
| delayed_write_rate=16777216|如果发生write stall， 写入的速度将被限制在delayed_write_rate以下| |
|  max_total_wal_size=0|一旦wal的文件超过了max_total_wal_size会强制创建新的wal文件，默认值为0时，<BR>max_total_wal_size = [write_buffer_size *max_write_buffer_number] * 4   ||
| delete_obsolete_files_period_micros<BR>=21600000000 |删除过期文件的周期，过期的文件包含sst文件和wal 文件， 默认是6小时(6ULL * 60 * 60 * 1000000) | |
| compaction_readahead_size=0| 压缩过程中预读取硬盘的数据量。如果在非SSD磁盘上运行RocksDB，为了性能考虑则应将其设置为至少2MB。<BR>如果是非零，同时会强制new_table_reader_for_compaction_inputs=true | |
| stats_dump_period_sec=600|如果非空，则每隔stats_dump_period_sec秒会打印rocksdb.stats信息到LOG文件 | |
| stats_persist_period_sec=600 |如果非空，则每隔stats_persist_period_sec秒会持久化rocksdb.stats数据导Rocksdb，参考persist_stats_to_disk参数 | |
| stats_history_buffer_size=1048576|如果不为零，则定期获取统计信息快照并存储在内存中，统计信息快照的内存大小上限为stats_history_buffer_size| |
| bytes_per_sync=0|每次sync的数据量，累计到bytes_per_sync会主动flush到磁盘，这个选项是应用到sst文件，wal文件使用wal_bytes_per_sync||
| max_open_files=-1|RocksDB 可以打开文件的句柄数量(主要是sst文件)，这样下次访问的时候就可以直接使用，而不需要重新在打开。<BR>当缓存的文件句柄超过 max_open_files 之后，一些句柄就会被close 掉， 注意句柄close的时候相应sst的index cache 和 filter cache也一起释放了，<BR> cache_index_and_filter_blocks参数会提到。如果使用-1，RocksDB 将一直缓存所有打开的句柄，但这个会造成比较大量的内存开销. ||
| file_checksum_gen_factory=nullptr | 如果用户没有提供校验和生成器工厂，文件校验和将不会被使用。当一个SST文件被创建时，<BR>将创建一个新的文件校验和生成器对象。因此每个创建的FileChecksumGenerator对象将只在一个线程中使用，因此不需要是线程安全的| |
| db_host_id=__hostname__ |一个字符串，用于识别托管数据库的机器。这将作为一个属性写入每一个由数据库写入的SST文件中 | |
| bgerror_resume_retry_interval=1000000 |如果max_bgerror_resume_count>=2，db resume会被多次调用, 这个选项决定在前一次恢复失败并满足重做恢复条件的情况下，要等待多长时间来重试下一次恢复。 | |
| best_efforts_recovery=false|默认情况下，如果在扫描MANIFEST后，MANIFEST中引用的任何表文件丢失，<BR>RocksDB恢复就会失败。开启best_efforts_recove尽最大努力恢复是另一种恢复模式，它试图将数据库恢复到没有丢失文件的最近时间点。<BR>1. 原子冲刷不兼容。<BR>2.如果best_efforts_recovery为true，WAL文件将不会被用于恢复||
| avoid_unnecessary_blocking_io=false |如果设置True，工作线程的操作会避免长时延操作<BR> (比如，ColumnFamilyHandle和Iterator的析构函数不会直接删除过时的文件，<BR>而是安排后台作业来执行此操作）如果是延迟敏感操作，推荐请使用它。 | |
| unordered_write=false |1. rocksdb的数据正常写入流程是，多个线程形成一个queue(也叫write_group)，不在这个queue线程的或者后面来的线程就等待，等待上一个queue所有所有数据写入完成了后，后面的线程也会组织成一个新的queue接着写入 <BR>2. 一个queue的写入分二步，写wal和写mem，默认都统一由当时queue的lead 线程来完成，并且这二步是串行的。因为非当前queue的其它写入线程要一直等待当前queue的全部写入完成才开始执行，导致吞吐量上不去。<BR>3. unordered_write= true 的优化思路是当当前queue的lead写入wal完成后，不用接着写mem而是首先通知当前queue的其它线程让它们自行写入mem，然后通知非当前queue的其它线程，这样其它线程会立马形成新的queue继续写入，新的queue就节省了等待上一个queue写mem的时间！这里做的好处当然可以大大提高吞吐量，但坏处是以前数据的一致性试图就无法保证。因为当前queue的返回了，这个时候mem才开始写，并没有写入完成，这个时候来读就可能读到老的数据| |
| atomic_flush=false|可以同时刷新多个CF，并且变更Meta数据写入到MAINFEST, 如果启动了wal，不建议开起||
| preserve_deletes=false|如果设置true，DB在compation时只会处理删除小于SetPreserveDeletesSequenceNumber的seq，<BR>客户有责任定期调用此方法以延长截止时间。 如果从未调用此方法并且preserve_deletes设置为则将不会处理任何删除操作。 <BR>目前只保留正常删除，不会保留SingleDeletes。这里的应用主要是快照释放处理底层一些的SST文件使用 | |
| allow_ingest_behind=false |打开DB时，如果设置为True，那么后续运行的过程中可以设置ingest_behind选项，<BR>这个选项是不可变的，意味着只能在打开DB时设置，一旦设置就不可更改。而ingest_behind选项的作用<BR> 1. 在于导入外部的sst文件时，如果有重复的key时则跳过它<BR>2.导入的文件数据尽可能的保留在最底层<BR>3. num level要设置为大于等于3| |
| lowest_used_cache_tier=kNonVolatileBlockTier| Secondary Cache是rocksdb新版本的一个功能，在远程读取Rocksdb数据时，可以利用本地的硬盘作为L2cache(L1 Cahe指BlockCache)。<BR> kNonVolatileBlockTier不使用Secondary Cache；   kVolatileTier可以使用 Secondary Cache||
|  avoid_flush_during_recovery=false |这个选项就是字面意思，默认情况下，RocksDB会重放WAL日志，并在DB打开时刷新它们，这可能会产生非常小的SST文件。如果这个选项被启用，RocksDB将尽量避免（但不保证不）在恢复期间刷新 | |
| info_log_level=DEBUG_LEVEL|Info log的日志级别 | |
| access_hint_on_compaction_start=NORMAL | 用于compation的所有的sst input文件，access_hint_on_compaction_start可以设置为{ NONE, NORMAL, SEQUENTIAL, WILLNEED }等4种模式 NONE表示不设置，后三种其它分布对应于posix_fadvise的{POSIX_FADV_NORMAL,POSIX_FADV_SEQUENTIAL, POSIX_FADV_WILLNEED}， 可以优化一些压缩性能| |
| max_bgerror_resume_count = INT_MAX |当出现可重试的IO错误发生时，一个单独的线程调用多少次db resume。可重试的IO错误发生时，SetBGError被调用以处理该错误。如果该错误可以自动恢复（例如，在Flush或WAL写入过程中的可重试IO错误）。则在后台调用db resume来恢复错误。如果这个值为0或负值，db resume将不会被调用 | |
|write_thread_slow_yield_usec=3|线程的上下文切换需要一些成本，为了避免内核切换这里先主动sleep write_thread_slow_yield_usec数来优化如果条件变量还没有满足，再切换，单位微妙。||
| allow_concurrent_memtable_write=true|这个参数有点类似unordered_write，区别是该参数还是在同一个queue，需要等待当前queue的所有线程完成写入，才会通知其它线程，所以这个参数没有数据一致性的问题，最大延迟取决于写mem最慢的线程<BR>如果配置了 allow_concurrent_memtable_write，当lead写完wal后，通知当前queue的每一个线程writer并发单独的写入memtable，<BR>这里需要注意的是，只有当memtable的底层实现为skiplist时才支持并发的写入，其它数据结构不支持！<BR>该配置选项与inplace_update_support或filter_deletes不兼容，建议和enable_write_thread_adaptive_yield配置||
| WAL_ttl_seconds=0 <BR>WAL_size_limit_MB = 0<BR>|这两个字段设置wal的删除方式,  <BR> 1.如果都设置为0，那么满足删除条件时会被立马删除<BR>2.如果WAL_ttl_seconds=0而WAL_size_limit_MB不为0，每10分钟检查一次 WAL文件将，如果总大小大于 大于WAL_size_limit_MB，它们将被删除，从最早的开始，直到满足尺寸限制。最早的文件被删除，直到满足大小限制。所有的空文件都将被删除。<BR>3.如果WAL_ttl_seconds不是0并且WAL_size_limit_MB是0，那么WAL文件将每隔WAL_ttl_seconds / 2检查一次。而那些超过WAL_ttl_seconds的文件将被删除| |
| manual_wal_flush=false|是否人工来控制刷新wal文件，建议配置false，如果设置为true需要主动调用writebuffer来手动flush||
| wal_recovery_mode=kPointInTimeRecovery |WAL在恢复的时候的模式选择，<BR> kTolerateCorruptedTailRecords 一致性要求最高的级别，不允许有任何的IO错误，不能出现一个record的丢失<BR>kAbsoluteConsistency 允许丢失一部分数据，会忽略一些在wal末尾写入失败的请求，数据异常仅限于log文件末尾写入失败。如果出现了其他的异常，都无法进行数据重放<BR>kPointInTimeRecovery 我们在发现WAL有错误时时停止WAL播放<BR>kSkipAnyCorruptedRecords 忽略所有重放遇到的错误，尽可能多的回复数据<BR>四种恢复方式主要的区别在于遇到错误的数据的处理方式，可以选项返回或者跳过等各种策略 | |
| log_file_time_to_roll=0 |DB Info的日志经过log_file_time_to_roll秒的时间会重新创建一个新的文件，默认值为0，表示写在一个文件 | |
| enable_write_thread_adaptive_yield=true |写入数据时，非queue lead线程等待write_thread_max_yield_usec，然后查看queue lead是否通知数据处理完成 ，<BR>如果还没有处理完成然后在互斥锁上阻塞，无论allow_concurrent_memtable_write是否启用，这都可以显著提高并发工作负载的吞吐量。 | |
| recycle_log_file_num=0 |回收日志文件，如果不是0, 我们将重新使用之前写过的log文件，用新的log覆盖之前的数据,<BR>recycle_log_file_num用于多个LOG文件循环使用 | |
| table_cache_numshardbits=6 | table_cache的组织方式是lru，为了查找的加速，所有的table_cache 做了shard数切分，<BR>shard = (2^table_cache_numshardbits), table_cache 对应 一个sst文件||
| max_file_opening_threads=16 |如果 max_open_files = -1, DB 将使用 DB::Open()打开所有文件. <BR> 可以使用这个参数去增加打开文件的线程数比如在进程刚启动时，可以启动多个thread来恢复数据 | |
|allow_data_in_errors=false | 允许用户接收损坏的kv的错误信息。损坏的键和值将被记录在log中，将帮助用户获得有关受影响数据的有用信息。默认情况下，值被设置为false，以防止用户数据泄露 | |
|rate_limiter=nullptr |这个参数的作用和其它参数有些区别，主要是记录在代码里通过NewGenericRateLimiter创建速率控制器的参数，<BR>这样重启的时候可以通过这些参数构建rate_limiter. rate_limiter 是rocksdb用来控制compaction和flush写入速率的工具，<BR>因为过快的写会影响数据的读取，下面是一个参数例子<BR>rate_limiter{id=GenericRateLimiter;mode=kWritesOnly;clock=PosixClock;rate_bytes_per_sec=200;<BR>fairness=10;refill_period_us=1000000;auto_tuned=false;}| |
| use_fsync=false | 默认情况下flush数据到硬盘用fdatasync，如果设置了该选项则用fsync| |
| two_write_queue=false|有点类似unordered_write，但作用于不同的场景，two_write_queue一般是配合二阶段提交使用<BR> 二阶段提交分为Prepare和commit， 在rocksdb里面commit只是写入wal标记和更新相关的seq，<BR>并没有对mem的写入操作；所以two_write_queue的思路是把commit阶段的线程和其它写入线程分隔开，<BR>commit相关的线程用单独的queue(WQ）；而rocksdb正常写入的queue(MQ), 这样可以减少一部分竞争，提升事务性能。2个queue写入wal的时候会有mutex互斥||
|fail_if_options_file_error=false|设置为true，如果没有检测相关的选项文件(OPTIONS-$Num)或选项文件没有正常的正确地持久化。那么DB::Open / CreateColumnFamily / DropColumnFamily SetOptions将失败||
|random_access_max_buffer_size=1048576|win系统使用||
|new_table_reader_for_compaction_inputs=false|为正在compation的sst文件，创建打开新的文件描述符。因为会重复加载一遍内存索引可能会带来更大的内存消耗，<BR>带来的好处是在压缩的过程中读取数据设置不同的模式||
|skip_checking_sst_file_sizes_on_db_open=false|如果设置为true，那么在DB::Open()时将不获取和检查所有sst文件的大小。<BR>paranoid_checks为false时，这个选项会被忽略||
|skip_stats_update_on_db_open=false |如果设置为true，在DB::Open()打开流程的数据恢复时，会跳过更新一些统计信息，这样打开会更快 | |
|persist_stats_to_disk=false | 如果为true，则每隔stats_persist_period_sec自动将统计信息保存到隐藏列族（column family：___ rocksdb_stats_history___, <BR>否则, 写入内存中的结构。 用户可以通过`GetStatsHistory` API进行查询。<BR>如果用户企图在一个已经设置persist_stats_to_disk=true的DB中新建一个cloumn family用相同的名字，<BR>新建column family操作将失败，但是隐藏的column family将继续存活| |
|track_and_verify_wals_in_manifest=false |用于校验wal文件，如果设置为true，WAL文件的日志号和大小会在MANIFEST中记录，那么在DB恢复过程中，如果同步的WAL从磁盘中丢失，或者WAL的大小与MANIFEST中记录的大小不一致，将报告错误并中止恢复 | |
|enable_pipelined_write=false|和默认情况下，当前queue lead线程负责统一写入queue里面的WAL和memtable， <BR>其它非queue lead线程等待通知，如果enable_pipelined_write=true，WAL和memtable分二个队列 lead线程写完WAL后，<BR>然后把当前queue的线程插入到一个新的队列中，这个队列专门负责写Memtable，<BR>这样pipeline的处理可以提升性能。注意这个选项和上面的two_write_queues有点类似，<BR>但区别是很明显的。two_write_queues并没有把wal和mem分开，只是分开Prepare和Commit||
|flush_verify_memtable_count=true |在内存表刷新期间，RocksDB将验证总条目 并与插入其中的计数器进行比较 | |
|log_readahead_size=0 |数据恢复时，预读取的wal文件的数据大小log_readahead_size，对于远程数据恢复比较有用，本地恢复采用默认值就可以 | |
|is_fd_close_on_exec=true |禁止子进程继承父进程打开的文件fd，这个参数和rocksdb本身关系不大，主要是系统层面的，防止出现大量的close wait状态 | |
|experimental_mempurge_threshold=0 | | |
|write_dbid_to_manifest |写入DBID到mainfest文件。历史上DBID一直存储在文件'IDENTITY'里面，<BR>如果设置了该选项那么DBID还会在mainfest保存，因为在拷贝数据过程中'IDENTITY'是一个单独的文件，<BR>所以如拷贝错误的数据，但是'IDENTITY’文件又是正确的。这样就无法直接发现问题。<BR>如果在Mainfest也设置了DBID，这种问题就可以得到解决。 | |
|use_adaptive_mute |mutex锁的优化，节省系统和用户之前的切换，不推荐设置，有兴趣可以了解Mutex PTHREAD_MUTEX_ADAPTIVE_NP选项 | |
|error_if_exists=false |设置为True时，如果在DB::Open时，数据库已经存在则返回一个错误 | |
|write_thread_max_yield_usec=100 |写入数据时，非lead线程与写批处理lead同步将等待write_thread_max_yield_usec，然后在互斥锁上阻塞. (微妙) | |
|enable_thread_tracking=false |跟踪此DB中涉及的线程的状态，可以通过GetThreadList() API查看 | |
|db_write_buffer_size=0 |所有的column families的memtables中的数据总大小，如果超过了该值会被强制刷新这与write_buffer_size不同，<BR>后者强制限制单个memtable | |
|create_missing_column_families=false |设置为True时， 打开DB时，如果某个CF丢失了不存在了，则自动创建 | |
|paranoid_checks=true |如果设置paranoid_checks为True，积极检测数据的一致性，另外任何写入的数据失败(Put, Delete, Merge, Write)，DB切换到只读模式  | |
|create_if_missing=true |设置为True时， 打开DB时，如果DB本身不存在，则自动创建 | |
|wal_filter=nullptr | 功能类似compaction filter，是在数据回复过程时，处理WAL前被调用，可以忽略wal的某些记录 | |
|max_manifest_file_size=1073741824 |mainfest文件的最大大小，如果超过max_manifest_file_size会重新创建一个新的文件，源文件将被删除 | |
|allow_2pc=false |如果设置为false，DB数据恢复的过程中遇到WAL如有Prepare流水恢复将失败； 因此如果业务有二阶段提交要开启它| |
|use_direct_io_for_flush_and_compaction |在后台刷新和合并数据时使用DIRECT IO模式 | |
|manifest_preallocation_size=4194304 |预分配文件的大小，通过系统调用fallocate， 通过预先分配一个较大磁盘空间<BR>1. 防止实时写入manifest时磁盘空间不够<BR>2. 降低随机IO，提升写入性能<BR><BR>3. 刷新数据可以使用fdatasync提升性能| |
|use_direct_reads=false |use_direct_reads设置为true， 当compation时，使用DIRECT_IO模式来读取数据 | |
|allow_fallocate=true |如果配置为false，调用fallocate会被忽略 | |
|max_write_batch_group_size_bytes=1048576 |一次batch 写WAL或memtable写入的最大字节数限制 | |
|keep_log_file_num=1000 |保留Info log的最大文件个数 | |
|allow_mmap_reads=false |读取sst文件时，调用mmap系统调用来读取sst文件，提升性能 | |
|max_log_file_size=0 |DB Info的日志最大值，如超过会重现创建一个新文件，默认值为0，表示所有的Log都在一个文件 | |
|allow_mmap_writes=false |参考allow_mmap_reads，一个读一个写 | |
|advise_random_on_open=true |如果设置为true，将在打开sst文件时通过fadvise系统调用提示底层文件系统文件访问模式是随机的，主要影响底层的预读取 | |
| | | |
|**[CFOptions "ColumnFamily"]** | | |
|compression_opts =<BR>{max_dict_buffer_bytes=0;enabled=false;<BR>parallel_threads=1;zstd_max_train_bytes=0;strategy=0;<BR>max_dict_bytes=0;level=32767;window_bits=-14;}| 压缩算法相关，compression_opts本身是一个结构体，里面的字段可以设置不用的压缩算法| |
|bottommost_compression=kDisableCompressionOption |文件的最底层的压缩算法，通常来说最底层的文件非常多而且比较冷，所以一般采用压缩比例比较高的算法 | |
|enable_blob_files=false|如果true，开启KV分离，rocksdb最新版本目前支持KV分离，KV分离后compaction的数据会大大降低 | |
|min_blob_size=0 |单个key kv分离的阈值，只有value的size大于该值时才做分离 | |
|enable_blob_garbage_collection=false |如果true，开启blob文件的gc | |
|blob_file_size=268435456 |blob文件最大的size，超过该值后会切换blob文件 | |
|blob_garbage_collection_age_cutoff=0.250000 | GC逻辑用来确定哪些blob文件应该被GC。<BR>例如，默认值为0.25，向RocksDB发出信号，最老的25%的blob文件中的blob应该被GC。<BR>这个参数可以被调整，以调整写放大和空间放大之间的权衡。||
|blob_compression_type=kNoCompression |对blob文件使用的压缩类型。所有blob都使用相同的算法进行压缩。 | |
|blob_compaction_readahead_size=0 |和sst一样，blob文件也需要定期compaction，这里的值就是预读取blob文件的数值大小 | |
|blob_garbage_collection_force_threshold<BR>=1.000000 |单个blob文件已数据失效的比例，如果最老的blob文件中的垃圾比例超过了这个阈值，就会被安排压缩，<BR>以强制收集相关的blob文件，假设它们都符合上述blob_garbage_collection_age_cutoff的值 | |
|sample_for_compression=0 |用于作为压缩数据采样报告<BR>如果设置为N，那么每隔N个block会有一个block用来做压缩训练采样，压缩数据报告会打印出来 | |
|periodic_compaction_seconds=0|如果参数大于0，sst文件定期Compation的时间间隔。<BR>rocksdb会选择超时的sst文件做一次compaction<BR>一般场景是配合compaction filter使用。比如compaction filter可以设置过期的key删除，<BR>这样compaction的过程中主动清理一些过期的key，释放磁盘空间| |
| ttl=2592000 |创建时间超过TTL值的sst将被可能选择参与Compation或者删除.1.支持level和fifo，<BR> 但是在level时，最底层的sst文件不能被选择，fifo的动作是是删除操<BR>2. max_open_files 要设置为-1 | |
|compression=kNoCompression |sst数据压缩的默认格式，如果没有特别指定的参数说明 | |
|max_sequential_skip_in_iterations=8 |在遍历数据的时候需要跳过不符合条件的InternalKeykey，<BR>如果超过了max_sequential_skip_in_iterations个数，那么就不再遍历而是采用seek的方法 | |
| max_bytes_for_level_multiplier_additional<BR>=1:1:1:1:1:1:1 |每一层的文件总大小的乘数数组。具体的计算方法:<BR>Target_Size(Ln+1) = Target_Size(Ln) * max_bytes_for_level_multiplier * max_bytes_for_level_multiplier_additional[n].  | |
| max_bytes_for_level_multiplier=10.000000 |每一层相比上一层的文件总大小的递增参数，默认是10，L0一般和L1大小相当，<BR>比如L2大小 = L1大小 * max_bytes_for_level_multiplier | |
|max_bytes_for_level_base=268435456 |L1层的最大容量（所有sst文件大小之和），超过该容量就会触发compaction。 | |
|memtable_whole_key_filtering=false |如设置true, 在memtable创建bloomfilter，其中映射的key是memtable的完整key名，<BR>所以这个配置和memtable_prefix_bloom_size_ratio冲突，如果memtable_prefix_bloom_size_ratio非0，则这个配置不生效 | |
| max_successive_merges=0 |在memtable， 同一个key连续执行merge操作的最大次数 | |
| inplace_update_num_locks=10000 |如果inplace_update_support设置为true，这个参数是使用locks的数量 | |
|arena_block_size=1048576 |RocksDB有自己的内存分配机制，称为Arena. Arena由固定的inline_block_和动态的blocks_组成。<BR> inline_block_固定为2048bytes,blocks_由一系列的block组成，这些block大小一般为KBlockSize, <BR>但从arena申请较大内存时(> KBlockSize/4)单独分配一个所申请大小的block.<BR> KBlockSize由参数arena_block_size指定，arena_block_size 不指定时默认为write_buffer_size的1/8 | |
|target_file_size_multiplier=1 |每层的SST文件 size 都会比当前层大 target_file_size_multiplier 倍，<BR>默认 target_file_size_multiplier 是 1，也就是每层的 SST 文件都是一样的 | |
|prefix_extractor=nullptr |用于前缀遍历，提升遍历性能 | |
|max_write_buffer_number=2 |最大 memtable 的个数，包含mem和imm。如果满了，RocksDB 就会停止后续的写入。通常这都是写入太快但是 flush 不及时造成的 | |
|level0_stop_writes_trigger=36 |当level0的文件数大于该值，会拒绝写入 | |
|level0_slowdown_writes_trigger=20 |当level0的文件数大于该值，会降低写入速度。 | |
|compaction_filter |压缩过滤器,代码自定义，compaction调用 | |
|write_buffer_size=67108864 |memtable 的最大 size，如果超过了这个值，<BR>RocksDB 就会将其变成 immutable memtable，并创建另一个新的 memtable | |
|memtable_huge_page_size=0 |使用linux hugepage来分配内存， 默认0使用malloc来从正常堆上面分配||
|max_compaction_bytes=1677721600 |一次 compaction 的最大操作数据量 | |
|hard_pending_compaction_bytes_limit<BR>=274877906944|write stop阈值，如果compaction的数据量超过这个阈值，所有的写入操作会被停止 | |
|soft_pending_compaction_bytes_limit<BR>=68719476736 |write stall阈值，如果compaction的数据量超过这个阈值，<BR>写入操作的速率将会被控制在delayed_write_rate | |
|target_file_size_base=67108864 |L1文件的SST大小，单个SST由多个block构成，因为单个block的大小(参数block_size)只是一个尽量靠拢值，<BR>所以这个值也是一个尽量靠拢值，如果某个block超大也会导致单个sst超大 | |
|paranoid_file_checks=false|如果为true，在写完每个SST文件后，重新打开它并读取所有的键，检查所有的键和值的哈希值<BR>感觉没必须要！ | |
|check_flush_compaction_key_order=true |在刷新或压实过程中，检查插入到输出文件中的键是否符合顺序 | |
|disable_auto_compactions=false |如果设置true，则禁止自动compaction，只能手动compaction| |
|memtable_prefix_bloom_size_ratio=0.000000 |如果设置了prefix_extractor并且memtable_prefix_bloom_size_ratio不为0，<BR>则为memtable创建一个前缀bloomfilter，其大小为<BR>write_buffer_size * memtable_prefix_bloom_size_ratio，最大值为0.25 | |
|report_bg_io_stats=false |如果为true，在flush和compaction过程中，对IO状态做统计 | |
|compaction_pri=kMinOverlappingRatio | level compation时选择某一层的一个文件的策略，有以下几种<BR>kByCompensatedSize：优先选择被删除Key最多的，<BR>kOldestLargestSeqFirst：优先选择seq最大的sst参与，因为seq越大，说明里当前写入的时间越短，所以这个选项比较适合写入热点集中的场景<BR>kOldestSmallestSeqFirst:  优先选择seq最小的sst参与，因为seq越小，说明里当前写入的时间越长，选择冷数据参与compaction<BR> kMinOverlappingRatio：优先选择和下层key范围重叠率最小的文件去compact。可以降低写放大。 | |
| compaction_filter_factory=nullptr |构建compaction_filter的工厂类，允许应用程序在后台压缩期间修改/删除键值。需要用户主动创建，如果使用多线程压缩，则每个创建的CompactionFilter将只在单个线程中使用 | |
| comparator=leveldb.BytewiseComparator |key字符串的比较大小的使用接口方法，代码里可硬编码 | |
|sst_partitioner_factory=nullptr | | |
| bloom_locality=0 |调优bloom过滤器以最小化内存访问PlainTableReader格式才会用到这个参数,其它可忽略| |
| compaction_style=kCompactionStyleLevel |compaction的算法，主流的有kCompactionStyleLevel(默认)， kCompactionStyleUniversal | |
|min_write_buffer_number_to_merge=1 |在 flush 到 level 0 之前，最少需要被 merge 的 memtable 个数。如果这个值是2，那么当至少有两个 immutable 的 memtable 的时候，RocksDB 会将这两个 immutable memtable 先 merge，在 flush 到 level 0 | |
|max_write_buffer_size_to_maintain=0 |内存中维护的写历史记录的最大大小,<BR>包括当前的 Mem、不可变Mem以及已经flush完毕但还未删除的Mem。<BR>RocksDB 将会尽量保持内存中有这么多的数据。<BR>如果删除一个已经flush的Mem 将导致历史数据占用的内存空间低于设定的阈值那么 RocksDB 将不会删除这个 MemTable。<BR>下面是来自源代码的举例<BR>如果设置阈值为32M<BR>1. mem:64M， 不可变mem:64M, 0个flush mem，那么没有数据会被删除<BR>2. mem:16M， 0个不可变mem，flush mem：64M，那么flush mem不会被删除，因为删了flush mem后，16M < 32M<BR>3. mem:24M,  1个不可变mem:16M，1个flush mem:16M, 那么flush mem会被删除，因为删了flush mem后，(24M + 16M) > 32M<BR>如果设置为0， memtable 被 flush完成后会立刻被删除 | |
|max_write_buffer_number_to_maintain=0 |MemTable被flush到磁盘后，最多可以在内存中保留几个MemTable。如果为0时，表示flush之后立马释放内存 | |
|merge_operator=nullptr | merge_operator是rocksdb提供的一种延迟写操作(Read-Modify-Write), 用于提升较为频繁的修改数据的性能，rocksdb提供一个merge_operator基类， 业务继承这个基类来实现相关的逻辑，这里为业务实现的类名| |
|memtable_factory=SkipListFactory |memtable的格式配置，可以配置skiplist、hashskiplist、HashLinkList等 | |
|memtable_insert_with_hint_prefix_extractor<BR>=nullptr | | |
|num_levels=7 |SST文件最大的分层个数 | |
|force_consistency_checks=true|在Debug模式下，RocksDB会在LSM每次发生变化（Flush, Compaction, AddFile）时对LSM运行一致性检查。当这个选项为真时，这些检查在Release模式下也被启用 | |
|optimize_filters_for_hits=false |该选项的优化出发点是针对能命中的场景来优化，当前而言如果开启该选项(设置true)，<BR>那么最后一层的bloom filter将会关闭，可以认为查找到最后一层一定会命中！ | |
|level_compaction_dynamic_level_bytes=false | 如果设置为true，将改变rocksdb compaction的方法； 传统的compaction是从L1满了到L2，L2满了到L3，依次存放。<BR>这种方法可能导致某个时间段的很大的空间放大效应，如果某个底层的阈值一直没有触发的话。<BR>如果设置为true，那么compaction的时候sst优先到放到最底层，然后通过最底层的数据大小重新计算每一层的数据compaction阈值，<BR>导致的结果是大多数数据都被放到底层，顶层的数据比较少，空间放大比较小。<BR>对于日志类型的还是比较适合的,非常详细的说明参考rocksdb wiki Leveled-Compaction章节 | |
|inplace_update_support=false |原位置更新，这个是比较有意思的选项，internal_key = userkey + seq + type，<BR>默认情况下每次写入都是新的internal_key插入到mem<BR>如果inplace_update_support=true，那么新的internal_key不是采用插入的方式，<BR>而是原地覆盖原来的internal_key，这样做的好处就是很节省空间，如果有热点的情况下还能提升性能，坏处就是一致性不再保证，<BR>snapshot or iterator也不再支持，毕竟原来的数据已经不存在乐。<BR>原地覆盖的条件：1.mem 已经存在这个key <BR> 2.当前的internal_key占用内存空间比老的小，不然就覆盖其它key<BR> 3.老的internal_key的type是put| |
|table_factory=BlockBasedTable|配置sst的文件格式，常用的BlockBasedTable、PlainTable、CuckooTable  | |
| | | |
|**[TableOptions/BlockBasedTable "default"]** | | |
|pin_top_level_index_and_filter=true |如果设置为true并且cache_index_and_filter_blocks=true，<BR>那么当index_type=kTwoLevelIndexSearch时，第一级索引会被一直cache直到相关的sst文件关闭| |
|block_align=false | 如果设置true，block数据块大小将按照min(block_size,page_size) 值来对齐| |
|read_amp_bytes_per_bit=0 |用来统计实时读放大的一个参数，如果设置为N，那么当加载一个block时，会创建一个(blocksize/N/8)大小的bitmap,<BR>统计信息 = <BR> options.statistics->getTickerCount(READ_AMP_TOTAL_READ_BYTES)) / <BR>options.statistics->getTickerCount(READ_AMP_ESTIMATE_USEFUL_BYTES));| |
|verify_compression=false |用它来检测压缩算法中的错误 | |
|enable_index_compression=true |以压缩格式存储索引块到硬盘上| |
|reserve_table_builder_memory=false | | |
|whole_key_filtering=true |sst filter_block,按照完整的key名来写入映射数据 | |
|max_auto_readahead_size=262144 |预先读取block数据的量，需要遍历sst数据的话可以设置，可提升性能 | |
|optimize_filters_for_memory=false | | |
|index_block_restart_interval=1 |默认值为1的意思是sst需要为每一个data_block都创建一个索引，<BR>和block_restart_interval参数作用场景不一样 | |
|prepopulate_block_cache=kDisable | | |
|block_restart_interval=16 |block内部kv的存储，为了节省空间，都会共享key的前缀。读取key的时候需要拼接共享的前缀+非共享数据。<BR>这里的配置来表明多少个连续的key来选取共享一个前缀，经过block_restart_interval个key之后，<BR>重新选择一个前缀第一个key的共享前缀为0, 并在restart数组插入一条定位记录| |
|block_size=4096|单个block的大小，这个大小只是尽量靠拢值，实际中因为key的大小不一，可能导致单个block非常大！ | |
|format_version=5|BlockBasedTable的数据格式，目前有1~5种格式 | |
|partition_filters=false |参考index_type=kTwoLevelIndexSearch，原理一样只不过这个参数控制filter_block<BR>这个参数如果设置true，需要同同时设置index_type=kTwoLevelIndexSearch才能生效 | |
|block_size_deviation=10 |这是一个百分比参数<BR>如果当前空间，((block_size-当前大小) / block_size) < block_size_deviation <BR>,那么当前block将会关闭，新的key将写入下一个block；否则还是写入当前block | |
|no_block_cache=false |是否设置block_cache，保持默认值就好 | |
|checksum=kCRC32c |指定数据的校验类型。新创建的sst将使用这种校验和类型的保护。旧的表文件仍然可读。即使它们有不同的校验和类型。 | |
|data_block_hash_table_util_ratio<BR>=0.750000 |当采用data_block_index_type= kDataBlockBinaryAndHash <BR> #keys/#buckets 的比值，越小冲突就越小,但是需要的空间就越大，建议采用默认值 | |
|index_shortening=kShortenSeparators |感慨rocksdb的参数为啥这么细。 sst在创建index的时候，为每个block除了会有一个offset字段外还会有一个key字段，这个key默认配置下是在范围 (当前block最大key,下个block最小key) 取一个动态key就可以，rocksdb为了节省空间一般会取巧的取一个比较短的key，举个例子<BR>如果当前block的最大key:"xabcdcdfhello12345"; 下一个block的最小key:"xxbcdcdfworld8765"，那个这个索引key可能就是"xd"，这样比较省空间；<BR>但这样做可能带来的问题是，如果要从"xc"开始遍历，当前block就需要读取起来，不能很明确的排除当前block是否有"xc"这个key。<BR> 如果设置为index_shortening=kNoShortening，这个索引key就会选当前block的最后一个key("xabcdcdfhello12345") ,在遍历的时候可以很明确排除一些浪费读。个人感觉还是保持默认比较好| |
|data_block_index_type<BR>=kDataBlockBinarySearch |设置datablock内部索引类型，这个选项指的就是单个block的restart数组的组织方式，注意和下面的选项"index_type"的区别 <BR>kDataBlockBinarySearch(默认)， 默认的采用二分法restart数组查找，有可能多次miss，<BR>kDataBlockBinaryAndHash，先采用hash直接定位到具体的restart数组位置；如果hash冲突定位不到，则退化成原始的二分法查找. 如果有大量的随机读推荐开启kDataBlockBinaryAndHash | |
|filter_policy=nullptr |配置Db的bloomfliter，<BR>一般是手段在代码里手动创建，创建示例:<BR>options.table_factory.reset(NewBlockBasedTableFactory(table_options)); | |
|index_type=kBinarySearch |这里的index_type是指sst文件的index_block的组织方式<BR> 一般来说index_block比data_block大1到2个数量级，每次读取数据必须要先加载index_block, 当cache_index_and_filter_blocks=false<BR> index数据放在堆上，并不会主动淘汰数据；如果大量的随机读的话，首先会导致严重的读放大，另外可能导致rocksdb不明原因的占据大量的物理内存<BR>当cache_index_and_filter_blocks=true，index_block会和block_cache竞争内存资源，因为index_block大1~2个数量级会导致原来大量的block_cache被淘汰导致cache miss，反而影响读取性能。<BR>如上如果有大量的随机读可以设置index_type=kTwoLevelIndexSearch,启用index分片，index_block会被分片为多个小 block，并会配备一个索引 | |
|metadata_block_size=4096 |参考上面的index_type的原因，当index_type=IndexType::kTwoLevelIndexSearch，<BR>相关metablock会被分片，这个参数是单个分片的大小 | |
|cache_index_and_filter_blocks_with_high_priority=true |配置RocksDB高优先cache index和filter，优先剔除data_block cache_index_and_filter_blocks = true 时建议要设置 | |
|pin_l0_filter_and_index_blocks_in_cache=false|如果设置为true并且cache_index_and_filter_blocks=true，<BR>那么L0层的index和filter相关数据会被一直cache,直到对应的sst文件关闭才释放 | |
|cache_index_and_filter_blocks=false |是否把index/filter block保存到block cache中。如果为true，则保存到block cache中，可能会被LRU算法淘汰出内存。如果为false，index/filter block缓存在堆上，数量上限由max_open_files选项控制。<BR>可以参考index_type一起看| |
| | | |
|**Note:**|**有很多参数限于篇幅，后面会专门写相关文章来说明...**|



















