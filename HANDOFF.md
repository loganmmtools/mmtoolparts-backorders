# Implementation handoff for Datta

## Goal

Build the approved Learn More About Backorders page on mmtoolparts.com, preserving the content, hierarchy, navy/yellow branding, icon choices, and responsive behavior of `index.html`.

The standalone preview includes a simulated site header/footer. Integrate the page content into the real Magento theme and avoid displaying two site headers or footers. Use the approved mockup as the visual reference, not as a drop-in complete Magento document.

## Integration notes

- Production page URL is still to be selected. Do not assume `/backorders` is already deployed.
- Header shopping link is `https://www.mmtoolparts.com/tool-parts`, labeled **Shop Tool Parts**.
- Breadcrumb is **Home > Backorders**.
- The top navy strip intentionally contains no text.
- Replace the standalone document wrapper with the theme's page layout. Scope CSS to the backorders page; the prototype currently styles global elements and uses global IDs/selectors.
- Move embedded styles and JavaScript into the appropriate theme/CMS assets if needed. Keep tab, anchor, contact-dialog, focus-management, and Escape-key behavior intact.
- Embedded logo data can be replaced with managed Magento media assets while preserving image proportions and sizes.
- Inline Lucide SVGs are embedded in the HTML, along with attribution/license notices. Preserve those notices when relocating assets. Confirm the chosen Magento rendering path permits SVG definitions and `<use>` references.
- This prototype has no order lookup, customer-specific data, order actions, or tracking integration. Do not add inactive tracking links or imply order lookup exists.
- Customer support links use 801-485-8200 and support@mmtoolparts.com. Check contact details and displayed support hours against the store's current configuration before release.

## Final approved visual details

- At-a-glance status: Lucide **Blocks** in the yellow tile.
- At-a-glance rows: Factory, User Star, Clock.
- Production explanation cards: List End, Factory, Package.
- Supply queue: User Star, Package, Arrow Right, Factory.
- Typical wait range is an H3, visually smaller than the H2 above it.
- Timing eyebrow: **A note on timing**.
- Five-month policy: **Rotate CW Fading Clock**, with a smaller **Calendar X 2** beside the indented cancellation note.
- Comparison heading: **Backordered vs. Discontinued?**
- The key question is anchored in a pale-yellow tip box with **Package Question Mark**.
- Next-step heading subtext: **Choosing to wait or cancel.**

## Copy and business-rule checks before production

The page preserves all core topics from Logan's original outline. Review the internal copy-review dialog in the prototype for the rationale behind qualified claims.

1. **Five-month policy:** Logan confirmed the clock starts at the original order date. The current copy says more than five months after that date. Confirm whether cancellation/refund covers the whole order or only affected lines on mixed orders, and align operations accordingly.
2. **Supplier practices:** Demand-based production, rotating schedules, limited production runs, and allocation rules can vary by manufacturer. The page avoids guaranteeing production or future availability.
3. **Timing:** A few weeks to a few months is an observed typical range, not a promised ship date. Validate the range against business records before production release.
4. **Discontinuation:** Preserve the distinction between expected replenishment and stopped production, and the explanation that an item can become discontinued while on backorder.
5. **Operational notices:** The help page and five-month policy do not replace order-specific delay notices or applicable cancellation/refund processes. The review modal contains a link to the FTC's shipping-delay guidance for business review.

These are implementation/review notes, not additional customer-facing sections.

## Review-only elements

The floating **Page concept · copy for review** toolbar and **Copy review notes** dialog are intentionally included in the shared mockup. Remove both and their associated styles/scripts from the production page. Keep the customer support dialog.

## Acceptance checks

- Compare desktop and narrow mobile layouts against the live review page.
- Confirm heading hierarchy, icon sizing/colors, and the smaller wait-range H3.
- Check both situation tabs with pointer and keyboard controls.
- Check anchor targets are visible beneath sticky navigation.
- Check support dialog focus, keyboard trap, Escape, dismissal, phone/email destinations, and focus restoration.
- Confirm images/icons render and content does not overflow at narrow widths.
- Verify customer-facing production pages contain no internal review toolbar/dialog.
- Confirm all policy wording and contact details with Logan.

## After the Magento page is live

Send Logan the final production URL. The initial backorder and reminder SendGrid templates will then receive the **Learn more about backorders** link. The public ChatGPT Site is the review link and should not be substituted for the store's production destination in customer emails.
