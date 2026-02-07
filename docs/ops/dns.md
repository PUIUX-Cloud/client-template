# DNS Configuration

## Required DNS Records

### For Beta/Staging (على puiux.cloud):
Managed by PUIUX team - no action needed from client.

### For Production (على دومين العميل):

**Option A: A Records (Recommended)**
```
Type: A
Name: @
Value: [Server IP]
TTL: 3600

Type: A
Name: www
Value: [Server IP]
TTL: 3600
```

**Option B: CNAME (Alternative)**
```
Type: CNAME
Name: www
Value: [target domain]
TTL: 3600
```

## SSL/TLS
- Let's Encrypt SSL will be configured automatically
- Certificate renewal: automatic (every 90 days)

## Verification
After adding DNS records, verify with:
```bash
dig yourdomain.com
dig www.yourdomain.com
```

Wait 5-60 minutes for DNS propagation.

## Gate Update
Once verified, update `client.json`:
```json
{
  "gates": {
    "dns_verified": true
  }
}
```

## TODO:
- [ ] Share server IP with client
- [ ] Client adds DNS records
- [ ] Verify DNS propagation
- [ ] Update gate in client.json
