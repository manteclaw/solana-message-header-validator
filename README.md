# Solana Message Header Validator

Validate Solana message header counts against account keys.

Validates a Solana message header offline: num_required_signatures, num_readonly_signed (must leave the fee payer writable), and num_readonly_unsigned checked against the account-key count, with every instruction program_id_index and account index required to be in range. Reports the four account classes: writable signers, readonly signers, writable unsigned, and readonly unsigned.

Single-file offline Python (standard library only), with a built-in `--self-test`. No network calls.

## Sample output

```
$ python3 solana_message.py message.json  # header 2 required / 1 readonly-signed / 1 readonly-unsigned, 5 account keys
{
  "valid": true,
  "writable_signers": 1,
  "readonly_signers": 1,
  "writable_unsigned": 2,
  "readonly_unsigned": 1
}
```

## Limits

Header and index math only on caller-supplied counts; it does not parse serialized transactions, verify signatures, or contact RPC.

## Get it

- **Payhip:** https://payhip.com/b/Bieq4 ($8)

This repository is documentation only — it contains no source code. The tool itself is the paid download at the Payhip link above.
