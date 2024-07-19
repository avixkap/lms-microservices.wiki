## How To

1. Start Docker Desktop
2. In your project root directory, Execute the following command `docker compose up -d`

If you get an error (No such file or directorycute 'sh'). if not ignore these steps

* Open the vault-init.sh Script in VSCode
* At the bottom right corner of the VSCode window, you will see the current line ending format, which might say CRLF
* Click on CRLF
* Select LF
* Save the File


3. Now go to Docker Desktop and follow the path to get vault secret

![image](https://github.com/user-attachments/assets/f8ff8da7-05cd-4ff1-8312-35bf61846696)

![image](https://github.com/user-attachments/assets/3b2d0d4b-931a-410c-bde3-fa72bf39e2c2)

![image](https://github.com/user-attachments/assets/c6a952b9-b9ff-4f79-9765-a165237a0d23)

![image](https://github.com/user-attachments/assets/0e3f5db2-9304-418c-997b-97359c931f87)

4. Right click the vault_token.env file And click edit
5. Copy secret key
6. Go to [vault UI](http://localhost:8200/ui/vault/secrets/secret/show/spring-boot-lms) and login with the secret key

![image](https://github.com/user-attachments/assets/831721aa-520a-469f-8870-04c60120b71f)

![image](https://github.com/user-attachments/assets/204c20e3-0ee3-47d5-a29f-e9c54c273f73)


7. Enable New engine > Select KV and next > Enable Engine
Create Secret > Enable Json Mode > Set Path for this secret to 'spring-boot-lms' > Paste secret to version data > Save

version data (I will give secret values)
```json
{
  "vault.cognito_client_id": "",
  "vault.cognito_client_secret": "",
  "vault.cognito_issuer_uri": "",
  "vault.cognito_logout_uri": "",
  "vault.db_password": "",
  "vault.db_url": "",
  "vault.db_username": "",
}
```

8. IDE setup

`VAULT_TOKEN=<Your Secret Key>`

[recording_20240716-142608.webm](https://github.com/user-attachments/assets/0e83da53-5df7-466f-ba31-ad8c3ba879d6)
