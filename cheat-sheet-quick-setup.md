The config file is not exactly succinct, so here is a **brief** copy + paste example that should give you a working open proxy for 5 ports including IRC.

Do you have **more** cheat codes? Join us at


    irc://#tinyproxy@irc.freenode.net 
    irc://irc.freenode.net:6667/tinyproxy

Click on  [IRC-link](irc://irc.freenode.net:6667/tinyproxy ) or maybe [#IRC]( irc://#tinyproxy@irc.freenode.net)  or webchat captcha [link](http://webchat.freenode.net/?channels=tinyproxy)   

irc://irc.freenode.net:6667/%23tinyproxy  

ircs://irc.freenode.net:6697/%23tinyproxy

***
ViaProxyName "tinyproxy"

DisableViaHeader yes

Allow 127.0.0.1

Allow 222.222.222.222

####### put your IP here instead of ...222..  to be able to use the proxy

Allow allowed_dyn_DNS_here.ddnss.org

####### other users will get:   403  Access denied -- The administrator of this proxy has not configured it to service requests from your host.

Port 8080

#######BasicAuth user222 password222

####### if you want a password prompt


StatFile "/usr/local/share/tinyproxy/stats.html"

DefaultErrorFile "/usr/local/share/tinyproxy/default.html"

User nobody

Group nogroup

LogLevel Info

MaxClients 100

MaxRequestsPerChild 0

MaxSpareServers 20

MinSpareServers 5

StartServers 10

Timeout 600
