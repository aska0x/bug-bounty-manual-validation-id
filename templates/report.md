# Template Report Bug Bounty

## Title

[Jenis bug] allows [peran rendah] to [dampak] on [fitur/aset in-scope]

## Summary

Jelaskan bug dan dampaknya dalam 3-5 kalimat. Jangan melebih-lebihkan.

## Scope

- Program:
- Asset:
- Account/role used:
- Test data: dummy data owned by the researcher

## Steps to reproduce

1. Log in as test account A.
2. Create dummy marker data.
3. Log in as test account B.
4. Perform the minimal request/action.
5. Observe the unauthorized result.

## Actual result

Apa yang benar-benar terjadi.

## Expected result

Server should verify ownership/role and reject the request.

## Impact

Siapa terdampak, data/fungsi apa yang terpengaruh, dan batas dampak yang terbukti.

## Evidence

Screenshot/request-response yang sudah disensor dari password, token, cookie,
dan data pribadi.

## Notes

- Testing used only researcher-owned test accounts and dummy data.
- Testing stopped at minimal safe proof.
