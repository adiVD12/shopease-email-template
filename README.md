# ShopEase Promotional HTML Email

A responsive, 600px-wide ecommerce marketing email built using email-safe HTML and inline CSS.

## Folder structure

```text
outputs/
├── shopease-promotional-email.html
└── README.md
```

## Use

1. Replace every `example.com` URL with production links.
2. Replace the placeholder product images with hosted, HTTPS image assets.
3. Set the unsubscribe and preference URLs to your email service provider's merge tags/links.
4. Send a test through your ESP and check Gmail, Outlook desktop/web, Yahoo Mail, and Apple Mail.

## Placeholder images

| Product | Placeholder URL |
|---|---|
| Linen Tote | `https://placehold.co/320x240/F2E7DC/152238?text=Linen+Tote` |
| Ceramic Mug | `https://placehold.co/320x240/DDE8EE/152238?text=Ceramic+Mug` |
| Mini Speaker | `https://placehold.co/320x240/E6E0F0/152238?text=Mini+Speaker` |

## Responsiveness

The email has a fluid outer table and a `max-width:600px` content table. A small-screen media query changes the three product table cells into full-width stacked blocks, reduces horizontal padding, and scales the headline. Clients that do not support media queries still receive a readable fixed, centred desktop layout.

## Best practices followed

- Table-based presentation layout with `role="presentation"`.
- Inline styling for primary email-client support; a minimal `<style>` block is used only for responsive overrides.
- Bulletproof Outlook CTA fallback using conditional comments.
- Semantic document landmarks where email support allows them, plus descriptive image alt text and labelled social links.
- A hidden preheader, live-text content, HTTPS images, explicit image dimensions, and no JavaScript.
- Email-safe typefaces and conservative CSS properties; no flexbox, grid, forms, video, or unsupported external CSS.
- Complete physical address, contact path, unsubscribe link, and preference-management link.

## Client issues handled

| Issue | Handling |
|---|---|
| Outlook's Word rendering engine | Nested layout tables, `mso` conditional wrappers, and a table-backed CTA fallback. |
| Gmail stripping/altering advanced CSS | Essential layout and typography are inline; media-query enhancements are non-essential. |
| Narrow mobile screens | Fluid wrapper, max-width container, breakpoint stacking, and reduced padding. |
| Image blocking | Product names, prices, calls to action, and alt text remain useful without images. |
| Apple Mail auto-reformatting | `x-apple-disable-message-reformatting` is included. |

## GitHub repository description

Responsive, cross-client ShopEase ecommerce promotional email template built with table-based HTML and inline CSS.

## Resume-ready project highlights

- Built a responsive 600px ecommerce marketing email using table-based HTML and inline CSS for broad client support.
- Created a conversion-focused layout featuring hero messaging, featured products, promotional offer, testimonials, and clear CTA paths.
- Implemented mobile product stacking and adaptive spacing with progressive-enhancement media queries.
- Added Outlook-specific conditional markup and a bulletproof CTA strategy for Microsoft Word rendering compatibility.
- Applied email accessibility and deliverability fundamentals including preheader text, alt text, labelled links, live text, and compliance footer links.

## Interview questions and answers

### Why use tables rather than flexbox or grid in HTML emails?
Many major email clients, notably Outlook desktop, do not reliably support modern web layout systems. Presentation tables provide the most consistent alignment across clients.

### Why is most CSS inline?
Some clients strip or partially support styles in the document head. Inline CSS makes core visual rules survive more reliably; media-query styles are reserved for progressive mobile improvements.

### How does this template work in Outlook desktop?
It uses conservative table markup, fixed-width conditional table wrappers, and MSO conditional markup around the primary button. These techniques avoid several Outlook Word-engine rendering failures.

### What happens if a recipient blocks images?
The email still conveys the offer through live text: product titles, prices, headings, CTA labels, and descriptive alt text do not depend on images.

### How would you productionize this email?
Host compressed HTTPS images on a reliable CDN, replace all placeholder destinations, add ESP merge tags and a real unsubscribe URL, test rendered previews in target clients, and measure opens/clicks through the ESP.
