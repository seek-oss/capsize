---
"@capsizecss/core": patch
---

createFontStack: Escape double quotes in font family names

Font family names containing a double quote, e.g. `"Lucida" Grande`, previously produced an unterminated CSS string such as `"Lucida" Grande"` in the `fontFamily` value and the generated `@font-face` rules. These quotes are now escaped, e.g. `"Lucida\" Grande"`.
