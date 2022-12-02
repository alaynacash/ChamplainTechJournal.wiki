## Metasploit Commands
Start Metasploit
> ```sudo msfconsole```

Search for exploits
> ```search namegoeshere```

Use exploit found
> ```use exploitpathhere```

See available payloads
> ```show payloads```

Select Specific payload
> ```set payload payloadNameorID```

Start a session using the exploit
> ```exploit```

See syntax
> ```options```

Get out of session but leave it running
> ```background```

Show active sessions
> ```sessions -i````

Return to active session
> ```sessions -i sessionID#here```

### Setting Parameters
set RHOSTS targetIPhere
set TARGETURI targetdirectoryhere
set LHOST locallisteningIPhere
set LPORT locallisteningporthere
set username usernamehere
set password passwordhere

## Reflection
In the lab previous to this one, I used Metasploit 