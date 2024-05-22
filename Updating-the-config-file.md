This page describes all the changes that are required to update between config versions.

**Remember to change the config number at the top after completing the changes.**

# v1 to v2

Add:
```python
NETWORK_SHARE = {
    ...
    "username" = "your_smb_username",
    "password" = "your_smb_password",
}
```