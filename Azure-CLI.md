## Blob

[https://docs.microsoft.com/en-us/azure/storage/storage-azure-cli](https://docs.microsoft.com/en-us/azure/storage/storage-azure-cli)

### copy blob

```bash
# Copy blob from source account to destination account (destcontainer must exist, source-uri must be accessible)
az storage blob copy start \
    --account-name destaccountname \
    --account-key destaccountkey \
    --destination-blob destfile.png \
    --destination-container destcontainer \
    --source-uri https://sourceaccountname.blob.core.windows.net/sourcecontainer/sourcefile.png
```

Response

```json
{
  "completionTime": null,
  "id": "0ced5ea8-a2b3-4143-aea5-d0abc3082320",
  "progress": null,
  "source": null,
  "status": "success",
  "statusDescription": null
}
```