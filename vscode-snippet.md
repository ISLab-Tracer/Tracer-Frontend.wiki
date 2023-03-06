### vscode snippet - frontend

```
"marker": {
		"prefix": "mark",
		"body": [
			"/* Router */",
			"/* State */",
			"/* Functions */",
			"/* Hooks */",
			"/* Render */",
		],
		"description": "Marking"
	},
	"apiconstant": {
		"prefix": "apiconstant",
		"body": [
			"/**",
			"* @method $1",
			"* @param $2",
			"*/"
		],
		"description": "Marking"
	},
	"api_implement": {
		"prefix": "rapi",
		"body": [
			"$1: async ($2) => {",
			"    try {",
			"        const url = $3",
			"        const result = await \\$http.$4(url)",
			"        const { status, message, data} = result;",
			"        if (status === 200) {",
			"            return data;",
			"        }",
			"        throw message;",
			"    } catch (e) {",
			"        console.log(e);",
			"        throw e;",
			"    }",
			"},"
		]
	}
```