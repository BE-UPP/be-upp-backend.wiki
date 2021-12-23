# Template do Relatório

Assim como o formulário e o tratemento foram feitos de forma dinâmica (ver: [Template Formulário](https://github.com/BE-UPP/be-upp-frontend/wiki/Formul%C3%A1rio) e [Tratamento de dados](https://github.com/BE-UPP/be-upp-backend/wiki/Tratamento-de-dados)), o relatório também foi feito de forma dinâmica e, portanto, também precisa de um template com as regras.

## Estrutura Geral

```json
{
    "version": "<version-number>", // OBRIGATÓRIO
    "pages": [
        {
            "pageLabel": "<page-label-text>", // OBRIGATÓRIO
            "values": [ // OBRIGATÓRIO
                "<value-1>",
                "<value-2>",
                ...
                "<value-n>",
            ],
            "items": [ // OBRIGATÓRIO
                {
                    "label": "<label-text>", // OBRIGATÓRIO
                    "type": "<type>", // OBRIGATÓRIO
                    "content": [ // OBRIGATÓRIO
                        "<content-id || string>", 
                        ..., 
                        "<content-id-n || string-n>"
                    ]
                },
                ...
            ],
            ...
        },
        ...
    ]
}
```