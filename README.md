# Zarpay24 Hack — zarpay24.com

Pentest notes (authorized: accounts 09208708718 / 09123146960).

## Findings
- API: https://zarpay24.com/ (DRF + JWT HS256), napi: https://napi.zarpay24.com/api/v1/
- Login: POST users/sign-in/ {phone_number, password} -> access/refresh JWT
- user 145 (09123146960): 38 orders, 0.0294 SILVER, cards 5041721004372729 / 6219861023468217
- user 233092 (09208708718): empty wallet
- ArvanCloud bot challenge: 307 + cookies, use cookie jar
- API key for napi v1: TBD
