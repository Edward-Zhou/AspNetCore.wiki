# Application Startup

`Startup` 类配置服务和程序的请求管道

## Startup

``` C#
public class Startup
{
    // Use this method to add services to the container. (Optional)
    public void ConfigureServices(IServiceCollection services)
    {
        ...
    }

    // Use this method to configure the HTTP request pipeline.
    public void Configure(IApplicationBuilder app)
    {
        ...
    }
}
```

Specify `Startup` in `Program`

``` C#
public class Program
{
    public static void Main(string[] args)
    {
        CreateWebHostBuilder(args).Build().Run();
    }

    public static IWebHostBuilder CreateWebHostBuilder(string[] args) =>
        WebHost.CreateDefaultBuilder(args)
            .UseStartup<Startup>();
}
```

## 配置`ConfigureServices` 和 `Configure` 在`Program`

``` C#
        public static IWebHostBuilder CreateWebHostBuilderWithOutStartup(string[] args) =>
            WebHost.CreateDefaultBuilder(args)
                   .ConfigureAppConfiguration((hostingContext, config) =>
                   {
                       HostingEnvironment = hostingContext.HostingEnvironment;
                       Configuration = config.Build();
                   })
                   .ConfigureServices(services =>
                   {
                       //Configure Services
                   })
                   .Configure(app =>
                   {
                       app.Run(async context => {
                           await context.Response.WriteAsync("Hello World!");
                       });
                   });
```

## Startup Filters

通过`IStartupFIlter`在`Startup.cs` 的`Configure`里配置`Middleware`. `IStartupFilter`可以保证`Middleware`在请求处理管道配置中间件之前或者之后运行。
每个`IStartupFilter`在请求管道里配置一个或者多个`Middleware`, Filters 的执行顺序于添加到服务集合的顺序一致。Filters添加在`Middleware`之前或者之后，因此它们被添加到程序管道的开头或者结尾。

`IStartupFilter`

``` C#
public class RequestSetOptionsStartupFilter : IStartupFilter
{
    public Action<IApplicationBuilder> Configure(Action<IApplicationBuilder> next)
    {
        return builder =>
        {
            builder.UseMiddleware<RequestSetOptionsMiddleware>();
            next(builder);
        };
    }
}
```

注册`IStartupFilter`

```c#
public void ConfigureServices(IServiceCollection services)
{
    services.AddTransient<IStartupFilter, RequestSetOptionsStartupFilter>();
    services.AddMvc();
}
```

<<<<<<< HEAD:Application Startup.md
`Middleware`在`StartupFilter`的执行顺序优先于`Startup`内注册的。这是由下面的代码控制的。

```C#
var builderFactory = _applicationServices.GetRequiredService<IApplicationBuilderFactory>();
                var builder = builderFactory.CreateBuilder(Server.Features);
                builder.ApplicationServices = _applicationServices;

                var startupFilters = _applicationServices.GetService<IEnumerable<IStartupFilter>>();
                Action<IApplicationBuilder> configure = _startup.Configure;
                foreach (var filter in startupFilters.Reverse())
                {
                    configure = filter.Configure(configure);
                }

                configure(builder);

                return builder.Build();
```

Asp.Net Core 有一个内置的`StartupFilter`是[AutoRequestServicesStartupFilter](https://github.com/aspnet/Hosting/blob/f9d145887773e0c650e66165e0c61886153bcc0b/src/Microsoft.AspNetCore.Hosting/Internal/AutoRequestServicesStartupFilter.cs#L9)
=======
[!code-csharp[](https://github.com/Edward-Zhou/AspNetCore/blob/bb73fcda5b93eeb2fa7c9b584acffa04de4bf15a/StartupPro/StartupFilter.cs#L11)]
>>>>>>> e9b6ba46dca58195abaa0b1a72859f3745b8ba00:Application-Startup.md
