# Tracking Integration

Add Kaunta's privacy-first analytics tracker to your website.

## Prerequisites

- [[Website-Setup#Create-a-Website|Website created]] in Kaunta
- Website ID (UUID) from `kaunta website tracking-code <domain>`

## Quick Start

### 1. Get Tracking Code

```bash
kaunta website tracking-code yourdomain.com
```

### 2. Add to Your Website

Copy the script to your HTML `<head>` section:

```html
<!DOCTYPE html>
<html>
<head>
  <title>My Website</title>

  <!-- Kaunta Analytics -->
  <script src="https://your-kaunta-server.com/k.js"
          data-website-id="550e8400-e29b-41d4-a716-446655440000"
          async defer></script>
</head>
<body>
  <!-- Your content -->
</body>
</html>
```

**That's it!** Analytics start collecting automatically.

## Configuration Options

### Basic Configuration

| Attribute | Default | Description |
|-----------|---------|-------------|
| `data-website-id` | **required** | Your website UUID from Kaunta |
| `data-api-url` | script directory | API endpoint base URL (optional) |
| `src` | **required** | Path to tracking script (k.js) |

### Tracking Behavior

| Attribute | Default | Description |
|-----------|---------|-------------|
| `data-auto-track` | `true` | Auto-track pageviews on load |
| `data-track-outbound` | `true` | Auto-track outbound link clicks |
| `data-respect-dnt` | `true` | Respect Do Not Track setting |
| `data-exclude-hash` | `false` | Remove URL hash (#) from tracked URLs |

### Domain Filtering

| Attribute | Default | Description |
|-----------|---------|-------------|
| `data-domains` | all domains | Comma-separated list of domains to track |

### Development

| Attribute | Default | Description |
|-----------|---------|-------------|
| `data-debug` | `false` | Log tracker activity to console |

## Examples

### Minimal Setup

```html
<script defer
        data-website-id="550e8400-e29b-41d4-a716-446655440000"
        src="https://analytics.example.com/k.js"></script>
```

### Custom API Endpoint

```html
<script defer
        data-website-id="550e8400-e29b-41d4-a716-446655440000"
        data-api-url="https://custom-api.example.com"
        src="https://cdn.example.com/k.js"></script>
```

### Disable Outbound Link Tracking

```html
<script defer
        data-website-id="550e8400-e29b-41d4-a716-446655440000"
        data-track-outbound="false"
        src="/k.js"></script>
```

### Multi-Domain Tracking

Track only specific domains:

```html
<script defer
        data-website-id="550e8400-e29b-41d4-a716-446655440000"
        data-domains="example.com,app.example.com,blog.example.com"
        src="/k.js"></script>
```

### Development Mode (Debug)

```html
<script defer
        data-website-id="550e8400-e29b-41d4-a716-446655440000"
        data-debug="true"
        src="/k.js"></script>
```

Opens browser console to see:
- Pageview tracking
- Event tracking
- API requests
- Errors

**Remove `data-debug="true"` in production!**

### Exclude URL Hashes

For hash-based routing (#/page):

```html
<script defer
        data-website-id="550e8400-e29b-41d4-a716-446655440000"
        data-exclude-hash="true"
        src="/k.js"></script>
```

Tracks `/page` instead of `/page#section`.

## Custom Events

Track user actions beyond pageviews.

### Basic Event

```javascript
kaunta.track('button_click');
```

### Event with Properties

```javascript
kaunta.track('purchase', {
  product: 'Premium Plan',
  amount: 29.99,
  currency: 'USD'
});
```

### Event Examples

**E-commerce:**

```javascript
// Add to cart
kaunta.track('add_to_cart', {
  product_id: '12345',
  product_name: 'Blue Widget',
  price: 19.99,
  quantity: 2
});

// Purchase
kaunta.track('purchase', {
  order_id: 'ORD-2025-001',
  total: 45.97,
  currency: 'USD',
  items: 3
});

// Wishlist
kaunta.track('add_to_wishlist', {
  product_id: '67890',
  product_name: 'Red Gadget'
});
```

**User Engagement:**

```javascript
// Video play
kaunta.track('video_play', {
  video_id: 'intro-2025',
  duration: 180,
  quality: '1080p'
});

// Newsletter signup
kaunta.track('newsletter_signup', {
  location: 'footer',
  list: 'weekly-digest'
});

// Search
kaunta.track('search', {
  query: 'analytics tools',
  results_count: 24,
  filters_applied: true
});

// File download
kaunta.track('file_download', {
  file_name: 'whitepaper.pdf',
  file_size: '2.4MB',
  file_type: 'pdf'
});
```

**Feature Usage:**

```javascript
// CTA clicks
kaunta.track('cta_click', {
  button_text: 'Start Free Trial',
  location: 'hero',
  variant: 'green'
});

// Form submission
kaunta.track('form_submit', {
  form_id: 'contact-form',
  fields_filled: 5,
  success: true,
  response_time_ms: 245
});

// Feature toggle
kaunta.track('feature_toggle', {
  feature: 'dark_mode',
  enabled: true
});

// Share action
kaunta.track('share', {
  platform: 'twitter',
  content_type: 'blog_post',
  content_id: 'post-123'
});
```

**User Journey:**

```javascript
// Landing
kaunta.track('user_journey', {
  step: 'landing',
  source: 'google',
  campaign: 'summer-sale'
});

// Signup started
kaunta.track('user_journey', {
  step: 'signup_started',
  method: 'email'
});

// Signup completed
kaunta.track('user_journey', {
  step: 'signup_completed',
  plan: 'free',
  trial_days: 14
});

// First action
kaunta.track('user_journey', {
  step: 'first_action',
  action: 'created_project'
});
```

**A/B Testing:**

```javascript
const variant = Math.random() < 0.5 ? 'A' : 'B';

// Track variant
kaunta.track('ab_test_view', {
  test_name: 'homepage_hero',
  variant: variant
});

// Track conversion
kaunta.track('ab_test_conversion', {
  test_name: 'homepage_hero',
  variant: variant,
  conversion_type: 'signup'
});
```

### Property Limits

- **Property keys**: Max 50 characters
- **Property values**: Max 500 characters
- **Total properties**: Max 50 per event
- **Property types**: string, number, boolean

## Manual Pageview Tracking

Disable auto-tracking for manual control:

```html
<script defer
        data-website-id="550e8400-e29b-41d4-a716-446655440000"
        data-auto-track="false"
        src="/k.js"></script>
```

Track pageviews manually:

```javascript
// Track current page
kaunta.trackPageview();

// Track specific URL
kaunta.trackPageview({
  url: '/virtual-page',
  referrer: document.referrer
});
```

**Use cases:**
- Hash-based routing
- Complex SPAs
- Virtual pageviews
- Custom navigation logic

## Framework Integration

### React

**App component:**

```jsx
import { useEffect } from 'react';
import { useLocation } from 'react-router-dom';

function App() {
  const location = useLocation();

  useEffect(() => {
    // Track route changes
    if (window.kaunta) {
      window.kaunta.trackPageview();
    }
  }, [location]);

  return <div>...</div>;
}
```

**Tracking events:**

```jsx
function BuyButton() {
  const handleClick = () => {
    window.kaunta?.track('button_click', {
      button: 'buy_now',
      price: 29.99
    });
  };

  return <button onClick={handleClick}>Buy Now</button>;
}
```

### Vue.js

**Router integration:**

```javascript
import { createRouter } from 'vue-router';

const router = createRouter({...});

router.afterEach((to) => {
  if (window.kaunta) {
    window.kaunta.trackPageview();
  }
});
```

**Component events:**

```vue
<template>
  <button @click="trackPurchase">Buy Now</button>
</template>

<script>
export default {
  methods: {
    trackPurchase() {
      window.kaunta?.track('purchase', {
        product: this.productName,
        amount: this.price
      });
    }
  }
}
</script>
```

### Next.js

**_app.js:**

```jsx
import { useRouter } from 'next/router';
import { useEffect } from 'react';

function MyApp({ Component, pageProps }) {
  const router = useRouter();

  useEffect(() => {
    const handleRouteChange = () => {
      window.kaunta?.trackPageview();
    };

    router.events.on('routeChangeComplete', handleRouteChange);
    return () => router.events.off('routeChangeComplete', handleRouteChange);
  }, [router.events]);

  return <Component {...pageProps} />;
}
```

### Svelte

**+layout.svelte:**

```svelte
<script>
  import { page } from '$app/stores';
  import { onMount } from 'svelte';

  $: {
    if (typeof window !== 'undefined' && window.kaunta) {
      window.kaunta.trackPageview();
    }
  }
</script>
```

### Angular

**app.component.ts:**

```typescript
import { Component } from '@angular/core';
import { Router, NavigationEnd } from '@angular/router';

declare global {
  interface Window {
    kaunta: any;
  }
}

@Component({...})
export class AppComponent {
  constructor(private router: Router) {
    this.router.events.subscribe(event => {
      if (event instanceof NavigationEnd) {
        window.kaunta?.trackPageview();
      }
    });
  }
}
```

## Advanced Features

### Scroll Depth Tracking

Automatically tracked! Kaunta monitors:
- Maximum scroll depth (percentage)
- Updates on dynamic content changes
- Sent with each event

No configuration needed.

### Engagement Time

Automatically tracked! Kaunta measures:
- Active time on page (tab visible)
- Pauses when tab loses focus
- Resumes when tab regains focus

No configuration needed.

### Outbound Link Tracking

Automatically tracks external links:

```html
<a href="https://external-site.com">External Link</a>
```

Tracked as event:
- **Event name**: `outbound_link`
- **Property**: `url` = "https://external-site.com"

**Disable:**

```html
<script data-track-outbound="false" ...></script>
```

## Privacy & Compliance

### GDPR Compliant

Kaunta is cookieless and privacy-first:
- ✅ No cookies
- ✅ No localStorage
- ✅ No fingerprinting
- ✅ No personal data collection
- ✅ Respects Do Not Track
- ✅ No consent banner required

### Do Not Track

Automatically respects browser DNT setting:

```javascript
navigator.doNotTrack === '1'    // Tracking disabled
navigator.doNotTrack === 'yes'  // Tracking disabled
```

**Disable DNT respect** (not recommended):

```html
<script data-respect-dnt="false" ...></script>
```

### Data Collected

- **Page URL** (without personal info)
- **Referrer** (previous page)
- **Screen resolution**
- **Language** (browser setting)
- **Country/City** (from IP, via GeoIP)
- **Custom events** (you define)

**Never collected:**
- Cookies
- Personal identifiers
- User agent strings
- Fingerprinting data

## Performance

### Size

- **Minified**: ~2.8 KB
- **Gzipped**: ~1.2 KB

Smaller than Google Analytics (~45 KB).

### Loading Strategy

**Best practice** - use `defer`:

```html
<script defer src="/k.js" data-website-id="..."></script>
```

- Non-blocking page load
- Executes after DOM ready
- Doesn't delay rendering

**Alternative** - `async` (not recommended):

```html
<script async src="/k.js" data-website-id="..."></script>
```

May execute before DOM ready.

### CDN Hosting

For best performance:

1. **Serve from CDN** (Cloudflare, etc.)
2. **Set cache headers**:
   ```
   Cache-Control: public, max-age=31536000, immutable
   ```

3. **Use Subresource Integrity** (SRI):
   ```html
   <script src="https://cdn.example.com/k.js"
           integrity="sha384-YOUR-HASH-HERE"
           crossorigin="anonymous"
           data-website-id="..."></script>
   ```

## Troubleshooting

### Script not loading

**Check browser console:**

```javascript
console.log(window.kaunta);
```

If `undefined`:
- Verify script URL is correct
- Check server is running
- Check CORS headers
- Check ad blockers

### Events not tracking

**Enable debug mode:**

```html
<script data-debug="true" ...></script>
```

Check console for:
- Event submissions
- API responses
- Error messages

**Common issues:**
- Missing `data-website-id`
- Wrong website ID
- Domain not in allowed list
- DNT enabled

### CORS errors

Add your domain to website:

```bash
kaunta website add-domain yourdomain.com origin.domain.com
```

Or check allowed domains:

```bash
kaunta website list-domains yourdomain.com
```

### Ad blockers

Kaunta may be blocked by:
- uBlock Origin
- AdBlock Plus
- Brave browser
- Privacy Badger

**Solutions:**
1. Host on first-party domain
2. Rename `k.js` to something neutral
3. Proxy through your backend
4. Ask users to whitelist

### Duplicate pageviews

**Check for:**
- Multiple script tags
- SPA tracking + auto-track enabled
- Multiple `trackPageview()` calls

**Fix:**

```html
<!-- Disable auto-track for SPAs -->
<script data-auto-track="false" ...></script>
```

## Testing

### Browser Console

```javascript
// Check if loaded
console.log(window.kaunta);

// Track test event
window.kaunta.track('test_event', { source: 'console' });

// Track test pageview
window.kaunta.trackPageview();
```

### Network Tab

1. Open DevTools (F12)
2. Go to Network tab
3. Filter by "send"
4. Trigger events
5. Inspect `POST /api/send` requests

### Debug Mode

```html
<script data-debug="true" ...></script>
```

Console output:

```
[Kaunta] Pageview tracked: /page
[Kaunta] Event tracked: button_click {"location":"header"}
[Kaunta] API request: POST /api/send
[Kaunta] Response: 202 Accepted
```

## Related Topics

- [[Website-Setup]] - Register websites for tracking
- [[User-Management]] - Access dashboard
- [[Configuration]] - Server configuration

## Next Steps

1. View analytics in dashboard: `http://your-server:3000/dashboard`
2. Track custom events for deeper insights
3. Set up [[SSL-Configuration|HTTPS]] for production
4. Configure [[Monitoring|monitoring]] and alerts
