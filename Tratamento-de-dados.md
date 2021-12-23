# Template do tratamento de dados

Assim como o formulário foi feito de forma dinâmica (ver: [Template Formulário](https://github.com/BE-UPP/be-upp-frontend/wiki/Formul%C3%A1rio)), o tratamento também foi feito de forma dinâmica e, portanto, também precisa de um template com as regras.

## Estrutura Geral

 
```json
{
    "version": "<version-number>", // OBRIGATÓRIO
    "operations": [ 
    	{
    	    "name": "<name-string>", // OBRIGATÓRIO
    	    "type": "<type>", // OBRIGATÓRIO
            "input": [ // OBRIGATÓRIO
                "<input-1>", 
                "<input-2>",
                ...
                "<input-n>"
            ],
    	    "output": [ // OBRIGATÓRIO
    	        "<output-1>",
                "<output-2>", 
                ...
                "<output-n>"
    	    ]    	
    	},
        ...
    ]
}
```