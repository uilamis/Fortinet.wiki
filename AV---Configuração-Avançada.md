## Customização do perfil

### Antivirus para acesso internet

config antivirus profile

(profile) # _edit nome_do_perfil_

set inspection-mode proxy


### Antivirus para acesso a rede governo, servidores (SMB)

config antivirus profile

(profile) # _edit nome_do_perfil_

set inspection-mode flow-based

## Habilitar Heuristica no AV

config antivirus heuristic

(heuristic) # set mode block

end

## Habilitar base de dados extendida do AV 

(Base de dados com ameaças inativas a mais de 1 ano)

config antivirus settings

(settings) # set default-db extreme

end