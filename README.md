# EC2 Backup Archive

The encrypted EC2 backup archive is distributed as a GitHub Release asset because it is 1.67 GiB and should not be committed as a normal Git file.

- Release: [EC2 Full Backup 2026-12-20](https://github.com/godrenkon/pack/releases/tag/ec2-backup-20261220)
- Asset: `ec2-full-backup.zip.enc`
- Encryption: OpenSSL AES-256-CBC with PBKDF2 (600,000 iterations)
- Decryption key: stored separately; never commit it to this repository.

See [analysis/README.md](analysis/README.md) for the analysis workflow and findings.
