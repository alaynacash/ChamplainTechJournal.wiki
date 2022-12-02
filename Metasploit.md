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
In the lab previous to this one, I used Metasploit which made this lab come much easier to me than it would have if it were the first time using the application. Comparing Metasploit to other tools used throughout this course it's clear that Metasploit has a much bigger community on the internet with blogs and posts on how to easily navigate the application. This makes it much easier to learn on a whim and find solutions when commands seem to go awry. However, with its limited GUI it can be hard to navigate and get a handle of and learn. 