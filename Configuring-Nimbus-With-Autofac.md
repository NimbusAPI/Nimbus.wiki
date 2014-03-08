# Configuring the bus with Autofac



    //TODO: Set up your own connection string in app.config
    var connectionString = ConfigurationManager.AppSettings["AzureConnectionString"];

    // You'll want a logger. There's a ConsoleLogger and a NullLogger if you really don't care. You can roll your
	// own by implementing the ILogger interface if you want to hook it to an existing logging implementation.
    builder.RegisterType<ConsoleLogger>()
           .AsImplementedInterfaces()
           .SingleInstance();

    // This is how you tell Nimbus where to find all your message types and handlers.
    var handlerTypesProvider = new AssemblyScanningTypeProvider(Assembly.GetExecutingAssembly());
    
    builder.RegisterNimbus(handlerTypesProvider);
    builder.Register(componentContext => new BusBuilder()
                         .Configure()
                         .WithConnectionString(connectionString)
                         .WithNames("MyApp", Environment.MachineName)
                         .WithTypesFrom(handlerTypesProvider)
                         .WithAutofacDefaults(componentContext)
                         .Build())
           .As<IBus>()
           .AutoActivate()
           .OnActivated(c => c.Instance.Start())
           .SingleInstance();

    var container = builder.Build();
    return container;
