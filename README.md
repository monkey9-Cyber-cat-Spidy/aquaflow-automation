# Daily Instagram product post (n8n + Make.com)

`(workflow export withheld)` runs every day at 9:00 AM IST:

1. **Config**: non-secret settings (feed URL, Groq model, Make webhook URL, Cloudinary cloud name).
2. **Get product of the day**: calls the `getDailyProduct` function. It picks one active Firestore product per day and rotates through all of them.
3. **Generate caption and hashtags**: Groq (`openai/gpt-oss-120b`, low reasoning effort) writes a caption from the product's name, brand, category, description and price only.
4. **Cloudinary configured?**: if a cloud name is set, the product image is copied to Cloudinary. Otherwise the original image URL is used as it is.
5. **Send post to Make (Instagram)**: POSTs `{imageUrl, caption, sku, name}` to a Make.com webhook. A Make scenario then publishes the photo with Make's Instagram for Business connection.

Why Make: the direct Instagram Graph API route needs a Meta app token, and getting one failed on 02 Dec 2026 ("Invalid platform app", and no Facebook Page linked to the account). Make connects to Instagram with its own login button, so you never handle a token. The direct-API version is kept in `(workflow export withheld)` in case you want it later.

The image is the product's own `imageUrl` from Firestore. All 50 products have one, hosted at `https://<your-firebase-project>.web.app/products/<SKU>.jpg` (public, 1024×1024 JPEG), which Instagram accepts as is.

No secrets live in the workflow file.

## Where it runs
The workflow runs on the existing self-hosted n8n (2.9.4) on the Oracle VM `<YOUR_VM_IP>`, in the same container as the WhatsApp bot (`whatsapp-bot-n8n-1`, timezone `Asia/Kolkata`). It's imported as **"AquaFlow Daily Instagram Product Post"** (ID `aquaflowdailyig1`) and is **inactive**.

The n8n editor listens only on the VM's localhost, so open it through an SSH tunnel:
```
ssh -i $HOME\.ssh\<your-ssh-key> -N -L 5678:127.0.0.1:5678 ubuntu@<YOUR_VM_IP>
```
Keep that window open and browse to http://localhost:5678. Every call is outbound, so no port or Caddy change is needed.

To re-import after editing the JSON, copy it to the VM, then run:
```
docker cp file.json whatsapp-bot-n8n-1:/tmp/w.json
docker exec whatsapp-bot-n8n-1 n8n import:workflow --input=/tmp/w.json
```
The same `id` overwrites the existing copy. Check the credentials and Config again afterwards.

## 1. Product feed (already done)
- `getDailyProduct` is deployed in `asia-south1` (project `<your-firebase-project>`).
- URL: `https://asia-south1-<your-firebase-project>.cloudfunctions.net/getDailyProduct`
- Secret `DAILY_PRODUCT_API_TOKEN` exists. A request without the token returns 401. With the token it returns 200 and a product.
- To read the token, run this in your own terminal. It prints the value, so don't share the output:
  ```
  npx firebase functions:secrets:access DAILY_PRODUCT_API_TOKEN --project <your-firebase-project>
  ```

## 2. n8n credentials (Header Auth)
| Credential name | Header name | Header value | Used by node |
|---|---|---|---|
| AquaFlow daily product | `Authorization` | `Bearer <DAILY_PRODUCT_API_TOKEN>` | Get product of the day |
| Groq | `Authorization` | `Bearer <your Groq API key>` | Generate caption and hashtags |

## 3. Make.com scenario (only you can do this)
The Instagram account must be a professional account (Business or Creator). Make's Instagram for Business module may also need the account linked to a Facebook Page. If Make asks for that, link it first: Instagram app → Edit profile → **Page** → create or connect.

1. Sign up at https://www.make.com. The free plan gives 1,000 operations a month; each daily post uses about 2.
2. **Create a new scenario.**
3. Add the first module, **Webhooks → Custom webhook**: click **Add**, name it `aquaflow-instagram`, and **Copy address to clipboard**.
   Treat that URL like a password: anyone who has it can post to your Instagram. Paste it only into the n8n Config node, never into this repo.
4. In n8n, set **Config → makeWebhookUrl** to that URL.
5. In Make, click **Run once** so the webhook listens. Then in n8n, open the **Send post to Make (Instagram)** node and click **Execute step**, or run **Test workflow**. Make now learns the fields (`imageUrl`, `caption`, `sku`, `name`). The webhook only receives the data at this point; nothing is posted yet.
6. Add a second module, **Instagram for Business → Create a Photo Post**:
   - **Connection → Add**, then log in with Facebook/Instagram and allow access to the account.
   - **Page / Instagram account**: choose your account.
   - **Photo URL**: map `imageUrl` from the webhook.
   - **Caption**: map `caption`.
7. **Save** the scenario and switch it **ON**, with scheduling set to *Immediately as data arrives*.

## 4. Cloudinary (optional, only you can do this)
1. Sign up at https://cloudinary.com (free plan). The **cloud name** is on the dashboard.
2. Go to Settings → **Upload** → *Upload presets* → **Add upload preset**:
   - Name: `aquaflow_instagram`
   - Signing mode: **Unsigned**
   - Save.
3. Put the cloud name in **Config → cloudinaryCloudName**. Leave it empty to skip Cloudinary.

## 5. Test, then switch on the schedule
1. Through the tunnel, open the workflow, select both credentials, and fill in **Config → makeWebhookUrl**.
2. Click **Test workflow**. It runs from the **Test run (manual)** trigger, and Make posts the photo.
3. Check the post on Instagram (caption accurate, right image).
4. Turn the workflow **Active** only after a good test post. The 9 AM schedule uses `Asia/Kolkata`.

If a step fails:
- **401 from the feed**: the credential value must be `Bearer ` followed by the token.
- **n8n gets 410 or 404 from Make**: the scenario is off, or the webhook was deleted.
- **Make error "media could not be fetched"**: open `imageUrl` in a private window. It must load without a login.
- **Make connection error**: reconnect Instagram in Make (Connections → Reauthorize).

---
> **Public showcase copy.** Server pricing logic, security rules, invoice generation, dealer screens, seed scripts, deployment config and the importable workflow are withheld; those files are replaced by short descriptions. The full source is private.
