# Card Sync

Card Sync is a Windows desktop application that reads visiting cards from scans or photos, turns them into contact details, and compares them with your contacts in Zoho Bigin CRM. Cards are read on your own PC.

## 📌 Project Information

| Item | Details |
|---|---|
| Version | 0.1.0 |
| Platform | Windows (64-bit) |
| Installer | `CardSync-Setup.exe` (about 107 MB) |

## ✨ What It Does

- Imports cards from PDF, JPG and PNG files, including pages that hold several cards.
- Extracts name, job title, company, mobile, phone, email, website, address, city, state, PIN code and GSTIN.
- Reads English text, with support for Hindi (Devanagari).
- Flags uncertain values for you to check.
- Suggests which cards are the front and back of the same card.
- Compares cards with Zoho Bigin contacts and saves only the changes you approve.
- Exports the comparison as an Excel report.
- Makes encrypted backups.

## ⚙️ How It Works

1. **Set up and unlock.** Create an app password (at least 10 characters) and keep the recovery code safe. It is shown once.
2. **Add cards.** Card Sync checks that each file is a real PDF or image, then reads it in an isolated process with no internet access.
3. **Split and read.** It finds each card on the page, turns it upright if needed, and reads the text with on-device OCR.
4. **Review.** Each card is marked *Looks right*, *Please check* or *Checked by you*. You can correct fields, fix how a page was split, and pair fronts with backs.
5. **Compare.** After connecting Bigin, each card is shown as *Matched*, *Possible match* or *Not in Bigin*, with missing and conflicting fields.
6. **Approve and save.** The app starts in **Practice mode**, where nothing can be saved to Bigin. Once you allow saving, it can add or update records that you approve. It cannot delete them.
7. **History.** Review past updates on the History screen.

## 🔒 Privacy and Security

- Stored data and card pictures are encrypted.
- The app locks after 10 minutes of inactivity by default.
- Card pictures and the text read from them are deleted after 30 days by default. Extracted contact fields are kept.
- Backups leave out card pictures and the Bigin connection.
- The Bigin connection supports only Zoho's **India data centre**. Card Sync never asks for your Zoho password.

## 🚀 Installation

1. Download `CardSync-Setup.exe`.
2. Run it and allow administrator permission.
3. Follow the installation instructions.
4. Launch Card Sync and set your password.

## 💻 Requirements

- 64-bit Windows.
- Administrator permission for installation.
- Sufficient disk space.
- Internet access only for Zoho Bigin features.
- A Zoho Bigin account, if you want to compare or sync contacts.

## 📂 Repository Structure

    CardSync/
    ├── README.md
    ├── CardSync-Setup.exe
    └── LICENSE

## 🔖 Version History

**0.1.0**: Initial installer release.

## ⚠️ Note

This repository contains the application installer. Source code and detailed technical documentation are not provided separately.

## 📜 License

All rights reserved. No open-source license has been applied.
