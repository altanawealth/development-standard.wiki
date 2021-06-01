All the keys, secrets, password...should not be hardcoded in the code or in a local file on the server. Everything should be stored in AWS Parameter Store and loaded from the app.

Below some Python code to load secrets from Parameter store.

`
import os
import json
import requests
import boto3
`