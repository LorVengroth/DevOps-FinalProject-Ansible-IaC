### Command to SSH

```bash
ssh -i ~/.ssh/gcp_devops devops@EXTERNAL_IP
```

### To Check the PUBLIC IP of that 3 machine 
```bash
gcloud compute instances list \
  --project=project-bd277efe-a49e-4d51-95f \
  --access-token-file=<(gcloud auth application-default print-access-token)
```
