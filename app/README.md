# Send A Scooter app downloads

The apps' "Update available" button downloads these files:

- `SendAScooter.apk` – customer app (currently 7.14, code 75)
- `SASRider.apk` – Rider app (currently 5.17, code 55)
- `SASVendor.apk` – Vendor (shop) app (currently 1.15, code 16)

To release an update: replace the file here with the new signed APK (same name), wait a few minutes for
GitHub Pages, then raise the version code in the database (`/app/customer` or `/app/rider`) so phones show the notice.
