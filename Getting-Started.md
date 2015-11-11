Create a new Console application in Visual Studio and install the Shows.Start package.

    Install-Package Shows.Start
    
After the package is installed update the Main method in the Program class to look like this...

    static void Main(string[] args)
    {
        var http = Shows.HttpServer.Create(s =>
        {
            s.Url = "http://localhost:2323";
            s.Container.Register<HomeController>();
        });

        Console.WriteLine("Hosting on {0}", http.Url);
        Console.WriteLine("Press any key to exit.");
        Console.ReadKey();
    }
