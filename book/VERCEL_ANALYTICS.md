# Vercel Web Analytics Configuration

This documentation site has Vercel Web Analytics integrated through a custom mdBook template.

## Implementation

The analytics script is injected via the custom template file: `theme/head.hbs`

This file is automatically included in the `<head>` section of all generated HTML pages by mdBook.

## How It Works

1. The `theme/head.hbs` file contains two scripts:
   - An initialization script that creates the analytics queue function
   - A deferred loader that fetches the actual analytics tracking script from Vercel

2. When deployed to Vercel:
   - Vercel automatically recognizes the `/_vercel/insights/script.js` endpoint
   - Analytics tracking begins automatically
   - No additional configuration is needed in the Vercel dashboard (beyond enabling Web Analytics)

## Verification

To verify the analytics script is included after building:

```bash
cd book
mdbook build
grep -r "vercel" book/ | head -5
```

You should see the Vercel Analytics scripts in all generated HTML files.

## Maintenance

- The `theme/head.hbs` file is the only custom template file
- All other theme files use mdBook's defaults
- If you need to update the analytics implementation, modify `theme/head.hbs`
- After any changes, rebuild the book with `mdbook build` to verify

## Resources

- [Vercel Web Analytics Documentation](https://vercel.com/docs/analytics)
- [mdBook Theme Documentation](https://rust-lang.github.io/mdBook/format/theme/index.html)
