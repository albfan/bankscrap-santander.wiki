```
{
    "additionalProperties": false,
    "required": true,
    "type": "object",
    "description": "Bank account info",
    "properties": {
        "accounts": {
            "additionalProperties": false,
            "required": true,
            "type": "array",
            "description": "Array of banck accounts",
            "properties": [
                {
                    "additionalProperties": false,
                    "required": true,
                    "type": "object",
                    "description": "Bank account info",
                    "properties": {
                        "amount": {
                            "description": "Actual ammount of cash",
                            "pattern": "",
                            "required": true,
                            "value": "123,45",
                            "additionalProperties": false,
                            "type": "string"
                        },
                        "iban": {
                            "description": "IBAN reference",
                            "pattern": "",
                            "required": true,
                            "value": "XX1111111111111111111111",
                            "additionalProperties": false,
                            "type": "string"
                        },
                        "name": {
                            "description": "Name of bank jaccount",
                            "pattern": "",
                            "required": true,
                            "value": "A name",
                            "additionalProperties": false,
                            "type": "string"
                        },
                        "description": {
                            "description": "Description of bank account",
                            "pattern": "",
                            "required": true,
                            "value": "A description",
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

quirk: ammount should be a number not a string See #1