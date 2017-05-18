### Listar todos os Cupons

> Retorna um json contendo todos os cupons cadastrados no MOIP. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#listar-coupons)

    \MoipRecorrente::Coupon()->all();
  
### Buscar Cupom
  
> Retorna um json. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#consultar-coupon)

    \MoipRecorrente::Coupon()->find($id_cupom);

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
    \MoipRecorrente::Coupon()->applyToSubscription($id_cupom, $data);

> Os dados esperados pelo MOIP são:

    {
        "plan": {
            "code": "subscription-0001"
        },
        "coupon": {
            "code": "plan-0001"
        }
    }

### Associar um Coupon a uma nova Assinatura

> Retorna um json de sucesso com status 200 caso sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#associar-um-coupon-a-uma-nova-assinatura)

    $data = $request->all();
    \MoipRecorrente::Coupon()->applyToNewSubscription($data);

> Os dados esperados pelo MOIP são:

    {
      "code": "subscription-0001",
      "plan": {
        "code": "plano-0001"
      },
      "customer": {
        "code": "cliente-0001",
        "email": "nome@exemplo.com.br",
        "fullname": "Nome Sobrenome",
        "cpf": "22222222222",
        "phone_number": "934343434",
        "phone_area_code": "11",
        "birthdate_day": "26",
        "birthdate_month": "04",
        "birthdate_year": "1986",
        "address": {
          "street": "Rua nome da Rua",
          "number": "170",
          "complement": "Casa",
          "district": "Bairro",
          "city": "São Paulo",
          "state": "SP",
          "country": "BRA",
          "zipcode": "00000000"
        },
        "billing_info": {
          "credit_card": {
            "holder_name": "Nome Completo",
            "number": "4111111111111111",
            "expiration_month": "04",
            "expiration_year": "18"
          }
        }
      },
      "coupon": {
        "code": "coupon-0001"
      }
    }

### Ativar Cupom

> Retorna um json de sucesso com status 200 caso sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#ativar-e-inativar-coupons)

    \MoipRecorrente::Coupon()->active($id_cupom);


### Desativar Cupom

> Retorna um json de sucesso com status 200 caso sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#ativar-e-inativar-coupons)

    \MoipRecorrente::Coupon()->inactive($id_cupom);

### Remover Cupom de Assinatura

> Retorna um json de sucesso com status 200 caso sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#excluir-coupon-de-uma-assinatura)

    \MoipRecorrente::Coupon()->removeFromSubscription($id_cupom);


