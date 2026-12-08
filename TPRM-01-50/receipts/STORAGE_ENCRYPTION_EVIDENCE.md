# STORAGE ENCRYPTION EVIDENCE

Source: Only-SMPP commit `7a84c6c7f344ef59fc3d9b5c5225118bdba965b7`, file `docs/compliance/valuefirst-tprm-2026/public-evidence/backup-and-dr/LIVE_MESSAGE_ARCHIVE_ENCRYPTION_ASSESSMENT.md`, Git blob `cc35fb0be44a5dcb98e43300ed686d769b824de2`. Historical source extract; no new test performed.

Historical recorded schema excerpt (not proof of encrypted or masked values):

```text
Table "public.message_content_audits"
  Column           | Type                     | Nullable | Default
-------------------+--------------------------+----------+--------------------
  content_sha256   | character varying(64)    | not null | 
  redaction_status | character varying(32)    |          | 'full'::varchar
  content_text     | text                     |          | [Masked/Redacted]
  captured_at      | timestamp with time zone | not null | 
  expires_at       | timestamp with time zone | not null | ```

Historical recorded backup encryption excerpt:

```text
    status: ok
    cipher: mixed
        repo1: none
        repo2: aes-256-cbc
```

The source reports primary block-storage and local backup encryption exceptions, and encrypted offsite backup. Hashes and redaction metadata do not prove that every stored value is masked or encrypted.
