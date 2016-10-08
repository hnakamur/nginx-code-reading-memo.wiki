## function ngx_http_file_cache_create_key
```
void
ngx_http_file_cache_create_key(ngx_http_request_t *r)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_file_cache.c#L226-L227)

キャッシュのキーを作成する。
`r->cache->keys` の各要素を順に md5 でハッシュ化し `r->cache->key` と `r->cache->main` に設定する。

### 呼び出し元
* [ngx_http_upstream_cache](src-http-ngx_http_upstream.c#function-ngx_http_upstream_cache)


## function ngx_http_file_cache_open
```
ngx_int_t
ngx_http_file_cache_open(ngx_http_request_t *r)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_file_cache.c#L263-L264)

`c->reading` が 0 以外なら ngx_http_file_cache_read を実行して関数を抜ける。

ngx_http_file_cache_exists を呼んで有効なキャッシュが存在するか確認する。
キャッシュが存在したかどうかに応じて追加の判定を行い rv というローカル変数に
NGX_HTTP_CACHE_SCARCE か NGX_DECLINED を設定する。
追加の判定によっては NGX_HTTP_CACHE_SCARCE を戻り値として関数を抜ける。

ngx_open_cached_file を呼んでキャッシュファイルが開けた場合は
ngx_http_file_cache_read を呼んでファイルからキャッシュを読み出して関数を抜ける。

ngx_open_cached_file を呼んでキャッシュファイルが開けなかった場合は
rv が NGX_DECLINED だったときは ngx_http_file_cache_lock を実行して関数を抜ける。
rv が NGX_DECLINED 以外だったときは rv をそのまま返す。

### 呼び出し先
* [ngx_http_file_cache_read](src-core-ngx_open_file_cache.c#function-ngx_http_file_cache_read)
* [ngx_http_file_cache_exists](src-core-ngx_open_file_cache.c#function-ngx_http_file_cache_exists)
* [ngx_open_cached_file](src-core-ngx_open_file_cache.c#function-ngx_open_cached_file)

### 呼び出し元
* [ngx_http_upstream_cache](src-http-ngx_http_upstream.c#function-ngx_http_upstream_cache)
* [ngx_http_file_cache_reopen](src-core-ngx_open_file_cache.c#function-ngx_http_file_cache_reopen)

## function ngx_http_file_cache_reopen
```
static ngx_int_t
ngx_http_file_cache_reopen(ngx_http_request_t *r, ngx_http_cache_t *c)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_file_cache.c#L1202-L1203)

最後に ngx_http_file_cache_open を呼び出す。

## function ngx_http_file_cache_exists
```
static ngx_int_t
ngx_http_file_cache_exists(ngx_http_file_cache_t *cache, ngx_http_cache_t *c)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_file_cache.c#L814-L815)

`cache` 内に `c->key` の有効なキャッシュノードが存在するかを返す。

### 戻り値
* NGX_OK: 有効なキャッシュノードが存在する場合
* NGX_DECLINE: キャッシュノードは存在するが有効期間を過ぎていた場合 
* NGX_AGAIN: ?
* NGX_ERROR: プールからのキャッシュノードのメモリ割り当てに失敗した場合

### 呼び出し先
* [ngx_http_file_cache_lookup](src-core-ngx_open_file_cache.c#function-ngx_http_file_cache_lookup)


### 呼び出し元
* ngx_http_file_cache_create
* [ngx_http_file_cache_open](src-core-ngx_open_file_cache.c#function-ngx_http_file_cache_open)
* ngx_http_file_cache_update_variant

## function ngx_http_file_cache_lookup
```
static ngx_http_file_cache_node_t *
ngx_http_file_cache_lookup(ngx_http_file_cache_t *cache, u_char *key)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_file_cache.c#L962-L963)

`cache` 内でキーに対応するキャッシュを取得して返す。無い場合は NULL を返す。

### 呼び出し元
* ngx_http_file_cache_add
* [ngx_http_file_cache_exists](src-core-ngx_open_file_cache.c#function-ngx_http_file_cache_exists)


## function ngx_http_file_cache_update
```
void
ngx_http_file_cache_update(ngx_http_request_t *r, ngx_temp_file_t *tf) 
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_file_cache.c#L1348-L1349)

キャッシュファイルを中間ファイルから最終的なファイル名にリネームする。

### 呼び出し元
* [ngx_http_upstream_process_request](src-http-ngx_http_upstream.c#function-ngx_http_upstream_process_request)


## function ngx_http_file_cache_read
```
static ngx_int_t
ngx_http_file_cache_read(ngx_http_request_t *r, ngx_http_cache_t *c)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_file_cache.c#L524-L525)

ngx_http_file_cache_aio_read を呼んでキャッシュファイルを読み込む。
読み取った後いくつかのチェックを行う。
キャッシュのvaryが一致しなかった場合は ngx_http_file_cache_reopen を呼び出して関数を抜ける。

### 呼び出し先
* [ngx_http_file_cache_aio_read](src-core-ngx_open_file_cache.c#function-ngx_http_file_cache_aio_read)
* [ngx_http_file_cache_reopen](src-core-ngx_open_file_cache.c#function-ngx_http_file_cache_reopen)

### 呼び出し元
* [ngx_open_cached_file](src-core-ngx_open_file_cache.c#function-ngx_open_cached_file)

## function ngx_http_file_cache_aio_read
```
static ssize_t
ngx_http_file_cache_aio_read(ngx_http_request_t *r, ngx_http_cache_t *c)
```
[ソース](https://github.com/nginx/nginx/blob/4c4fdc475450d4faa5a996ff0087ef005ee8a232/src/http/ngx_http_file_cache.c#L661-L662)

NGX_HAVE_FILE_AIO か NGX_THREADS が定義されていたら
ngx_http_get_module_loc_conf を呼んで ngx_http_core_module の設定情報を取得。

NGX_HAVE_FILE_AIO が定義されていて aio を使う設定になっていたら
ngx_file_aio_read を呼んでキャッシュファイルを読み込む。
戻り値が NGX_AGAIN 以外なら ``c->reading`` に 0 を設定し、 NGX_AGAIN なら ``c->reading`` に 1 を設定する。

NGX_THREADS が定義されていて aio_threads を使う設定になっていたら
ngx_thread_read を呼んでキャッシュファイルを読み込む。
戻り値が NGX_AGAIN 以外なら ``c->reading`` に 0 を設定し、 NGX_AGAIN なら ``c->reading`` に 1 を設定する。

aio も aio_threads も使わない場合は
ngx_read_file を呼んでキャッシュファイルを読み込む。

### 戻り値
* 再度実行が必要な場合: NGX_AGAIN
* 読み込みができた場合: 読み込んだバイト数

### 呼び出し先
* ngx_http_get_module_loc_conf
* ngx_file_aio_read
* ngx_thread_read
* ngx_read_file