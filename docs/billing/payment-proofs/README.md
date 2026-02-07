# Payment Proofs

This directory stores client payment proof documents (screenshots, receipts, etc.).

**⚠️ SECURITY:**
- This directory is `.gitignore`d
- Files here are NOT committed to Git
- Store locally only
- Backup securely

## Naming Convention
```
payment-[invoice-number]-[date].pdf
payment-0001-20260207.pdf
payment-0002-20260315.jpg
```

## Upload Process
1. Client sends payment proof via WhatsApp/Email
2. Finance agent saves here
3. Verifies payment
4. Updates `payments.log`
5. Sets `payment_verified = true` in `client.json`

---

**Never commit payment proofs to Git!**
