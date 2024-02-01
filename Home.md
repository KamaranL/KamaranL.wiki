# KamaranL

- [KamaranL](#kamaranl)
  - [Validation](#validation)
    - [Scripts](#scripts)

## Validation

### Scripts

Feel free to validate the signature included with any of my scripts for your peace of mind.

**Items Needed**:

- [openssl](https://www.openssl.org/)
- signature file - included in *most* script repositories as **sig_\<script_name>.bin**</sup>
- [my public key](https://github.com/KamaranL/KamaranL/tree/main/public/keys)

```bash
$ openssl sha256 -verify kamaranl.rsa.pub -signature sig_<script_name>.bin <script_name>
# Verified OK
```

If anything but **Verified OK** is returned, feel free to shoot me an email or raise an issue on the script's repository.
