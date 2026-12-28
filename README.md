# Hosting Bot (Render)

## Deploy
1. @BotFather se token **revoke** karke naya lo.
2. ZIP extract karke saari files (dot wali bhi) ek **private** GitHub repo me upload karo.
3. Render: New > Blueprint > repo select karo.
4. BOT_TOKEN, OWNER_ID, ADMIN_ID, ZAPUPI_API_KEY (optional) bharo aur Deploy.

## Notes
- render.yaml paid `starter` plan + 1 GB disk use karta hai, taaki files aur database delete na hon.
- Restart/redeploy ke baad Admin Panel > Run All Scripts dabao.
- Bot token sirf ek jagah chalao, warna 409 Conflict aayega.
- Hosted scripts sandbox me nahi hain. Sirf bharosemand files approve karo.
- ZapUPI webhook (optional): https://<app>.onrender.com/zapupi-webhook
