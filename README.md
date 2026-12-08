# Flip Case Service

A WCF service in C# that swaps the case of every letter in a string, with a console client that calls it.

![C#](https://img.shields.io/badge/C%23-WCF-512BD4) ![.NET Framework](https://img.shields.io/badge/.NET-Framework-512BD4)

```text
Insert Text: Hello World
Flipped Text: hELLO wORLD
```

## What it covers

- Defining a service contract and a data contract
- Exposing one service over several bindings
- Generating and using a client proxy

## Getting started

You need Windows and Visual Studio with the WCF component.

1. Clone the repository and open `FlipCaseService/FlipCaseService.sln`.
2. Start the `FlipCaseService` project. Visual Studio hosts it in WCF Service Host.
3. Start the `ConsoleApplicationClient` project and type some text.

## Service

```csharp
[ServiceContract]
public interface IFlipCaseService
{
    [OperationContract]
    StringData FlipTheCase(StringData sd);
}
```

| Binding | Address |
| --- | --- |
| `basicHttpBinding` | `flipcase/basic` |
| `wsHttpBinding` | `flipcase/wsAddress` |
| `netTcpBinding` | `net.tcp://localhost/FlipCaseNetTcp` |
| `mexHttpBinding` | `flipcase/mex` |

Relative addresses start from `http://localhost:8733/Design_Time_Addresses/FlipCaseService/Service1/`.

## Project structure

```text
FlipCaseService/
  FlipCaseService/            Service library
  ConsoleApplicationClient/   Console client
```

## Security note

The endpoints are set up for local development, with no transport security on the HTTP bindings. Turn on security before hosting the service anywhere else.

## Author

**Mohamed Elbana** · [GitHub](https://github.com/m7amdelbana) · [LinkedIn](https://www.linkedin.com/in/mohamed-elbana-a5a214ab)

Questions and suggestions are welcome: please open an issue.
