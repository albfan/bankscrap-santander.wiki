```
{
    "additionalProperties": false,
    "required": true,
    "type": "object",
    "description": "Bank transactions info",
    "properties": {
        "account": {
            "additionalProperties": false,
            "required": true,
            "type": "object",
            "description": "Bank account info",
            "properties": {
                "iban": {
                    "description": "IBAN reference",
                    "pattern": "",
                    "required": true,
                    "value": "XX1111111111111111111111",
                    "additionalProperties": false,
                    "type": "string"
                },
                "description": {
                    "description": "Bank account description",
                    "pattern": "",
                    "required": true,
                    "value": "A bank account description",
                    "additionalProperties": false,
                    "type": "string"
                }
            }
        },
        "transactions": {
            "additionalProperties": false,
            "required": true,
            "type": "array",
            "description": "Array of bank transactions",
            "properties": [
                {
                    "additionalProperties": false,
                    "required": true,
                    "type": "object",
                    "description": "Bank transaction info",
                    "properties": {
                        "date": {
                            "description": "Date of transaction",
                            "pattern": "",
                            "required": true,
                            "value": "01/01/2017",
                            "additionalProperties": false,
                            "type": "string"
                        },
                        "amount": {
                            "description": "Amount of transaction",
                            "pattern": "",
                            "required": true,
                            "value": "1,23",
                            "additionalProperties": false,
                            "type": "string"
                        },
                        "description": {
                            "description": "Description of transaction",
                            "pattern": "",
                            "required": true,
                            "value": "A transacction description",
                            "additionalProperties": false,
                            "type": "string"
                        }
                    }
                }
            ]
        }
    }
}
```

Ammount should be a number See #1
Date should be a date. See #2