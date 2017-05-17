### Listar Todas as Faturas de Uma Assinatura

> Retorna um json. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#listar-todas-as-faturas-de-uma-assinatura, '').

    \MoipRecorrente::Invoice()->find($id_assinatura)
    
### Buscar Detalhes de Uma Fatura

> Retorna um json. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#consultar-detalhes-de-uma-fatura, '').

    \MoipRecorrente::Invoice()->findDetail($id_assinatura)
    