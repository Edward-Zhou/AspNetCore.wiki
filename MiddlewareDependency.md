# Dependency For Middleware

我们可以以下面两种方式注入服务依赖到`Middleware`
 
* per application lifetime
    * singleton lifetime
    * register by constructor 
* per request dependencies
    * scoped lifetime
    * register by `public async Task Invoke`