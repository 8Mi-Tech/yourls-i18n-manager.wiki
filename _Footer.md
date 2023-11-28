```
define( 'YOURLS_LANG', str_replace('-', '_', current(explode(',', isset($_SERVER['HTTP_ACCEPT_LANGUAGE']) ? $_SERVER['HTTP_ACCEPT_LANGUAGE'] : ''))) );
```