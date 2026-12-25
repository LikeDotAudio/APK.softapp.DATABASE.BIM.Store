# DATABASE.BIM.Store manual

## Purpose

The BIM Store shows the shared BIM (Building Information Model) device library as a web shop. You can browse, find, download and correct device parts. It shows no prices.

## Before you start

- You need the BIM library server, `DATABASE.server.BIM`.
- You need a web browser.
- To save or delete a part, you need the bench credential.

## Install and start

1. Open **Design**, then **Hardware & Devices**, then **BIM Store** in the APK.audio operating system.
2. To use a server that you start by hand, open the page with `?api=http://127.0.0.1:8150/api/bim`.
3. The page remembers that address. To forget it, open the page with `?api=`.

## Operate

1. Type a model, a maker or a connector in the search box. Press Enter.
2. Alternatively, open **Departments**, **Catalogue** or **Makers**.
3. In the catalogue, set the check boxes on the left.
4. Click a chip to remove one filter. Click **Clear all** to remove all filters.
5. Choose the sort order, and the grid or list view.
6. Click a card to open the part page.
7. Click **Save Model** to get the `.ifc` file and the `.json` file together.
8. Click **Edit in Device Editor** to change ports and panels.

To edit the data of a part:

1. Click **Edit JSON**.
2. Correct the text.
3. Click **Save to library**.

WARNING: **Delete part** removes the part from the shared library. Each tool that reads the library loses the part.

1. Click **Delete part** only if you are sure.
2. Confirm the question.

## Screen

The catalogue view has the filters on the left and the cards on the right. A card without a photo shows the front panel drawn in millimetres. The pill at the top gives the number of parts.

![Catalogue filtered to Test and Measurement parts with ports](../📸Shots/catalogue.png)

The part page shows the panel, the data, the download buttons, the maker and the port list.

![Part page of a network analyzer](../📸Shots/part-page.png)

If a part is on the bench, the page lists the live devices. Click **Open its panel** inside the operating system.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The pill says **offline** | The server does not answer. | Start `DATABASE.server.BIM`, or set `?api=`. |
| "needs the bench credential" | The gateway refuses writes. | Sign in when the browser asks. |
| "would not save it" | The part data is not valid. | Read the reason and correct the field. |
| "too big" | The part is larger than 4 MB. | Make the part smaller. |
| A maker photo does not show | The maker site refuses off-site loads. | No action. The page shows the drawn panel. |

## Limits

- **Show all** in a filter gives at most 400 makers and 60 values of the other filters.
- The library server holds the data. The page holds no device list.
- The page shows no prices.
