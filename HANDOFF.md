# AquaFlow: daily Instagram product post (handoff)

**Status (02 Dec 2026):** working end to end. A test post was published at **19:37 IST** (n8n execution #928, status success). The daily 9:00 AM IST schedule is built but switched **off**, because the test account is a personal one.

## What it does
Every day at 9:00 AM IST, one AquaFlow product is posted to Instagram, with an AI-written caption and hashtags. No one has to do anything by hand.

## How it works
```
n8n (self-hosted, Oracle VM, Asia/Kolkata)
  1. Schedule trigger 9:00 AM (or manual "Test workflow")
  2. GET getDailyProduct ── Firebase Cloud Function (asia-south1)
       • protected by a bearer token (Secret Manager: DAILY_PRODUCT_API_TOKEN)
       • reads active products from Firestore and rotates one per day
  3. Groq LLM (openai/gpt-oss-120b) ── caption + 8 hashtags
       • uses only real product fields (name, brand, category, description, price)
       • told not to invent specs or offers
  4. Image = the product's own Firestore imageUrl
       • public 1024×1024 JPEG on Firebase Hosting, Instagram-ready
       • optional Cloudinary copy (unsigned preset), off by default
  5. POST {imageUrl, caption, sku, name} → Make.com webhook
Make.com scenario
  6. Custom webhook → Instagram for Business "Create a Photo Post"
       • Facebook Page "Aquaflow" linked to the Instagram account
```

## Stack and cost
| Part | Service | Cost |
|---|---|---|
| Orchestration | n8n 2.9.4, self-hosted (Docker) on an Oracle Cloud VM | Free tier |
| Product data | Firebase Cloud Functions Gen2 + Firestore | Free tier |
| Caption AI | Groq API | Free tier |
| Images | Firebase Hosting (existing product photos) | Free tier |
| Instagram publishing | Make.com (free plan, ~2 ops/post) | Free |

## Security
- No secrets in the workflow file or the repo. The feed token and Groq key live in encrypted n8n credentials, and the Instagram login lives in Make.
- The feed endpoint rejects requests without the token: **401** without it, **200** with it (checked).
- The n8n editor isn't exposed to the internet; it's reached through an SSH tunnel.
- The Make webhook URL is kept only in the n8n Config node (treat it like a password).

## Files
- `automation/(workflow export withheld)`: the n8n workflow (imported on the VM as ID `aquaflowdailyig1`)
- `automation/(workflow export withheld)`: alternative that posts straight to the Instagram Graph API (needs a Meta app token)
- `automation/README.md`: full setup and troubleshooting
- `functions/src/index.ts` → `getDailyProduct`: the product feed

## Demo recording script (~2 min)
1. **Open the n8n editor.** Run the tunnel command below, then open http://localhost:5678 and the workflow **AquaFlow Daily Instagram Product Post**. Show the node chain and the 9 AM schedule (timezone Asia/Kolkata).
   ```
   ssh -i $HOME\.ssh\<your-ssh-key> -N -L 5678:127.0.0.1:5678 ubuntu@<YOUR_VM_IP>
   ```
2. **Show the product feed.** Click *Get product of the day* to show the product pulled live from Firestore (name, price, imageUrl).
3. **Show the caption.** Click *Generate caption and hashtags* to show the Groq caption.
4. **Show Make.** Open the scenario (Webhook → Instagram for Business) and show the last run's bubble.
5. **Run it live.** Click **Test workflow** in n8n: every node turns green, then Make runs.
6. **Show the result.** Open Instagram and show the new post.
7. *(Optional)* Show the admin panel's product list, to make the point that the post comes from the same Firestore catalog.

## Before going live daily
1. Create a dedicated AquaFlow Instagram account (Business), link it to the "Aquaflow" Facebook Page, and pick it in the Make module.
2. In n8n, switch the workflow **Active**. In Make, keep the scenario **On**.
3. Delete the test post from the personal account.
