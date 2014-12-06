Getting started quickly involves standing up the Dache Client and a Dache Host for the client to communicate with.

## Client

The Dache Client is a single DLL which you include in any application which you would like to use Dache with. Include it via [NuGet](http://www.nuget.org/packages/Dache.Client). Your `web.config` or `app.config` will be automatically modified to install the default Dache client configuration:

```xml
<configuration>
  <configSections>
    <section name="cacheClientSettings"
      type="Dache.Client.Configuration.CacheClientConfigurationSection, Dache.Client"/>
  </configSections>
  <cacheClientSettings>
    <cacheHosts>
      <add address="localhost" port="33333" />
    </cacheHosts>
  </cacheClientSettings>
</configuration>
```

A file called `CacheProvider.cs` will also be installed at the root of your project. It is a working example of using the Dache client and is intended for experimentation and getting a quick-start with Dache. You can build on top of this implementation or discard it completely. The purpose of it is to show you how to use the Dache client in your code.

**NOTE:** if you prefer to derive your settings from code rather than configuration, use the `new CacheClient(CacheClientConfigurationSection configuration)` constructor, passing in a `CacheClientConfigurationSection` which you've configured in code.

**IMPORTANT:** all clients should be configured with the same list of servers. The list of servers does not have to be in the same order, but each client's list should contain the same servers.

## Host

The host is the actual process that does the caching work. You have 2 options for hosting Dache. You can either use the Windows service provided in the [download](http://www.dache.io/download), or you can include the Dache host [NuGet](http://www.nuget.org/packages/Dache.CacheHost) package and host it in your own process (such as an Azure worker role). The choice is yours!

### Host In Your Process

To host it in your own process, Include it via [NuGet](http://www.nuget.org/packages/Dache.CacheHost). Your `web.config` or `app.config` will be automatically modified to install the default Dache host configuration:

```xml
<configuration>
  <configSections>
    <section name="cacheHostSettings"
      type="Dache.CacheHost.Configuration.CacheHostConfigurationSection, Dache.CacheHost"
      allowExeDefinition="MachineToApplication" />
  </configSections>
  <cacheHostSettings port="33333" />
</configuration>
```

Next, instantiate a `new Dache.CacheHost.CacheHostEngine(CacheHostConfigurationSection configuration)`, passing in either `CacheHostConfigurationSection.Settings` to use the settings from your `app.config` or `web.config`, or a `new CacheHostConfigurationSection()` which you have manually configured to supply the settings via code.

### Windows Service

To install and use the provided Windows service, first download the binaries from http://www.dache.io/download and then run `CacheHost/install.bat`. You will be offered custom installation settings, including the ability to rename the service if you want to install multiple Dache hosts on a single server under unique names.

After successful installation, you can run the service from Windows Services.

To uninstall Dache, run `CacheHost/uninstall.bat`.