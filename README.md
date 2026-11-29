# ebay-images

Auto-updating images for Wetherby Watches eBay listings, served by GitHub Pages at
https://wetherbywatches.github.io/ebay-images/

| File | Shown in the listing |
|---|---|
| `thumb-1.jpg` … `thumb-6.jpg` | header strip – newest six listings |
| `feedback.png` | eBay feedback panel |
| `card-1.jpg` … `card-6.jpg` | featured listings – newest six, photo, title, price |
| `thumb-1.html` … `thumb-6.html`, `card-1.html` … `card-6.html` | link targets: each forwards to the eBay item currently shown in that picture |

File names never change, so listings that point at them always show the latest version.
Each picture in a listing links to its matching `.html` page here (a fixed address); the daily job rewrites
that page to forward (meta refresh + a fallback link) to the eBay item now in that slot, so tapping a watch
opens that exact listing. An empty slot forwards to all live listings.
`job/` holds the two scripts that redraw them from the public eBay feedback page and eBay shop
(no passwords or keys). `.github/workflows/refresh.yml` runs them every morning and commits the new images and redirect pages.
