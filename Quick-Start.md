# Dache Quick Start

There are 2 parts to using Dache, setting up a server and connecting to it with a client.

## Getting Dache server up and running
1. Download the source for this project and open it in Visual Studio.
2. Compile the solution (preferably in release mode).
3. In the project explorer, right click on the Dache.CacheHostService project and click "Open Folder in File Explorer".
3. Navigate to your \Dache.CacheHostService\bin\Release (or \bin\Debug if you compiled in debug mode).
4. Right click the "install.bat" file and choose "Run as Administrator".
5. Stick with all the default options.
6. Open up local services on your machine (press the windows key and type Local Services).
7. Find the Dache Cache Host service and press the start button.

## Using Dache in an asp.net application
1. In Visual Studio, create a new asp.net mvc project.
2. Right click the project in the solution explorer and click "Manage NuGet Packages..."
3. Search for Dache, select Dache Client and click the install button.  Read through the license agreement and select "I Accept" if you still want to use it.
4. In the Web.Config at the root of your project, add the following sections.  This assumes you used the default settings when installing your dache windows service host.

    ```xml
    <configuration>
      <configSections>
        <section name="cacheClientSettings" type="Dache.Client.Configuration.CacheClientConfigurationSection, Dache.Client"/>
      </configSections>
      <cacheClientSettings hostReconnectIntervalSeconds="10" hostRedundancyLayers="0">
        <cacheHosts>
          <add address="localhost" port="33333" />
        </cacheHosts>
      </cacheClientSettings>
    </configuration>
    ```
5. Create a controller named DacheController that looks like this.

    ```c#
    public class DacheController : Controller
    {
        private CacheClient dache = new CacheClient();

        public ActionResult Store(string key, string value)
        {
            dache.AddOrUpdate(key, value);
            return RedirectToAction("Retrieve", new { key });
        }

        public ActionResult Retrieve(string key)
        {
            var value = dache.Get<string>(new[] { key }).First();
            return Content(value);
        }

        public ActionResult Keys()
        {
            var keys = dache.GetCacheKeys();
            var result = new StringBuilder();
            foreach (var key in keys)
            {
                result.AppendFormat("<a href=\"/dache/retrieve?key={0}\">{0}</a><br/>", key);
            }
            return Content(result.ToString());
        }
    }
    ```
6. Use the following routes to store and retrieve data from Dache.
    * `/dache/store?key=yourKey&value=yourValue`  This route will store and the value under the following key and then redirect you to the retrieval page.
    * `/dache/retrieve?key=yourKey`  This route will load the value from your Dache server and return the value to the browser.
    * `/dache/keys`  This route will load all of the keys you have stored and link each one to it's retrieval page.