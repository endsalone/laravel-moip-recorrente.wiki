### Listar todos os Planos

> Retorna um json contendo todos os planos. [[Moip Doc]](https://dev.moip.com.br/v1.5/reference#listar-planos).

    \MoipRecorrente::Plan()->all()
    
### Buscar Plano

> Retorna um json com o plano encontrado
    
    \MoipRecorrente::Plan()->find($id_plano