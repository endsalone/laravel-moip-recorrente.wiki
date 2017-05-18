### Listar todos os Cupons

> Retorna um json contendo todos os cupons cadastrados no MOIP. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#listar-coupons)

    \MoipRecorrente::Coupon()->all();
  
### Buscar Cupom
  
> Retorna um json. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#consultar-coupon)

    \MoipRecorrente::Coupon()->find($id);

### Criar Cupom

> Retorna um json de sucesso com status 200 caso seja inserido com sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#criar-coupon)

    $data = $request->all();
    \MoipRecorrente::Coupon()->create($data);

Os dados esperados pelo MOIP são:

    {
        "code": "coupon-0001",
        "name": "Coupon name",
        "description": "My new coupon",
        "discount": {
            "value": 10000,
            "type": "percent"
        },
        "status": "active",
        "duration": {
            "type": "repeating",
            "occurrences": 12
        },
        "max_redemptions": 1000,
        "expiration_date": {
            "year": 2020,
            "month": 08,
            "day": 01
        }
    }

### Associar um Coupon a Assinatura Existente

> Retorna um json de sucesso com status 200 caso sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#associar-um-coupon-a-assinatura-existente)

    $data = $request->all();
    \MoipRecorrente::Coupon()->applyToSubscription($id, $data);

>Os dados esperados pelo MOIP são:

    {
        "plan": {
            "code": "subscription-0001"
        },
        "coupon": {
            "code": "plan-0001"
        }
    }