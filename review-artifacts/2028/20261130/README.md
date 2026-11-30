# Reading-action layout review

Screenshots rendered headlessly from source commit 031f9ea954baff64e8cdf3ab49d6e73100729a96 for PR #2028. The messages are synthetic, with example.org addresses; no real mailbox, sign-in, sending or receiving was used.

| Layout | Light | Dark |
|---|---|---|
| Short subject, 1600 pt: actions share its row | ![Light](short-light.png) | ![Dark](short-dark.png) |
| Long subject, 960 pt: actions wrap below it | ![Light](narrow-long-light.png) | ![Dark](narrow-long-dark.png) |
| Subject over 512 bytes, 1600 pt: actions below it | ![Light](over-512-light.png) | ![Dark](over-512-dark.png) |

Captured with the repository's ui_shot example, 100% scale, 800 pt height. All six images were visually inspected. At the narrow width React and Delete share the next action row and remain visible.

The 512-byte threshold deliberately selects the wrapped layout without measuring an arbitrarily long subject as a single line. It does not truncate the subject.

Each PNG is an original screenshot of MailCraft's own UI, rendered from synthetic content by Kad26. Licence: MIT OR Apache-2.0. See the root ATTRIBUTION.md.
