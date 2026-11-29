# Contributing Guide

## Branch Convention

Format: `<type>/<short-description>`

| Type | Kegunaan | Contoh |
| --- | --- | --- |
| `feature/` | Fitur baru | `feature/123-user-login` |
| `fix/` | Perbaikan bug | `fix/cart-total` |
| `hotfix/` | Perbaikan darurat | `hotfix/payment-down` |
| `refactor/` | Perapian kode | `refactor/order-service` |
| `docs/` | Dokumentasi | `docs/api-reference` |
| `test/` | Pengujian | `test/checkout-flow` |
| `chore/` | Maintenance | `chore/update-deps` |

Aturan: gunakan huruf kecil dan hyphen, sertakan nomor tiket bila ada, maksimal 50 karakter, dan selalu buat branch dari `main` terbaru.

## Commit Convention

Format: `<type>(<scope>): <subject>`

Type yang digunakan: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, dan `revert`.

Contoh:

```text
feat(auth): add JWT refresh token
fix(cart): correct total when discount applied
docs(readme): update installation steps
```

Aturan: subject memakai huruf kecil, bersifat imperatif, tanpa titik akhir, maksimal 50 karakter. Gunakan satu baris kosong sebelum body dan tulis `Closes #123` jika terkait issue.

## Pull Request

- Judul PR mengikuti format commit message.
- Ukuran PR diusahakan kurang dari 400 baris.
- Wajib mendapat minimal satu approval dan lulus CI.
- Gunakan Squash and merge.

## Code Review

- `blocking:` wajib diperbaiki sebelum merge.
- `nit:` saran kecil dan opsional.
- `question:` meminta klarifikasi.
- `praise:` apresiasi terhadap solusi yang baik.

## Workflow

1. Jalankan `git checkout main && git pull`.
2. Buat branch sesuai konvensi.
3. Kerjakan perubahan dalam commit kecil dan fokus.
4. Push branch lalu buat Pull Request.
5. Tanggapi review dan pastikan CI lulus.
6. Lakukan squash merge dan hapus branch yang selesai.

## Yang Dilarang

- Push langsung ke `main`.
- Commit message tidak jelas seperti `wip`, `test`, atau `asdf`.
- Commit `.env`, `node_modules`, credentials, atau data rahasia.
- Rebase atau force push branch yang digunakan anggota lain tanpa kesepakatan.
