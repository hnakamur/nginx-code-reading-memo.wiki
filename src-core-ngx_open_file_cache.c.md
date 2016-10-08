## function ngx_open_cached_file
```
ngx_int_t
ngx_open_cached_file(ngx_open_file_cache_t *cache, ngx_str_t *name,
    ngx_open_file_info_t *of, ngx_pool_t *pool)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/core/ngx_open_file_cache.c#L143-L145)

### 呼び出し先
* ngx_open_file_lookup

### 呼び出し元
* ngx_http_file_cache_open
