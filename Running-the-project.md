## Visual Studio
You can run the server from within Visual Studio e.g. F6 to run or F5 to debug or you can select from several different profiles.

## Command Line
Use `dotnet run` from the `WebApp` directory and then navigate your browser to https://localhost:62682.

## Separate client and server
It is possible to run the client and server separately. According to [Use the Angular project template with ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/client-side/spa/angular?view=aspnetcore-2.2&tabs=visual-studio#run-ng-serve-independently) you may wish to do this because: 

> There's a drawback to this default setup. Each time you modify your C# code and your ASP.NET Core app needs to restart, the Angular CLI server restarts. Around 10 seconds is required to start back up. If you're making frequent C# code edits and don't want to wait for Angular CLI to restart, run the > Angular CLI server externally, independently of the ASP.NET Core process.

See the link above for instructions on how to configure a separate client and server. However, please make sure you undo this configuration change before making any commits.

