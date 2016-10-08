## ngx_http_upstream_cache 関数
```
static ngx_int_t
ngx_http_upstream_cache(ngx_http_request_t *r, ngx_http_upstream_t *u)
```

### 呼び出し先
* ngx_http_file_cache_create_key

## ngx_http_upstream_process_request 関数
```
static void
ngx_http_upstream_process_request(ngx_http_request_t *r,    ngx_http_upstream_t *u)
```

### 呼び出し先
* ngx_http_upstream_store
* ngx_http_file_cache_update
* ngx_http_upstream_finalize_request


## ngx_http_upstream_store 関数
```
static void
ngx_http_upstream_store(ngx_http_request_t *r, ngx_http_upstream_t *u)
```

一旦中間ファイルを作った後、uriに対応するパスにリネームする。

``ngx_create_temp_file`` で中間ファイルを作って

  u->pipe->temp_file = tf;

で upstream からパイプで中間ファイルに書き込むようにする。

### 呼び出し先
* ngx_create_temp_file
* ngx_http_map_uri_to_path
* ngx_ext_rename_file

### 呼び出し元
* ngx_http_upstream_process_request

## ngx_http_upstream_finalize_request 関数
```
static void
ngx_http_upstream_finalize_request(ngx_http_request_t *r,
    ngx_http_upstream_t *u, ngx_int_t rc)
```

### 呼び出し元
* src/http/ngx_http_upstream.c のあちこち
