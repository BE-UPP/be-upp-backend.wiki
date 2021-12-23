# Template do Relatório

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