# Send A Scooter app downloads

The apps' "Update available" button downloads these files:

- `SendAScooter.apk` – customer app (currently 7.18, code 79)
- `SASRider.apk` – Rider app (currently 5.19, code 57)
- `SASVendor.apk` – Vendor (shop) app (currently 1.16, code 17)

To release an update: replace the file here with the new signed APK (same name), wait a few minutes for
GitHub Pages, then raise the version code in the database (`/app/customer` or `/app/rider`) so phones show the notice.
