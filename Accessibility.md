Here will go info on properly using aria attributes, alt descriptions for images, and semantics for document structure.

## Accessibility Basics

Always give alt descriptions to images.

`<img src="/images/logo.svg" alt="Logo for your company">`

Basic layout elements and their proper roles:
1. `<header role="banner">`
1. `<main role="main">`
1. `<nav role="navigation">`
1. `<aside role="complementary">`
1. `<form role="form">`
1. `<footer role="contentinfo">`
2. `<section role="region">`
2. 1. Only if the section has an aria-label or aria-labelledby
