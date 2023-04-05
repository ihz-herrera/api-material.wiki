Instalación de Nuget

```powershell
Install-Package EntityFrameworkCore.EncryptColumn
```

En la clase `Context` crear un proveedor de encriptación e inicializarlo.


```csharp
private readonly IEncryptionProvider _provider;

public DbContext(){
    Initialize.EncryptionKey = "example_encrypt_key";
    _provider = new GenerateEncryptionProvider();
}
```

Posteriormente se establece el proveedor de encriptación en el modelo de contexto.

```csharp
modelBuilder.UseEncryption(this._provider);
```



Agregar el atributo `EncryptColumn` a las propiedades del modelo que se desea encriptar.


```csharp
public class User
{
    public Guid ID {get; set;}
    [EncryptColumn]
    public String Email {get; set;}
}
```






