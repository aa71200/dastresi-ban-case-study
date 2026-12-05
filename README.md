# Dastresi-Ban

[![Portfolio checks](https://github.com/aa71200/dastresi-ban-case-study/actions/workflows/checks.yml/badge.svg)](https://github.com/aa71200/dastresi-ban-case-study/actions/workflows/checks.yml)

A 30-day workshop pass starts with a qualifying WooCommerce order. Dastresi-Ban, a commercial WordPress plugin by Amirhossein · CodexaWP, checks that purchase before serving the lesson and expires access at the configured time.

[Product listing on RTL Theme](https://www.rtl-theme.com/dastresiban-wordpress-plugin/) · [English case study (PDF)](docs/Dastresi-Ban-WooCommerce-Case-Study.pdf)

## Two buyers, one lesson

In the local demo, an active buyer opens the lesson with HTTP 200. The expired buyer gets the configured access message with HTTP 403. The store uses sample orders and English portfolio labels.

![Active and expired buyers opening the same WordPress lesson](docs/protected-lesson.png)

The customer card shows the purchase date, expiry and time remaining. The visual editor lets admins preview appearance changes.

![WooCommerce access status for an active buyer and an expired buyer](docs/customer-access-status.png)

## Switching template storage

The migration keeps the original data and switches storage only after validation. The [migration verification](examples/template-storage-upgrade/README.md) interrupts the upgrade and checks that retry preserves template IDs, the default template and history.

## Where to inspect the code

| Sample | Scope |
| --- | --- |
| [Purchase access](examples/purchase-access/README.md) | Looks up purchases and checks eligibility. Synthetic WooCommerce orders cover four access states and inherited variation duration. The product has additional page, shortcode and Elementor enforcement. |
| [Access Status Card Builder](examples/access-status-builder) | Shows inheritance from larger screens and orientation-specific overrides. |
| [Classic and Atomic Elementor controls](examples/elementor-access-controls) | Both editors share access-rule fields. Atomic stores typed properties. |

[WordPress and WooCommerce integration checks](https://github.com/aa71200/dastresi-ban-case-study/actions/workflows/checks.yml)

## Published materials and licensing

The migration sample carries its own [GPL license](examples/template-storage-upgrade/LICENSE). The purchase-access [source note](examples/purchase-access/README.md#source) lists the selected classes. Those excerpts have no separate redistribution license. The builder and Elementor samples share selected source and synthetic fixtures. The PDF and screenshots are CodexaWP portfolio materials.
