# XSLibrary Manual
## 1.) IConnection remarks
OnDisconnect event is always called, even if the connection died before and is always called only once per subscriber.
The event can however be called on subscribing so your state needs to be ready to handle the disconnect while you are subscribing.

## 2.) SafeExecutor
Can be used to create critical sections for multi-threading scenarios. 
The lock can be shared between multiple Executors to create critical sections through more than one class (which should still be avoided if possible).



        `public bool Validate(string username, byte[] password, int accessLevel)`
        `{`
            `return m_lock.ExecuteRead(() =>`
            `{`
                `AccountData account = GetAccount(username);`
                `if (account == null)`
                    `return false;`

                `return ValidateHash(username, password, account) && ValidateAccesslevel(accessLevel, account);`
            `});`
        `}`