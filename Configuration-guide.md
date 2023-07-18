This wiki page outlines various configurations that can be applied to the application to adapt it for different environments and scenarios.

## Connection to PostgreSQL database without SSL certificates
### Static Connection
To enable setting the connection string once and for all (in case you only have one account in the database), open the configuration file of the application ``App.config``,
locate the connection string with the name ``ConnectionDb``.
Update the attribute ``connectionString`` by adding the parameters ``username`` and ``password``. 
The connection string would look like this : 
```
<add name="ConnectionDb" connectionString="Host=hostname;database=databasename;username=username;password=password" providerName="Npgsql"/>
```

Delete ``LoginDataForm.cs``. 
In ``LoginForm.cs`` and ``SignUpForm.cs``, remove this line from ``BtnLogin_Click`` and ``BtnSign_Click`` and the ``if`` condition that it follows:

```
var dialogResult = new LoginDataForm(txtBoxUser.Text).ShowDialog();
if(dialogResult == DialogResult.OK )
```

### Dynamic Connection

In the case you have multiple accounts in the database, we'll go through the same process as before. 
Copy the function ``AddLoginDataConfig()`` from ``LoginDataForm.cs`` somewhere.
Delete the file ``LoginDataForm.cs``.
In ``LoginForm.cs`` and ``SignUpForm.cs``, remove this line from ``BtnLogin_Click`` and ``BtnSign_Click`` and the ``if`` condition that it follows:

```
var dialogResult = new LoginDataForm(txtBoxUser.Text).ShowDialog();
if(dialogResult == DialogResult.OK )
```

After that, create a class to paste the copied function or just paste it in both forms, whatever you like.
Update the function by removing those lines :
```
connectionString += "ssl mode=verifyfull;";
connectionString += "root certificate=" + txtBoxCA.Text + ";";
connectionString += "ssl certificate=" + txtBoxCertificate.Text + ";";
connectionString += "ssl key=" + txtBoxKey.Text + ";";
```

Update the ``username`` field in this line ``connectionString += "username=" + username + ";";`` to ``txtBoxUser.Text`` which is the textbox of the username.
Below the same line, add this code : 

```
connectionString += "password=" + txtBoxPwd.Text + ";";
```

