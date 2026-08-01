---
title: Privacy Policy — Spectra
---

# Privacy Policy

**Effective date:** 1 August 2026
**App:** Spectra (virtual glasses try-on)
**Contact:** ilya.benikov@gmail.com

This policy explains what Spectra collects, why, and what you can do about it. It describes the app's actual behaviour, not a generic template.

## Short version

- We collect the minimum needed to run the service: an Apple sign-in identifier, your email if Apple shares it, the photos of glasses you upload, and a record of your purchases.
- Photos you upload are sent to **Tripo3D**, a third-party service that builds the 3D model.
- The AR try-on runs entirely on your device. **Camera frames never leave your phone.**
- There is no advertising, no third-party analytics, and no tracking across apps or websites.
- You can delete your account and all associated data from inside the app at any time.

## What we collect

### Account data

When you sign in with Apple we receive a **stable pseudonymous identifier** for your Apple ID, and your **email address** if you choose to share it. Apple only sends the email on your first sign-in. We store both, along with the date the account was created and your generation balance.

We use this to identify your account, keep your library available across your devices, and support you if you write to us.

### Photos you upload

When you ask for a 3D model, the photo of the glasses is uploaded to our server, normalised (orientation and size), and **sent to Tripo3D** for 3D reconstruction. Once the model is built we **delete the full-size photo** and keep only a small thumbnail of it, shown on the card in your library, alongside the 3D model itself. A repeat upload of the same photo is recognised by a checksum we store in the database, so it does not cost you another generation.

Do not upload photos of people or anything you would not want processed by a third party. The app is meant for photos of eyewear.

### Purchases

Generations are sold as in-app purchases. **Apple processes the payment; we never see your card or billing details.** Our server receives the transaction identifier from your device, verifies it directly with Apple, and stores the transaction identifier, the product purchased, and the number of generations added. If Apple tells us a purchase was refunded, we deduct the corresponding generations.

### Server logs

Our server keeps operational logs (such as request timing, errors, and account identifiers tied to a request) to run the service and diagnose failures. These are not used for profiling or advertising.

## What we do not do

- We do **not** show ads.
- We do **not** use third-party analytics, attribution, or advertising SDKs.
- We do **not** track you across other apps or websites, and we do not use the Advertising Identifier.
- We do **not** sell or rent your personal data.

## What stays on your device

- **Camera and AR:** face tracking and the try-on happen locally. Camera frames are never uploaded.
- **Try-on snapshots:** when you press the shutter, the photo is saved to your photo library. It stays on your device — we never receive it. The app requests add-only access to your photo library for this.
- **Session token, downloaded 3D models, cached photos, and the onboarding flag** are stored on your device. Deleting the app removes them.

## Who else processes your data

| Who | What for | What they get |
|---|---|---|
| **Apple** | Sign in with Apple, in-app purchases | Your Apple ID sign-in, payment details (we never see them) |
| **Tripo3D** | Building the 3D model from your photo | The uploaded photo of the glasses |
| **Our hosting and storage providers** | Running the server and storing files | Data at rest and in transit on our behalf |

## How long we keep things

- **Successful generations** (the 3D model, a texture-free copy of its geometry used for recalibration, and a small thumbnail of your photo) are kept while your account exists — that is your library, and it is what lets your models appear on a new device.
- **The full-size photo you uploaded is deleted from our servers as soon as the model is built.** Only the thumbnail stays, for the card in your library. Repeat uploads are recognised by a checksum stored in our database, not by keeping the photo.
- **Failed generation jobs** and their files are deleted automatically after **30 days**.
- **Account data** (identifier, email, balance, purchase records) is kept while your account exists.
- **When you delete your account**, the account, all generation jobs, and all stored files are deleted from our systems, and your session tokens stop working immediately.

## Your choices and rights

- **Delete your account and data:** in the app, open Account → Delete account. This is immediate and cannot be undone.
- **Sign out** at any time from the same screen.
- Depending on where you live (for example, in the EEA/UK under the GDPR, or in California under the CCPA/CPRA), you may have rights to access, correct, export, or restrict the processing of your personal data, and to object to it. Write to **ilya.benikov@gmail.com** and we will respond.
- Where the GDPR applies, we process your data to perform our contract with you (providing the service) and on the basis of our legitimate interest in keeping the service secure and working.

## Children

Spectra is not directed at children under 13, and we do not knowingly collect their personal data. If you believe a child has provided us data, contact us and we will delete it.

## International transfers

Our service providers may process data in countries other than yours, including outside the EEA. Where required, transfers rely on appropriate safeguards such as the European Commission's standard contractual clauses.

## Security

Traffic between the app and our server uses HTTPS. Sessions are authenticated with a signed token stored in the device Keychain. No system is perfectly secure, but we limit what we collect to reduce what could be exposed.

## Changes

If this policy changes materially, we will update the effective date above and, where appropriate, notify you in the app.

## Contact

**ilya.benikov@gmail.com**
