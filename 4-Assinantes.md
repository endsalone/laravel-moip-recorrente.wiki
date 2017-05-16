### Listar todos os Assinantes

> Retorna um json contendo todos os assinantes cadastrados no MOIP. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#listar-assinantes, '').

    \MoipRecorrente::Subscriber()->all();
    
### Buscar Assinante

> Retorna um json contendo o assinante cadastrado MOIP. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#consultar-assinante, '').

    \MoipRecorrente::Subscriber()->find($id_assinante);
    
### Criar novo Assinante

> Retorna um json de sucesso com status 200 caso seja inserido com sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#criar-assinante, '').

    $data = $request->all();
    \MoipRecorrente::Subscriber()->create($data);
    
> Os dados esperados pelo MOIP são:

    {
        "code": "cliente01",
        "email": "nome@exemplo.com.br",
        "fullname": "Nome Sobrenome",
        "cpf": "22222222222",
        "phone_area_code": "11",
        "phone_number": "934343434",
        "birthdate_day": "26",
        "birthdate_month": "04",
        "birthdate_year": "1980",
        "address": {
                "street": "Rua Nome da Rua",
                "number": "100",
                "complement": "Casa",
                "district": "Nome do Bairro",
                "city": "São Paulo",
                "state": "SP",
                "country": "BRA",
                "zipcode": "05015010"
        },
        "billing_info": {
                "credit_card": {
                        "holder_name": "Nome Completo",
                        "number": "4111111111111111",
                        "expiration_month": "04",
                        "expiration_year": "18"
                }
         }
    }

### Editar dados do Assinante existente

_(Não é possível editar os dados do cartão)_

> Retorna um json de sucesso com status 200 caso seja inserido com sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#alterar-assinante, '').

    $data = $request->all();
    \MoipRecorrente::Subscriber()->edit($id_do_assinante, $data);

> Os dados esperados pelo MOIP são:

    {
        "code": "cliente01",
        "email": "nome@exemplo.com.br",
        "fullname": "Nome Sobrenome",
        "cpf": "22222222222",
        "phone_area_code": "11",
        "phone_number": "934343434",
        "birthdate_day": "26",
        "birthdate_month": "04",
        "birthdate_year": "1980",
        "address": {
                "street": "Rua Nome da Rua",
                "number": "100",
                "complement": "Casa",
                "district": "Nome do Bairro",
                "city": "São Paulo",
                "state": "SP",
                "country": "BRA",
                "zipcode": "05015010"
        }
    }

### Editar dados de Cartão do Assinante existente

_(Não é possível editar os pessoais do assinante)_

> Retorna um json de sucesso com status 200 caso seja inserido com sucesso. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#atualizar-cartão-do-assinante, '').

    $data = $request->all();
    \MoipRecorrente::Subscriber()->editBillingInfo($id, $data);

> Os dados esperados pelo MOIP são:

    {
        "credit_card": {
        "holder_name": "Nome Completo",
        "number": "4111111111111111",
        "expiration_month": "04",
        "expiration_year": "18"
    }