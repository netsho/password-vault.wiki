This wiki page outlines various configurations that can be applied to the application to adapt it for different environments and scenarios.

## Connection to PostgreSQL database without SSL certificates
### Static Connection
To enable setting the connection string once and for all (in case you only have one account in the database), open the configuration file of the application, ``App.config``,
locate the connection string with the name ``ConnectionDb``.
Update the attribute ``connectionString`` by removing the [parameter](https://www.npgsql.org/doc/connection-string-parameters.html) ``ssl mode``, and then adding the parameter ``password``. 
The connection string would look like this : 

```cs
<add name="ConnectionDb" connectionString="Host=YourServerName;Database=YourDatabaseName;Username=YourUsername;Password=YourPassword" providerName="Npgsql"/>
```

Delete ``LoginDataForm.cs``. 
In ``LoginForm.cs`` and ``SignUpForm.cs``, remove this line from ``BtnLogin_Click`` and ``BtnSign_Click`` and the ``if`` condition that it follows :

```cs
var dialogResult = new LoginDataForm(txtBoxUser.Text).ShowDialog();
if(dialogResult == DialogResult.OK )
```

### Dynamic Connection

In case you have multiple accounts in the database, we'll go through the same process as before. 
Copy the function ``AddLoginDataConfig()`` from ``LoginDataForm.cs`` somewhere.
Delete the file ``LoginDataForm.cs``.
In ``LoginForm.cs`` and ``SignUpForm.cs``, remove this line from ``BtnLogin_Click`` and ``BtnSign_Click`` and the ``if`` condition that it follows :

```cs
var dialogResult = new LoginDataForm(txtBoxUser.Text).ShowDialog();
if(dialogResult == DialogResult.OK )
```

After that, create a class to paste the copied function into, or just paste it in both forms, whatever you like.
Update the function by replacing those lines :

```cs
connectionString = UpdateConnectionStringParameter(connectionString, "root certificate", txtBoxCA.Text);
connectionString = UpdateConnectionStringParameter(connectionString, "ssl certificate", txtBoxCertificate.Text);
connectionString = UpdateConnectionStringParameter(connectionString, "ssl key", txtBoxKey.Text);
```

with this line of code : 

```cs
connectionString = UpdateConnectionStringParameter(connectionString, "password", txtBoxPwd.Text);
```

## Changing the database

As an example, we'll change the database to SQL Server.
Download the [NuGet package for SQL Server](https://learn.microsoft.com/en-us/ef/core/get-started/overview/install).  

Open the configuration file of the application, ``App.config``, 
locate the connection string ``ConnectionDb`` and update the parameter [providerName](https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/connection-string-syntax) to ``System.Data.SqlClient`` :

```cs
<add name="ConnectionDb" connectionString="Data Source=YourServerName;Initial Catalog=YourDatabaseName;User Id=YourUsername;Password=YourPassword;" providerName="System.Data.SqlClient"/>
```

Open the file ``PasswordVaultContext.cs``, locate the function ``OnConfiguring``, and update ``optionsBuilder.UseNpgsql`` to ``optionsBuilder.UseSqlServer`` :

```cs
using System.Data.SqlClient;

protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    if (!optionsBuilder.IsConfigured)
    {
        optionsBuilder.EnableDetailedErrors(true)
            .LogTo(writeLogsToFile, LogLevel.Warning)
            .UseSqlServer(ConfigurationManager.ConnectionStrings["ConnectionDb"].ConnectionString);
    }
}
```

## Connection to HashiCorp Vault using another method than AppRole

The connection to Vault, with the ``AppRole`` method, is made using the NuGet library ``VaultSharp``.
If you want to use another connection method to Vault, using tokens for example, please refer to the [official documentation](https://rajanadar.github.io/VaultSharp/).

## Changing the secret manager Hashicorp Vault

If Vault should be changed to another secret manager (AWS, Google...), the VaultController.cs should be updated by re-implementing the CRUD methods for creating, reading, updating, and deleting encryption keys in the new secret manager. For better visibility, do not forget to change the function names accordingly.

## Adding more icons

The application's icons used in the password vault are located in `Resources/AppIcons`. They are downloaded from [Fluency](https://icons8.com/icons/fluency).
If more icons are needed, they can either be downloaded from the same website or another one and placed in the same folder as others.
The icons must be `png` format, with a size of `48x48` pixels, and they must be renamed to match the application name if they don't already contain it.

------
1. https://www.npgsql.org/doc/connection-string-parameters.html
2. https://learn.microsoft.com/en-us/ef/core/get-started/overview/install
3. https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/connection-string-syntax
4. https://rajanadar.github.io/VaultSharp/
5. https://icons8.com/icons/fluency