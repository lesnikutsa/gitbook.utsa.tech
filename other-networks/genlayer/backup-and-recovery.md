# 💾 Backup & Recovery

### What to save

Keep the owner key or seed phrase in an encrypted offline backup. Losing it may make withdrawing or managing stake impossible. Keep the encrypted operator keystore and its passphrase separately

### Back up server configuration and operator key

Create a restricted archive. It contains secrets, including `.env`; move it to encrypted offline storage using a trusted method. Never upload it to public storage

```bash
cd /opt/genlayer-node/v0.6.1
umask 077
mkdir -p /root/genlayer-backups
tar -czf /root/genlayer-backups/clarke-$(date -u +%Y%m%d-%H%M%S).tar.gz \
  configs/node/config.yaml configs/node/protocol-manifest.json \
  data/node/keystore .env /etc/systemd/system/genlayer.service
tar -tzf "$(ls -t /root/genlayer-backups/clarke-*.tar.gz | head -n 1)"
```

This is a configuration/key backup, not a consistent snapshot of live node databases. For database backups, stop the service and follow the official snapshot/upgrade instructions. Do not delete the original files

### Move to another server

1. Prepare the new server and verify the release and Clarke manifest.
2. Stop the old validator before enabling the same operator on another server.
3. Restore the encrypted keystore, public config and private environment with the correct permissions. Re-run GenVM setup if the install directory changes.
4. Check the registered operator on-chain and run doctor.
5. Start the new service, let it sync and check its health and consensus status.

Do not restore an old database across incompatible deployments. An operator key can be rotated by the authorized owner; use the official rotation procedure rather than creating a second validator automatically

