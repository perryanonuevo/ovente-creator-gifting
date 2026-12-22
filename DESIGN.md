# OVENTE Creator Gifting: Claim Page Design

Design reference for the private page where a creator picks one free gift and enters a US shipping address.

| | |
|---|---|
| **Status** | Design preview. Gift picker works; form is not connected |
| **Last updated** | December 23, 2026 |
| **Live preview** | https://perryanonuevo.github.io/ovente-creator-gifting/ |
| **Code** | https://github.com/perryanonuevo/ovente-creator-gifting |
| **Design canvas** | https://claude.ai/artifact/1P9ctjJVaLb2cpCfFBL2yK (private until shared) |
| **Planned home** | Hidden page inside the OVENTE Shopify site |

The live preview is the source of truth. See [Canvas differences](#canvas-differences).

## Page flow

1. The creator opens their link and is greeted by name.
2. **Step 1 · Choose your gift:** they pick 1 of 7 gifts.
3. The product card confirms the pick.
4. **Step 2 · Shipping details:** they enter a US address and accept the terms.
5. They press **Send me my gift**. This does nothing yet.

## Brand styles

### Colors

| Name | Value | Used for |
|---|---|---|
| Ovente Red | `#A62A2B` | Main button, step labels, red rule, selected gift, links, "Free" |
| Red, button hover | `#8F2324` | Main button on hover |
| Red, link hover | `#7F1F20` | Links on hover |
| Deep Black | `#181A18` | Headings, main text, logo |
| Off-White | `#F5F5F7` | Page background, product card, locked fields |
| Pure White | `#FFFFFF` | Card, fields |
| Gallery background | `#FAFAFB` | Gift picker panel, prefilled fields |
| Secondary text | `#555755` | Intro, notes, counter |
| Placeholder text | `#767876` | Example text in fields |
| Field border | `#C7C7CC` | Editable fields, strip arrows |
| Light border | `#DCDCDF` | Prefilled and locked fields, thumbnails, "1 per creator" pill |

### Typography

**Avenir Next**, falling back to Avenir, Montserrat, Helvetica Neue, then Arial. Avenir Next only shows on devices that have it, such as Macs and iPhones. Others see Montserrat. To show Avenir Next everywhere, a web font license is needed.

| Text | Desktop | Tablet and phone | Weight |
|---|---|---|---|
| Headline | 36px | 28px | 700 |
| Section heading | 18px | 17px | 700 |
| Gift name | 17px | 15px | 700 |
| Intro | 16px | 15px | 400 |
| Button | 16px | 16px | 700 |
| Field text | 15px | 16px | 400 |
| Field label | 13px | 13px | 600 |
| Step label (uppercase, 0.14em spacing) | 13px | 12px | 600 |

Field text stays at 16px on phones so iPhones don't zoom in when a field is tapped.

### Shape

| Element | Value |
|---|---|
| Outer card | Max width 1200px, 28px corners, soft shadow (desktop only) |
| Main gift image | 4:5, 20px corners (18px on tablet and phone) |
| Thumbnails | 88px square, 14px corners (72px and 12px on tablet and phone) |
| Fields | 44px tall, 12px corners (48px tall on tablet and phone) |
| Main button | 54px tall, fully rounded, full width |
| Red rule | 56 × 3px (48 × 3px on tablet and phone) |
| Logo | 260px wide (150px in the top bar on tablet and phone) |

## Responsive layout

| Screen width | Layout |
|---|---|
| 1200px and wider | Side by side: gift picker 53%, form 47% |
| 1024–1199px | Side by side with tighter padding: gift picker 49%, form 51% |
| 481–1023px | Stacked, centered, content up to 600px wide |
| 480px and narrower | Stacked, full width. "Free" and "1 per creator" move below the gift name |

When stacked:
- The logo moves to a bar at the top.
- The thumbnail strip swipes, and its arrows are hidden.
- Fields go one per row, except State and ZIP code, which share a row.
- Country moves to the end of the address.
- The main image is limited by screen height, so it fits on a phone held sideways.

## Gift picker

### Gifts, in order

| # | Gift | SKU |
|---|---|---|
| 01 | 2L Electric Deep Fryer | FDM2201BR |
| 02 | Panini Press Grill | GP0401B |
| 03 | 1.8L Glass Electric Kettle | KG71S |
| 04 | Temperature Control Glass Kettle | KG6610S |
| 05 | 12-Cup Drip Coffee Maker | CM412B |
| 06 | 3-Station Slow Cooker & Buffet Server | SLO315CBR |
| 07 | 3.7 Qt Oval Slow Cooker | SLO35ACO |

Gift 01 is selected when the page opens.

### Behavior

- **Choosing a gift** updates the main image, counter, red outline, product card and hidden `gift_sku` field.
- **Main image arrows** move one gift at a time and loop from 07 back to 01.
- **Strip arrows** (desktop) scroll the thumbnails without changing the pick. They grey out at each end.
- **Swiping** the main image on a touchscreen changes the gift.
- **Left and right arrow keys** change the gift when a thumbnail is focused.

### Images

| Type | Size | File name |
|---|---|---|
| Main | 1200px wide, 4:5 | `assets/gifts/<SKU>-main.jpg` |
| Thumbnail | 240 × 240px, cropped tight on the product with no title or logo | `assets/gifts/<SKU>-thumb.jpg` |

### Changing the gifts

1. Add the two images, named as above.
2. Edit the `GIFTS` list in `index.html` (name and SKU).
3. If the number of gifts changes, update "of 7" and "7 options, pick 1".
4. If the first gift changes, update the starting image, name and SKU in the HTML, including `gift_sku`.

## Shipping form

**Not connected.** Nothing is checked, sent or saved.

| Field | Name in code | Notes |
|---|---|---|
| Selected gift | `gift_sku` | Hidden, always holds the current pick |
| Full name | `full_name` | Prefilled |
| Email | `email` | Prefilled |
| Phone | `phone` | |
| Street address | `address1` | |
| Apt | `address2` | Optional |
| City | `city` | |
| State | `state` | The list of states still needs to be added |
| ZIP code | `zip` | |
| Terms | `terms` | Checkbox |
| Country | none | Locked to United States, display only |

### For IT to build

- [ ] Send the form to the order system or dashboard
- [ ] Required fields, error messages and US address checks
- [ ] The list of US states
- [ ] A unique, single-use link per creator that fills in their name and email
- [ ] The one-gift-per-creator limit, enforced on the server
- [ ] Out-of-stock handling for each gift
- [ ] Emails: creator confirmation, team order alert, tracking number

## Accessibility

- Gift thumbnails and arrows are real buttons with spoken labels, and the selected gift is announced as pressed.
- Every field has a label.
- Keyboard focus shows a red outline.
- Fades and smooth scrolling turn off for people who have reduced motion set on their device.

## Still to do

**Content needed**
- [ ] Support email, currently `[SUPPORT EMAIL]`
- [ ] Creator gifting terms, currently a link that goes nowhere
- [ ] Real creator names, currently the sample "Jordan Lee"
- [ ] Approval of the "Creator program · Batch 01" label

**Screens not designed in this style yet**
- [ ] Thank-you screen
- [ ] Invalid link, already claimed, and out of stock
- [ ] Form error messages
- [ ] Team dashboard

**Before launch**
- [ ] Test on a real iPhone and Android phone (so far tested in Chrome at simulated sizes)

## Canvas differences

The design canvas is slightly behind the live preview. It doesn't have:
- The arrows on the main image
- The tablet and small-laptop layouts
- The updated phone product card, with "Free" and "1 per creator" below the name
