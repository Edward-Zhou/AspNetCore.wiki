# Static files

Static file such as HTML, CSS, Images and Javascript are assets an Asp.Net Core app serves directly to clients.

Static files are stored within your project's `web root` directly.

## Serve files inside of web root

Invoke `UseStaticFiles` within `Startup.Configure`

``` c#
public void Configure(IApplicationBuilder app)
{
    app.UseStaticFiles();
}
```

## Serve files outside of web root

Invoke `UseStaticFiles` with `StaticFileOptions` in `Startup.Configure`

```c#
public void Configure(IApplicationBuilder app)
{
    app.UseStaticFiles(); // For the wwwroot folder

    app.UseStaticFiles(new StaticFileOptions
    {
        FileProvider = new PhysicalFileProvider(
            Path.Combine(Directory.GetCurrentDirectory(), "MyStaticFiles")),
        RequestPath = "/StaticFiles"
    });
}
```
>`UseStaticFiles` with `StaticFileOptions` should be configured immediately after `UseStaticFiles` middleware, otherwise, it will fail to call the staticfile in other Folder.

## Set Http Response headers

`StaticFileOptions` can be used to set HTTP response headers

``` c#
public void Configure(IApplicationBuilder app)
{
    app.UseStaticFiles(new StaticFileOptions
    {
        OnPrepareResponse = ctx =>
        {
            // Requires the following import:
            // using Microsoft.AspNetCore.Http;
            ctx.Context.Response.Headers.Append("Cache-Control", "public,max-age=600");
        }
    });
}
```

## Static file authorization

The static file middleware doesn't provide authorization checks. Any files served by it, including those under wwwroot, are publicly accessible.

To serve files based on authorization

* Store them outside of wwwroot and any directory accessible to the static file middleware
* Serve them via an action method to which authorization is applied, return `FileResult`

```c#
[Authorize]
public IActionResult BannerImage()
{
    var file = Path.Combine(Directory.GetCurrentDirectory(), 
                            "MyStaticFiles", "images", "banner1.svg");

    return PhysicalFile(file, "image/svg+xml");
}
```

## Enable directory browsing

Invoke `UseDirectoryBrowser` in `Startup.Configure`

```c#
public void ConfigureServices(IServiceCollection services)
{
    services.AddDirectoryBrowser();
}
```

```c#
public void Configure(IApplicationBuilder app)
{
    app.UseStaticFiles(); // For the wwwroot folder

    app.UseStaticFiles(new StaticFileOptions
    {
        FileProvider = new PhysicalFileProvider(
            Path.Combine(Directory.GetCurrentDirectory(), "wwwroot", "images")),
        RequestPath = "/MyImages"
    });

    app.UseDirectoryBrowser(new DirectoryBrowserOptions
    {
        FileProvider = new PhysicalFileProvider(
            Path.Combine(Directory.GetCurrentDirectory(), "wwwroot", "images")),
        RequestPath = "/MyImages"
    });
}
```
## Serve a default document

`UseDefaultFiles` from `Startup.Configure`

```c#
public void Configure(IApplicationBuilder app)
{
    app.UseDefaultFiles();
    app.UseStaticFiles();
}
```

>`UseDefaultFiles` must be called before `UseStaticFiles` to serve the default file. `UseDefaultFiles` is a URL Rewritter that doesn't actually serve the file. Enable the static file middleware via `UseStaticFiles` to serve the file.

With `UseDefaultFiles`, request to a folder search for:

* default.htm
* defualt.html
* index.htm
* index.html

configure default file name
```c#
public void Configure(IApplicationBuilder app)
{
    // Serve my app-specific default file, if present.
    DefaultFilesOptions options = new DefaultFilesOptions();
    options.DefaultFileNames.Clear();
    options.DefaultFileNames.Add("mydefault.html");
    app.UseDefaultFiles(options);
    app.UseStaticFiles();
}
```

## UseFileServer

`UseFileServer` combines the functionality of `UseStaticFiles`,`UseDefaultFiles` and `UseDirectoryBrowser`

```c#
app.UseFileServer(enableDirectoryBrowsing: true);
```

Configure directory browsing in `UseFileServer`

```c#
public void Configure(IApplicationBuilder app)
{
    app.UseStaticFiles(); // For the wwwroot folder

    app.UseFileServer(new FileServerOptions
    {
        FileProvider = new PhysicalFileProvider(
            Path.Combine(Directory.GetCurrentDirectory(), "MyStaticFiles")),
        RequestPath = "/StaticFiles",
        EnableDirectoryBrowsing = true
    });
}
```
>`AddDirectoryBrowser` must be called when the `EnableDirectoryBrowsing` property is `true`
```c#
public void ConfigureServices(IServiceCollection services)
{
    services.AddDirectoryBrowser();
}
```
>UseDefaultFiles and UseDirectoryBrowser use the URL http://<server_address>/StaticFiles without the trailing slash to trigger a client-side redirect to http://<server_address>/StaticFiles/. Notice the addition of the trailing slash. Relative URLs within the documents are deemed invalid without a trailing slash.

## FileExtensionContentTypeProvider

`FileExtensionContentTypeProvider` contains `Mappings` property serving as a mapping of file extensions to MIME content types.

```c#
public void Configure(IApplicationBuilder app)
{
    // Set up custom content types - associating file extension to MIME type
    var provider = new FileExtensionContentTypeProvider();
    // Add new mappings
    provider.Mappings[".myapp"] = "application/x-msdownload";
    provider.Mappings[".htm3"] = "text/html";
    provider.Mappings[".image"] = "image/png";
    // Replace an existing mapping
    provider.Mappings[".rtf"] = "application/x-msdownload";
    // Remove MP4 videos.
    provider.Mappings.Remove(".mp4");

    app.UseStaticFiles(new StaticFileOptions
    {
        FileProvider = new PhysicalFileProvider(
            Path.Combine(Directory.GetCurrentDirectory(), "wwwroot", "images")),
        RequestPath = "/MyImages",
        ContentTypeProvider = provider
    });

    app.UseDirectoryBrowser(new DirectoryBrowserOptions
    {
        FileProvider = new PhysicalFileProvider(
            Path.Combine(Directory.GetCurrentDirectory(), "wwwroot", "images")),
        RequestPath = "/MyImages"
    });
}
```

## Non-standard content types

## Considerations

* The URLs for content exposed with `UseDirectoryBrowser` and `UseStaticFiles`
 are subject to the case sensitivity and character restrictions of the underlying file system. For example, Windows is case insensitive; macOS and Linux are case sensitive
* Asp.Net Core apps hosted in IIS use the `Asp.Net Core Module` to forward all requets to the app, including static file requests. The IIS static file handler isn't used. It has no change to handle requests before they're handled by the module.
* Complete the following steps in IIS Manager to remove the IIS static file handler at the server or web site leve:
  1. Navigate to the Modules feature
  2. Select StaticFileModule in the list
  3. Click Remove in the Actions sidebar
> If the IIS static file handler is enabled and the ASP.NET Core Module is configured incorrectly, static files are served. This happens, for example, if the web.config file isn't deployed.
* Place code files (including .cs and .cshtml) outside of the app project's web root. A logical separation is therefore created between the app's client-side content and server-based code. This prevents server-side code from being leaked.


