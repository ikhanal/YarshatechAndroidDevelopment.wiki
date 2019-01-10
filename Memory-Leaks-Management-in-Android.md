
`12-31 20:04:08.387 6577-6732/mypackage W/OkHttpClient: A connection to http://myurl.com/ was leaked. Did you forget to close a response body?`

You have to close the response body all the time.

For example
`ResponseBody body = resp.body();`
`try {`
`  ...`
`} finally {`
` body.close();`
`}`

Or
`response.raw().body().close(); `


***

How Memory Leaks can happen if `try{} catch(){}` is not used properly.

` A resource was acquired at attached stack trace but never released. See java.io.Closeable for information on avoiding resource leaks.
                                                                         java.lang.Throwable: Explicit termination method 'end' not called`


How did this above scenario happened


