# Workflow outline

The importable n8n export is kept private. Node chain:

```
Schedule (09:00 Asia/Kolkata)  ─┐
Manual trigger ─────────────────┴─> Get product of the day (HTTP, bearer token)
  -> Generate caption + hashtags (Groq LLM, real product fields only)
  -> Pick image (product imageUrl, optional Cloudinary copy)
  -> POST {imageUrl, caption, sku, name} to Make.com webhook
  -> Make: Instagram for Business "Create a Photo Post"
```
