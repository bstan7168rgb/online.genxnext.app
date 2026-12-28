# Signing Keystore Directory

Place your release keystore locally at:

```text
keystore/myProject_keyAndCertBundle_2.jks
```

> **Security note:** `*.jks`, `*.keystore`, and `keystore.properties` are ignored by `.gitignore`.
> Never commit real signing keys or passwords to GitHub.

Provide signing credentials via environment variables when building a release bundle:

```bash
export OTV_KEYSTORE_PATH="keystore/myProject_keyAndCertBundle_2.jks"
export OTV_KEYSTORE_PASSWORD="<your-store-password>"
export OTV_KEY_ALIAS="<your-key-alias>"
export OTV_KEY_PASSWORD="<your-key-password>"

gradle :app:bundleRelease
```
