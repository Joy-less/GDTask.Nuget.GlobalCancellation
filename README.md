# GDTask.Nuget.GlobalCancellation

[![NuGet](https://img.shields.io/nuget/v/GDTask.GlobalCancellation)](https://www.nuget.org/packages/GDTask.GlobalCancellation)

Adds global cancellations to [GDTask.Nuget](https://github.com/Delsin-Yu/GDTask.Nuget).

## Usage

```cs
GDTask.Void(async () => {
    GD.Print(1);
    await GDTask.Delay(TimeSpan.FromSeconds(1.0), GDTaskGlobalCancellation.GetToken());
    await GDTask.Delay(TimeSpan.FromSeconds(1.0)).AttachGlobalCancellation();
    GD.Print(2);
});

GDTaskGlobalCancellation.Cancel();
```
```
1
OperationCanceledException
```