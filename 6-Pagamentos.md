### Listar Todos os Pagamentos de Uma Fatura

> Retorna um json com todos os pagamentos. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#listar-todos-os-pagamentos-de-uma-fatura, '').

    \MoipRecorrente::Payment()->find($id_fatura)
    
### Consultar Detalhes de Um Pagamento da Assinatura

> Retorna um json contendo o detalhes. [(MOIP DOC)](https://dev.moip.com.br/v1.5/reference#consultar-detalhes-de-um-pagamento-da-assinatura, '').

    \MoipRecorrente::Payment()->findDetail($id_fatura)
