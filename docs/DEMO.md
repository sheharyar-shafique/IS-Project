# SDMS demonstration script

A walkthrough for the live demonstration and presentation, about 10 minutes. Everything runs on localhost with the fictional `seed-demo` accounts; no real data is involved.

## Before you start

Reset to a clean state so the output matches this script:

```bash
# stop the server if it is running, then delete the instance/ folder
python manage.py seed-demo      # prints the demo passwords and the three document IDs - keep this terminal visible
python run.py                   # http://127.0.0.1:5000
```

Open a second terminal for the attack scripts, and two browser windows (one normal, one private) so two users can be signed in at the same time.

## Part A: the working application (about 4 minutes)

| # | Do this | Point to make |
|---|---|---|
| 1 | Log in as `alice`. | "My documents" lists her three documents. Titles are decrypted in memory for her only; the database holds them encrypted. |
| 2 | Upload any small file. | The flash message says it was encrypted, signed and stored. The document page shows her role, the version, the signer and the protection used. |
| 3 | Click **Download**, then **Verify integrity**. | All checks pass: ciphertext hash, Ed25519 signature, key unwrap, GCM tags, plaintext hash. |
| 4 | Under **Sharing**, share the new document with `carol` as viewer, expiring in 1 day. | Sharing wraps the document key for carol's public key. Only the owner sees this form. |
| 5 | In the private window, log in as `carol` and open the shared document. | She can download and verify, but has no upload, sharing or delete sections. |
| 6 | As alice, click **Revoke & re-key**. Refresh carol's page. | The version number goes up (new key, new ciphertext) and carol gets "Access denied" on the very next request. |
| 7 | Log out carol, log in as `admin`. Show **Overview**, **Users**, **Audit log** (filter outcome = `denied`) and **Integrity scan**. | The administrator manages accounts and investigates activity. |
| 8 | Still as admin, paste the URL of one of alice's documents. | 403. Administrators hold no document keys, so they cannot read documents. |

## Part B: selected security tests (about 5 minutes)

Run these in order. The last two damage the demo data on purpose, and `http_attacks.py` gives the expected results only once per fresh seed.

```bash
python attacks/http_attacks.py                    # scenarios 1, 2, 5, 6 over real HTTP - every line should say PASS
python attacks/storage_exposure.py                # scenario 3 - what a stolen database + storage folder reveals
python attacks/tamper_document.py flip <doc_id>   # scenario 4 - use the "Q4 Salary Review" ID printed by seed-demo
python manage.py integrity-scan                   # the tampered document is reported as TAMPERED
python manage.py verify-audit                     # scenario 7, before: INTACT
python attacks/tamper_audit.py modify             # SQL edits refused, then a raw edit with the triggers dropped
python manage.py verify-audit                     # after: TAMPERING DETECTED, with the entry number
```

What to show in the browser alongside the scripts:

- After `http_attacks.py`: refresh the admin **Overview** to show the alerts the probes raised.
- After `tamper_document.py`: as alice, **Download** the tampered document (the "Integrity check failed" page, HTTP 409) and open **Verify integrity** to see which checks fail. As admin, open **Integrity scan**.
- After `tamper_audit.py`: as admin, open `/admin/audit/verify`.

The automated suite (`python -m pytest -v tests/`, 46 tests) takes a few minutes, so run it before the session or show the saved output in `docs/evidence/05_pytest_full_suite.txt`.

## Part C: limitations to state openly (about 1 minute)

- The server sees plaintext and holds unlocked keys while a user is logged in.
- Copies downloaded before revocation cannot be recalled.
- The audit log is tamper-evident, not tamper-proof.
- There is no multi-factor authentication.

## Reset afterwards

Stop the server, delete `instance/` and run `python manage.py seed-demo` again.
