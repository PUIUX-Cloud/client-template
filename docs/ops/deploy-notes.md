# Deployment Notes

## Server Details
- Host: [To be configured]
- User: [To be configured]
- Path: `/var/www/[domain]`

## Deployment History

### [YYYY-MM-DD HH:MM] - Initial Setup
- Environment: [staging/production]
- Branch: [develop/main]
- Deployed by: [Agent/Person]
- Status: [Success/Failed]
- Notes: [Any notes]

---

## Rollback Procedure

If deployment fails:
```bash
cd /var/www/[domain]
ln -sfn releases/[previous-release] current
systemctl reload php-fpm nginx
```

---

## TODO:
- [ ] Document first deployment
- [ ] Update on each deploy
- [ ] Note any issues encountered
