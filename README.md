# ewf2ntlm
This tool extracts NTLM hashes from an Evidence Witness File (EWF, .E01). The tool searches all NTFS partitions and extracts SAM and SYSTEM hives in order to compute the NTLM user hash for each user.

## Requirements
```
pycryptodome
pytsk3
libewf-python
```

## Building for Windows

```
pyinstaller --onefile ewf2ntlm.py --name EWF2NTLM --clean
pyinstaller --onefile dd2ntlm.py --name DD2NTLM --clean
```

## Sources
- [https://github.com/vincd/samdumpy](https://github.com/vincd/samdumpy)