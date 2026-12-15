# SideStoreKKB

SideStoreKKB is a community app store for umbrelOS.

## Apps

- **Calibre Web Automated** — a self-hosted ebook library.
- **CUPS Web** — manage printers and print documents from a web browser.
- **Shelfmark** — search and request books and audiobooks.

## Add this app store to umbrelOS

In the umbrelOS app store, choose **Community App Stores**, add this repository's
GitHub URL, and install the apps you want.

CUPS Web uses host networking so it can discover LAN printers and advertise
AirPrint. It also runs with elevated container privileges to support USB printers
across hardware platforms. Its web interface is available on port `1180`; CUPS
uses port `631`. Change the initial web login (`admin` / `admin`) in the UI and
the CUPS administrator credentials (`print` / `print`) in the app's Compose
configuration before exposing the service.
