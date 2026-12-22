# Findings round 2 (2026-12-22)

## Verified accounts
- 233092 (09208708718): مهرشاد دریغ, national 0250936151, birth 2008-04-12,
  account_uid 910900233092, invite JOCYJB, layers: phone-otp
- 145 (09123146960): محمد دریغ, national 0492097976, birth 1971-06-15,
  account_uid 910900000145, invite AGFL1R, 38 orders, 21 deposits, 7 withdrawals,
  cards 5041721004372729 (id 18384) + 6219861023468217 (id 117), both state DN

## Endpoint map (from Next.js chunks)
users/: sign-in/, sign-in/history/, sign-in/phone/, sign-in/verify-phone/,
refresh/, profile/, banks/, cards/, verified-cards/, address/,
address/request/, address/verify/, security-layers/panel/<name>/activate/,
forget-password/phone/, forget-password/phone-verify/, forget-password/apply/,
sign-up/phone/, sign-up/verify-phone/, gifts/gift-card/, gifts/referral/,
update-phone-number/, iran-provinces/
market/: buy/, sell/, coins/, orders/, products/, baskets/, requests/,
delivery-settings/
assets/: my-boxes/, fiat-balance/, internal-transfers/deposits/, internal-transfers/withdraws/
irt/: deposit-token/, deposit-configs/, deposits/, withdrawals/, withdraw/,
bank-deposits/parsian/, delivered-coins/, loan-requests/

## Attacks
- market/buy + sell: min/max value validated server-side (400012/400013). Negative qty rejected.
- deposit-token: requires verified card state != DN (cards stuck DN).
- SQLi time-based on history page + coins symbol: no delay (parameterized).
- JWT HS256 secret: not in 10k wordlist + zarpay mutations (random Django key likely).
- napi API key: docs say manual via support; no api-key string in any JS chunk.
- Forget-password OTP brute (000000-999999, 40 workers): running.

## Round 3 (2026-12-22)
- Subdomains: admin/gapi (cert only, no DNS), merchant/docs (GitHub Pages),
  shop (ArvanCloud), napi (ArvanCloud)
- S3 bucket zarbucket (s3.ir-thr-at1.arvanstorage.ir): PUBLIC LIST, 117 keys,
  only images (banners/physical_products/coin_icons) — no dumps
- irt/bank-deposits/parsian/: company IBAN IR340540126047001710635608,
  card 6221061252864899, account 47001710635608 (bank 054 Parsian)
- market/orders/<id>/ detail: 404 (list only, token-scoped)
- JWT secret: rockyou 14.3M crack running (Python HMAC, multiprocessing)
