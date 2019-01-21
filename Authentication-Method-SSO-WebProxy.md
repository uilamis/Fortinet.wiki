# Configure authentication scheme first

### config authentication scheme
### edit proxy_auth
### new entry 'novosso' added
### set method fsso
### end
 
# Configure the rule, point the rule to the scheme you just created

### config authentication rule
### edit proxy_auth
### new entry 'regrasso' added
### set status enable
### set protocol http
### set srcaddr all
### set sso-auth-method proxy_auth
### next
### end