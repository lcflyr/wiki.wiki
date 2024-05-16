postgresql增加profiler功能

在postgresql.conf文件中设置以下参数：
logging_collector = on
log_directory = 'pg_log'
log_filename = 'postgresql-%Y-%m-%d_%H%M%S.log'
log_statement = 'all'
log_line_prefix = '%m [%p] %q %u %d %a %r %e '
