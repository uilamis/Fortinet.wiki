Comandos a serem executados quando a licença do Webfilter não integrar-se com o Fortiguard, e aparecer "Não licenciado"

System > Maintenance > FortiGuard > Web Filtering and Email Filtering Options > Port Selection. port 8888 

source port: 

# config system global 
# set ip-src-port-range 1050-25000 
# end 

Restart the service: 
# diag test app url 99 

Update: 

# diag debug enable 
# diag debug application update 255 
# exec update-now 