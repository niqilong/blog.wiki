### SSL协议中SSL 2.0, SSL 3.0, TLS 1.0都已经不再安全，不建议使用。微软官方也已经为SQLServer 2008以上的版本提供了TLS 1.2的支持。

### 首先查看数据库现在使用的是什么协议。
进入注册表，查看
[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\*]
下的表项，是否存在TLS 1.2。
1.  若存在，查看 [HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\Client] "DisabledByDefault"=dword:00000000 "Enabled"=dword:00000001 [HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\SCHANNEL\Protocols\TLS 1.2\Server] "DisabledByDefault"=dword:00000000"Enabled"=dword:00000001 
   如果有如上配置，则说明SQLServer已经支持TLS 1.2了，接下里可以禁用SSL 2.0,SSL 3.0 TLS 1.0这些版本的协议，禁用就不在文档里细说了，把Enable的值改为00000000就行。
    2.若不存在上述的表，那么需要安装一个补丁。
https://support.microsoft.com/en-us/help/3135244/tls-1-2-support-for-microsoft-sql-server