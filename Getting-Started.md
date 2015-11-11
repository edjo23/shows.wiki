
#Getting Started#
Start the HTTP server by adding the following to your application startup...

    var http = Shows.HttpServer.Create(s =>
    {
        s.Url = "http://localhost:2323";
        s.Container.Register<HomeController>();
    });

    Console.WriteLine("Hosting on {0}", http.Url);
    Console.WriteLine("Press any key to exit.");
    Console.ReadKey();


