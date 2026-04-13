Get services and display their name, status, start type, and description.

```
Get-Service | Select-Object Name, Status, StartType, Description
```


Get processes with open TCP connections and display their local and remote addresses, ports, connection state, and the name of the owning process. 

```
$results = foreach($connection in Get-NetTCPConnection) {
    $process = Get-Process -Id $connection.OwningProcess -ErrorAction SilentlyContinue
    [pscustomobject]@{
        LocalAddress = $connection.LocalAddress
        LocalPort = $connection.LocalPort
        RemoteAddress = $connection.RemoteAddress
        RemotePort = $connection.RemotePort
        State = $connection.State
        ProcessName = $process.ProcessName
    }
}

```