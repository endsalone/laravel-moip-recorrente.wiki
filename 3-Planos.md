### Listar todos os Planos

> Retorna um json contendo todos os planos. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#listar-planos, '').

    \MoipRecorrente::Plan()->all()
    
### Buscar Plano

> Retorna um json com o plano encontrado. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#consultar-plano).
    
    \MoipRecorrente::Plan()->find($id_plano)

### Criar novo Plano

> Retorna um json de sucesso com status 200 caso seja inserido com sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#criar-plano).
    
    \MoipRecorrente::Plan()->find($id_plano)

> Os dados esperados pelo MOIP são:

    {
      "code": "plan101",
      "name": "Plano Especial",
      "description": "Descrição do Plano Especial",
      "amount": 990,
      "setup_fee": 500,
      "max_qty": 1,
      "interval": {
        "length": 1,
        "unit": "MONTH"
      },
      "billing_cycles": 12,
      "trial": {
        "days": 30,
        "enabled": true,
        "hold_setup_fee": true
      },
      "payment_method": "CREDIT_CARD"
    }


### Ativa um Plano existente

> Retorna um json de sucesso com status 200 caso seja inserido com sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#criar-plano).
    
    \MoipRecorrente::Plan()->find($id_plano)