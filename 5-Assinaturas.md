### Listar todas Assinaturas

> Retorna um json contendo todas assinaturas. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#listar-assinaturas).

    \MoipRecorrente::Subscription()->all()

### Buscar detalhes de uma Assinatura

> Retorna um json contendo com todas assinaturas. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#consultar-detalhes-de-uma-assinatura).

    \MoipRecorrente::Subscription()->find($id_assinatura);

### Criar nova Assinatura

Associar assinante existente a um plano

> Retorna um json de sucesso com status 200 caso a assinatura seja feita com sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#criar-assinatura).

    $data = $request->all();
    \MoipRecorrente::Subscription()->create($data);

> Os dados esperados pelo MOIP são:

    {
        "code": "assinatura01",
        "amount": "9990",
        "payment_method": "CREDIT_CARD",
        "plan" : {
            "code" : "plano01"
        },
        "customer" : {
            "code" : "cliente01"
        }
    }

### Criar nova Assinatura + Usuário

Criar um novo Assinante associando com um plano existente

> Retorna um json de sucesso com status 200 caso a assinatura seja feita com sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#criar-assinatura).

    $data = $request->all();
    \MoipRecorrente::Subscription()->createWithNewUser($data);

> Os dados esperados pelo MOIP são:

    {
        "code": "assinatura21",
        "amount": "9990",
        "payment_method": "CREDIT_CARD",
        "plan": {
            "name": "Plano Especial",
            "code": "planonew"
        },
        "customer": {
            "code": "cliente01",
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
                    "expiration_year": "15"
                 }
            }
        }
    }

### Suspender Assinatura

> Retorna um json de sucesso com status 200 caso a assinatura seja suspensa com sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#suspender-assinatura).

    \MoipRecorrente::Subscription()->suspend($id_assinatura, $id_assinatura);

### Reativar Assinatura

> Retorna um json de sucesso com status 200 caso a assinatura seja reativada com sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#reativar-assinatura).

    \MoipRecorrente::Subscription()->active($id_assinatura, $id_assinatura);

### Cancelar Assinatura

> Retorna um json de sucesso com status 200 caso a assinatura seja cancelada com sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#cancelar-assinatura).

    \MoipRecorrente::Subscription()->cancel($id_assinatura, $id_assinatura);

### Editar Assinatura existente

> Retorna um json de sucesso com status 200 caso a assinatura seja salva com sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#alterar-assinatura).

    $data = $request->all();
    \MoipRecorrente::Subscription()->edit($id_assinatura, $data);

> Os dados esperados pelo MOIP são:

    {
        {
            "plan": {
            "code": "codigo_do_novo_plano"
        },
        "amount": "9990",
        "next_invoice_date": {
            "day": "05",
            "month": "01",
            "year": "2017"
        }
    }