Para implementar una solución en tiempo real en una aplicación que consume una API en .NET y tiene un cliente desarrollado en MAUI (Multi-platform App UI), puedes seguir los siguientes pasos. El objetivo es actualizar una lista de tipo `ObservableRangeCollection` en MAUI que está enlazada (`Binding`) a un componente `CollectionView`, en respuesta a cambios en el estado de un registro a través de un endpoint de la API.

### 1. Establecer una conexión en tiempo real entre la API y la aplicación MAUI


#### Paso a Paso para Implementar SignalR:

**En la API (.NET):**

1. **Instalar SignalR en tu proyecto .NET:**

   * Puedes agregar el paquete NuGet a tu proyecto: `Microsoft.AspNetCore.SignalR`.

2. **Configurar SignalR:**

   * Agrega SignalR al servicio de middleware de tu aplicación en `Startup.cs` o `Program.cs`:

     ``` csharp

     public void ConfigureServices(IServiceCollection services)
     {
         services.AddSignalR();
     }

     public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
     {
         app.UseRouting();

         app.UseEndpoints(endpoints =>
         {
             endpoints.MapHub<TuHub>("/tuhub");
         });
     }
     ```

3. **Crear un Hub:**

   * Crea una clase que herede de `Hub`. Este será el canal de comunicación:

     ``` csharp
     public class NotificationHub : Hub
     {
         public async Task NotifyStatusChange(string message)
         {
             await Clients.All.SendAsync("ReceiveMessage", message);
         }
     }
     ```

**En la aplicación MAUI:**

1. **Agregar el cliente de SignalR:**

   * Instala el paquete NuGet `Microsoft.AspNetCore.SignalR.Client`.

2. **Conectarse al Hub de SignalR:**

   * Utiliza el cliente de SignalR para conectar tu aplicación MAUI al hub:

     ``` csharp

     //Esta implementación se va a realizar en el ViewModel de la Aplicación
     //y se destruye junto con el viewmodel

     //Si siempre van a estar a la escucha, inicializar en el constructor
     hubConnection = new HubConnectionBuilder()
         .WithUrl("https://apipharmapicking:puerto/tuhub")
         .Build();

     //Puede ser una lambda o una funcion con la misma firma
     hubConnection.On<string>("ReceiveMessage", (message) =>
     {
         // Actualiza tu ObservableRangeCollection aquí
         Device.BeginInvokeOnMainThread(() => {
             // Actualizar la colección o UI aquí
         });
     });

     await hubConnection.StartAsync();
     ```

 

### 2. Manejo de Eventos y Actualización de la Colección

Cuando la API actualice un registro, deberá notificar a los clientes conectados a través de SignalR:

``` csharp

//Este código se ejecuta desde la API, se recomienda que el Id sea del registro que se modifica
//si el registro tiene un id compuesto, serializar los datos en un dto y mandarlo por string
public async Task UpdateStatus(int id, string newStatus)
{
    // Lógica para actualizar el registro
    await _hubContext.Clients.All.NotifyStatusChange("Status updated");
}
```

En la aplicación cliente, cuando se recibe el mensaje de SignalR, se deberá actualizar la `ObservableRangeCollection` que está vinculada a la `CollectionView`. Asegúrate de realizar cambios en la UI en el hilo principal:

``` csharp
hubConnection.On<string>("ReceiveMessage", (message) =>
{
    // Suponiendo que tienes acceso a tu ObservableCollection aquí
    Device.BeginInvokeOnMainThread(() => {
        // Por ejemplo, recargar la colección o actualizar elementos específicos
    });
});
```

### 3. (Opcional) Diseñar un Servicio para facilitar la implementación:

* Abstracción de los métodos y operaciones: Crear servicio que puede ser inyectado

``` csharp
public interface ISignalRService
{
    Task ConnectAsync();
    Task DisconnectAsync();
    event Action<string> OnMessageReceived;
}

public class SignalRService : ISignalRService
{
    private HubConnection _hubConnection;

    public event Action<string> OnMessageReceived;

    
    //Evaluar si la url se va a recibir por parametro por constructor
    public SignalRService()
    {
        _hubConnection = new HubConnectionBuilder()
            .WithUrl("https://apipharmapicking/tuhub")
            .Build();

        _hubConnection.On<string>("ReceiveMessage", (message) =>
        {
            OnMessageReceived?.Invoke(message);
        });
    }

    public async Task ConnectAsync()
    {
        if (_hubConnection.State == HubConnectionState.Disconnected)
        {
            await _hubConnection.StartAsync();
        }
    }

    public async Task DisconnectAsync()
    {
        if (_hubConnection.State == HubConnectionState.Connected)
        {
            await _hubConnection.StopAsync();
        }
    }
}

```
* Inyectar el Servicio en el viewmodel

``` csharp
public class NombreViewModel : ViewModelBase
{
    private readonly ISignalRService _signalRService;
    public ObservableRangeCollection<Item> Items { get; }

    //Constructor
    public NombreViewModel(ISignalRService signalRService)
    {
        //Si no se esta utilizando inyección, se puede instanciar el servicio aquí
        //_signalRService = new SignalRService();
        _signalRService = signalRService;
        Items = new ObservableRangeCollection<Item>();

        _signalRService.OnMessageReceived += UpdateCollectionBasedOnMessage;
    }

    private void UpdateCollectionBasedOnMessage(string message)
    {
        // Actualizar la colección según el mensaje recibido
        Device.BeginInvokeOnMainThread(() =>
        {
            // Actualizar Items aquí
        });
    }

    //Conectarse al HUB
    public async Task InitializeAsync()
    {
        await _signalRService.ConnectAsync();
    }

    //Si ya hay un método que libere memoria cuando el usuario se sale de la operación 
    public async Task CleanupAsync()
    {
        await _signalRService.DisconnectAsync();
        _signalRService.OnMessageReceived -= UpdateCollectionBasedOnMessage;
    }
}
```

