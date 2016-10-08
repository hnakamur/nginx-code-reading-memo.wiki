## function ngx_http_upstream_init
```
void
ngx_http_upstream_init(ngx_http_request_t *r)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L484-L485)

### 呼び出し先
* [ngx_http_upstream_init_request](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_init_request)

## function ngx_http_upstream_init_request
```
static void
ngx_http_upstream_init_request(ngx_http_request_t *r)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L521-L522)

### 呼び出し元
* [ngx_http_upstream_init](src-http-ngx_http_upstream.c#function-ngx_http_upstream_init)

### 呼び出し先
* [ngx_http_upstream_cache](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_cache)
* [ngx_http_upstream_connect](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_connect)
* [ngx_http_upstream_resolve_handler](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_resolve_handler) 直接呼び出しではなく構造体のフィールドにセット

## function ngx_http_upstream_cache
```
static ngx_int_t
ngx_http_upstream_cache(ngx_http_request_t *r, ngx_http_upstream_t *u)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L777-L778)

### 呼び出し先
* [ngx_http_file_cache_create_key](src-http-ngx_http_file_cache.c#function-ngx_http_file_cache_create_key)


## function ngx_http_upstream_resolve_handler
```
static void
ngx_http_upstream_resolve_handler(ngx_resolver_ctx_t *ctx)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L1029-L1030)

### 呼び出し元
* [ngx_http_upstream_init_request](src-http-ngx_http_upstream.c#function-ngx_http_upstream_init_request)

### 呼び出し先
* [ngx_http_upstream_connect](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_connect)

## function ngx_http_upstream_connect
```
static void
ngx_http_upstream_connect(ngx_http_request_t *r, ngx_http_upstream_t *u)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L1341-L1342)

### 呼び出し元
* [ngx_http_upstream_init_request](src-http-ngx_http_upstream.c#function-ngx_http_upstream_init_request)
* [ngx_http_upstream_resolve_handler](src-http-ngx_http_upstream.c#function-ngx_http_upstream_resolve_handler)
* [ngx_http_upstream_next](src-http-ngx_http_upstream.c#function-ngx_http_upstream_next)

### 呼び出し先
* [ngx_http_upstream_ssl_init_connection](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_ssl_init_connection)
* [ngx_http_upstream_send_request](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_send_request)


## function ngx_http_upstream_ssl_init_connection
```
static void
ngx_http_upstream_ssl_init_connection(ngx_http_request_t *r,
    ngx_http_upstream_t *u, ngx_connection_t *c)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L1486-L1488)

### 呼び出し元
* [ngx_http_upstream_send_request_handler](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_send_request_handler)
* [ngx_http_upstream_connect](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_connect)

### 呼び出し先
* [ngx_http_upstream_ssl_handshake](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_ssl_handshake)

## function ngx_http_upstream_ssl_handshake
```
static void
ngx_http_upstream_ssl_handshake(ngx_connection_t *c)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L1567-L1568)

### 呼び出し元
* [ngx_http_upstream_ssl_init_connection](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_ssl_init_connection)

### 呼び出し先
* [ngx_http_upstream_send_request](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_send_request)

## function ngx_http_upstream_send_request
```
static void
ngx_http_upstream_send_request(ngx_http_request_t *r, ngx_http_upstream_t *u,
    ngx_uint_t do_write)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L1795-L1797)

### 呼び出し元
* [ngx_http_upstream_connect](src-http-ngx_http_upstream.c#function-ngx_http_upstream_connect)
* [ngx_http_upstream_ssl_handshake](src-http-ngx_http_upstream.c#function-ngx_http_upstream_ssl_handshake)
* [ngx_http_upstream_send_request_handler](src-http-ngx_http_upstream.c#function-ngx_http_upstream_send_request_handler)
* [ngx_http_upstream_read_request_handler](src-http-ngx_http_upstream.c#function-ngx_http_upstream_read_request_handler)

### 呼び出し先
* [ngx_http_upstream_process_header](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_process_header)

## function ngx_http_upstream_send_request_handler
```
static void
ngx_http_upstream_send_request_handler(ngx_http_request_t *r,
    ngx_http_upstream_t *u)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L2001-L2003)

### 呼び出し先
* [ngx_http_upstream_ssl_init_connection](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_ssl_init_connection)
* [ngx_http_upstream_send_request](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_send_request)


## function ngx_http_upstream_read_request_handler
```
static void
ngx_http_upstream_read_request_handler(ngx_http_request_t *r)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L2038-L2039)

### 呼び出し先
* [ngx_http_upstream_send_request](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_send_request)


## function ngx_http_upstream_process_header
```
static void
ngx_http_upstream_process_header(ngx_http_request_t *r, ngx_http_upstream_t *u)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L2060-L2061)

### 呼び出し元
* [ngx_http_upstream_send_request](src-http-ngx_http_upstream.c#function-ngx_http_upstream_send_request)

### 呼び出し先
* [ngx_http_upstream_send_response](src-http-ngx_http_file_cache.c#function-ngx_http_upstream_send_response)

## function ngx_http_upstream_send_response
```
static void
ngx_http_upstream_send_response(ngx_http_request_t *r, ngx_http_upstream_t *u)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L2685-L2686)

### 呼び出し元
* [ngx_http_upstream_process_header](src-http-ngx_http_upstream.c#function-ngx_http_upstream_process_header)

### 呼び出し先
* [ngx_http_upstream_process_downstream](src-http-ngx_http_upstream.c#function-ngx_http_upstream_process_downstream) 直接呼び出しではなく構造体のフィールドにセット
* [ngx_http_upstream_process_upstream](src-http-ngx_http_upstream.c#function-ngx_http_upstream_process_upstream)


## function ngx_http_upstream_process_downstream
```
static void
ngx_http_upstream_process_downstream(ngx_http_request_t *r)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L3616-L3617)

### 呼び出し先
* [ngx_http_upstream_process_request](src-http-ngx_http_upstream.c#function-ngx_http_upstream_process_request)

## function ngx_http_upstream_process_upstream
```
static void
ngx_http_upstream_process_upstream(ngx_http_request_t *r,
    ngx_http_upstream_t *u)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L3690-L3692)

### 呼び出し先
* [ngx_http_upstream_process_request](src-http-ngx_http_upstream.c#function-ngx_http_upstream_process_request)

## function ngx_http_upstream_process_request
```
static void
ngx_http_upstream_process_request(ngx_http_request_t *r,
    ngx_http_upstream_t *u)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L3758-L3760)

### 呼び出し元
* [ngx_http_upstream_process_downstream](src-http-ngx_http_upstream.c#function-ngx_http_upstream_process_downstream)
* [ngx_http_upstream_process_upstream](src-http-ngx_http_upstream.c#function-ngx_http_upstream_process_upstream)

### 呼び出し先
* [ngx_http_upstream_store](src-http-ngx_http_upstream.c#function-ngx_http_upstream_store)
* [ngx_http_file_cache_update](src-http-ngx_http_file_cache.c#function-ngx_http_file_cache_update)
* [ngx_http_upstream_finalize_request](src-http-ngx_http_upstream.c#function-ngx_http_upstream_finalize_request)


## function ngx_http_upstream_store
```
static void
ngx_http_upstream_store(ngx_http_request_t *r, ngx_http_upstream_t *u)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L3852-L3853)

一旦中間ファイルを作った後、uriに対応するパスにリネームする。

`ngx_create_temp_file` で中間ファイルを作って

  u->pipe->temp_file = tf;

で upstream からパイプで中間ファイルに書き込むようにする。

### 呼び出し元
* [ngx_http_upstream_process_request](src-http-ngx_http_upstream.c#function-ngx_http_upstream_process_request)

### 呼び出し先
* ngx_create_temp_file
* ngx_http_map_uri_to_path
* ngx_ext_rename_file

## function ngx_http_upstream_next
```
static void
ngx_http_upstream_next(ngx_http_request_t *r, ngx_http_upstream_t *u,
    ngx_uint_t ft_type)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L3941-L3943)

### 呼び出し先
* [ngx_http_upstream_connect](src-http-ngx_http_upstream.c#function-ngx_http_upstream_connect)


## function ngx_http_upstream_finalize_request
```
static void
ngx_http_upstream_finalize_request(ngx_http_request_t *r,
    ngx_http_upstream_t *u, ngx_int_t rc)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_upstream.c#L4085-L4087)

### 呼び出し元
* [ngx_http_upstream_process_request](src-http-ngx_http_upstream.c#function-ngx_http_upstream_process_request)
* src/http/ngx_http_upstream.c のあちこち
