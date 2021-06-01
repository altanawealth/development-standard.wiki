All the keys, secrets, password...should not be hardcoded in the code or in a local file on the server. Everything should be stored in AWS Parameter Store and loaded from the app.

[Here](https://github.com/altanawealth/development-standard/blob/main/load-secrets.py) some Python code to load secrets from Parameter store.

