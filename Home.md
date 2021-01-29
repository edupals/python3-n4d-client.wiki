# Como usar el cliente N4D

Conexión anónima a servidor local:

```
import n4d.client

c = n4d.client.Client()
v = c.MyPlugin.MyMethod()
```

Conexión con _password_:

```
import n4d.client

c = n4d.client.Client(address="https://server:9779", user="lliurex", password="1234")
v = c.MyPlugin.MyMethod()
```

Solicitar un ticket:

```
import n4d.client

c = n4d.client.Client(address="https://server:9779", user="lliurex", password="1234")
t = c.get_ticket()
if (t.valid()):
    c = n4d.client.Client(ticket=t)

v = c.MyPlugin.MyMethod()
```

Solicitar ticket de maestro:

```
import n4d.client

master_key = n4d.client.Key.master_key()
if (master_key.valid()):
    c = n4d.client.Client(key=master_key)
    v = c.MyPlugin.MyMethod()
```


