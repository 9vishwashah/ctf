# Mr. Robot Theme - Integration Guide

## 🎯 Quick Start

Your Mr. Robot themed navbar CSS is ready! Here's how to integrate it into your CTFd instance.

## 📁 File Created

- **`mr-robot-navbar.css`** - Complete navbar styling with red & black theme

## 🎨 Theme Features

### Color Scheme
- **Primary**: Pure black (#000000) with red accents (#ff0000)
- **Typography**: Terminal-style monospace fonts (Roboto Mono, Share Tech Mono)
- **Effects**: Glitch animations, red glow, scanline overlay

### Visual Elements
✅ Terminal-like monospace fonts  
✅ Red glowing text effects  
✅ Glitch animation on brand hover  
✅ Scanline scanning effect  
✅ Smooth hover transitions  
✅ Red border bottom accent  
✅ Dropdown menus with red borders  
✅ Animated buttons with fill effect  
✅ Mobile-responsive design  

## 🔧 Integration Steps

### Option 1: Direct Docker Volume Mount

If you're mounting a theme directory:

```bash
# Copy the CSS to your CTFd theme directory
# Example structure: ctf/.data/CTFd/themes/your-theme/static/css/

# 1. Find your theme name
docker exec ctfd-ctfd-1 ls /opt/CTFd/CTFd/themes/

# 2. Copy the CSS file into the theme
docker cp mr-robot-navbar.css ctfd-ctfd-1:/opt/CTFd/CTFd/themes/YOUR_THEME_NAME/static/css/
```

### Option 2: Add to Existing Theme Files

If you have theme files in your local directory, add this CSS link to your `base.html`:

```html
<head>
  <!-- Existing meta tags and styles -->
  
  <!-- Mr. Robot Theme -->
  <link rel="stylesheet" href="{{ url_for('views.themes', path='css/mr-robot-navbar.css') }}">
  
  <!-- Or use absolute path if needed -->
  <link rel="stylesheet" href="/themes/YOUR_THEME/static/css/mr-robot-navbar.css">
</head>
```

### Option 3: Use with Existing Spline Theme

Based on your previous work, add to your Spline theme directory:

```bash
# Assuming you have a custom theme structure
# Copy to: ctf/.data/CTFd/themes/spline/static/css/mr-robot-navbar.css

# Then update base.html to include:
<link rel="stylesheet" href="{{ url_for('views.themes', path='css/spline-custom.css') }}">
<link rel="stylesheet" href="{{ url_for('views.themes', path='css/mr-robot-navbar.css') }}">
```

## 🎭 Optional Customizations

### Add Data Attribute for Glitch Effect

To enable glitch effect on navbar brand, add `data-text` attribute:

```html
<a class="navbar-brand" href="/" data-text="YOUR_CTF_NAME">YOUR_CTF_NAME</a>
```

### Add Terminal Prefix to Links

Add class `terminal-style` to nav links for terminal prefix:

```html
<a class="nav-link terminal-style" href="/challenges">Challenges</a>
<!-- Will display as: > CHALLENGES -->
```

### Enable Blinking Cursor

Add class `terminal-cursor` to any element for blinking cursor effect:

```html
<span class="terminal-cursor">HACK THE PLANET</span>
```

## 🎨 Color Variables Reference

You can customize colors by overriding CSS variables:

```css
:root {
  --mr-robot-red: #ff0000;        /* Main red accent */
  --mr-robot-black: #000000;      /* Background */
  --terminal-green: #00ff00;      /* Terminal accents */
}
```

## 🔍 Testing Checklist

After integration, verify:

- [ ] Navbar appears with black background and red bottom border
- [ ] Brand/logo has red glow effect
- [ ] Nav links turn red on hover with underline animation
- [ ] Buttons have red outline and fill on hover
- [ ] Dropdown menus styled with red borders
- [ ] Mobile menu works with red-styled toggler
- [ ] Scanline animation visible (subtle line moving across navbar)
- [ ] All text uses terminal-style monospace fonts

## 🚀 Restart CTFd

After adding the CSS file:

```bash
# Restart the CTFd container
docker-compose restart ctfd

# Or rebuild if needed
docker-compose down
docker-compose up -d
```

## 🎬 Expected Result

Your navbar will transform into a sleek, hacker-themed interface with:
- Pure black background with red accents
- Terminal monospace typography
- Glowing red effects on hover
- Subtle scanline animation
- Professional Mr. Robot aesthetic

## 💡 Pro Tips

1. **Logo Enhancement**: Replace text logo with a custom SVG for even better effect
2. **Background**: Consider adding a subtle grid pattern to the main page
3. **Sound Effects**: Add terminal beep sounds on button clicks for immersion
4. **Console Easter Eggs**: Add hidden console messages for CTF participants

## 📝 Notes

- CSS uses `!important` flags to override Bootstrap defaults
- All animations are GPU-accelerated for smooth performance
- Fully responsive for mobile devices
- Accessible with proper focus states

---

**Enjoy your Mr. Robot themed CTF platform! 🕶️🔴**
