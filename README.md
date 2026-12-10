# 😀 Emojis for Posts and Pages 👍

![Version](https://img.shields.io/badge/Version-1.4.2-orange.svg)
![Requires WordPress](https://img.shields.io/badge/WordPress-5.0%2B-blue.svg)
![Tested up to](https://img.shields.io/badge/Tested%20up%20to-7.2-blue.svg)
![PHP Version](https://img.shields.io/badge/PHP-7.4%2B-purple.svg)
![License](https://img.shields.io/badge/License-GPL%20v2-green.svg)

> Add colorful emoji reactions to your WordPress posts and pages, similar to Facebook reactions.

## ✨ Features

- 🎨 Add emoji reactions to posts, pages, or any custom post type
- 🌈 Choose from a variety of colorful emoji reactions
- 📊 Track reaction counts and statistics
- 📱 Mobile-friendly and responsive design
- 🔒 One reaction per IP address to prevent spam
- 🌐 Uses Google's Noto Color Emoji font for consistent cross-platform display
- 🔄 Display reactions after content or as a floating element
- 🎉 Engagement effects: emoji burst, floating reactions, animated counts and milestone confetti
- 🔗 One-tap sharing (X, Facebook, WhatsApp, Copy link) with the native share sheet on mobile
- 📈 Reaction Analytics screen with totals, a per-emoji breakdown and your most-reacted posts
- 🙈 Hide reactions on a single post or page from the editor sidebar
- ⚡ CSS, JS and the emoji font load only on pages that show reactions
- ♿ Animations respect the visitor's reduced motion setting

## 📋 Requirements

- WordPress 5.0 or higher
- PHP 7.4 or higher

## 🚀 Installation

### From GitHub:

1. Download the zip file from this repository
2. Upload the `emojis-for-posts-and-pages` folder to the `/wp-content/plugins/` directory
3. Activate the plugin through the 'Plugins' menu in WordPress
4. Go to Settings > Emoji Reactions to configure the plugin

### From WordPress.org:

1. Search for "Emojis for Posts and Pages" in the WordPress plugin repository
2. Click "Install Now" and then "Activate"
3. Go to Settings > Emoji Reactions to configure the plugin

## 🛠️ Configuration

1. Navigate to **Settings > Emoji Reactions** in your WordPress admin panel
2. Choose which emoji reactions to enable
3. Customize the display position (after content or floating)
4. Set custom names for each reaction (optional)
5. Select which post types should display reactions
6. Change the title text shown above the reactions (optional)
7. Turn the engagement effects and share buttons on or off (both are on by default)

## 📝 Usage

### Basic Usage

The plugin will automatically display emoji reactions on your posts and pages based on your settings.

Reactions show under the post being viewed. They don't appear under other posts listed on the same page, such as a related posts section.

### Hide reactions on one post

Open the post or page in the editor and tick **Hide reactions on this post** in the **Emoji Reactions** box in the sidebar.

## 🎨 Customization

### CSS Customization

You can customize the appearance of the reactions by adding custom CSS to your theme:

```css
/* Example: Change the background color of the reactions container */
.emojfopo-container {
    background-color: #f0f8ff;
}

/* Example: Change the hover effect of reaction buttons */
.emojfopo-reaction-button:hover {
    transform: scale(1.2);
}
```

## 📊 Analytics

Go to **Settings > Emoji Analytics** to see:

- Your total number of reactions
- A breakdown by emoji, with each one's share
- The posts people react to the most, each linked to its editor

## 🔄 Updates

This plugin is actively maintained. Updates will be available through:

1. WordPress.org plugin repository
2. This GitHub repository

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch: `git checkout -b my-new-feature`
3. Commit your changes: `git commit -am 'Add some feature'`
4. Push to the branch: `git push origin my-new-feature`
5. Submit a pull request

## 📜 License

This plugin is licensed under the GPL v2 or later.

## 👨‍💻 Author

- [Gunjan Jaswal](https://www.gunjanjaswal.me)
- GitHub: [gunjanjaswal/Emojis-For-Posts-And-Pages](https://github.com/gunjanjaswal/Emojis-For-Posts-And-Pages)
- WordPress.org: [wordpress.org/plugins/emojis-for-posts-and-pages](https://wordpress.org/plugins/emojis-for-posts-and-pages/)
- Contact: [hello@gunjanjaswal.me](mailto:hello@gunjanjaswal.me)
- Ko-fi: [ko-fi.com/gunjanjaswal](https://ko-fi.com/gunjanjaswal)

## Support

If this plugin has been helpful, consider supporting development on Ko-fi:

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/gunjanjaswal)

## 📝 Changelog

### Version 1.4.2
- Moved the "Tested up to" value out of the main plugin file. It now lives only in readme.txt, as WordPress.org requires. No feature changes.

### Version 1.4.1
- Security: the one reaction per visitor limit can no longer be bypassed with made-up headers. Sites behind a local reverse proxy still see each visitor's real address, and other setups can pass it with the emojfopo_client_ip filter.
- Security: reactions are only accepted for posts that show them.

### Version 1.4.0
- New: a "Hide reactions on this post" checkbox in the post editor sidebar, so you can turn reactions off for a single post or page.
- Fix: the stylesheet, script and Noto Color Emoji font now load only on pages that actually show reactions, instead of on every page of the site.
- Reactions now appear only under the post being viewed, not under other posts listed on the same page (for example a related posts section), so they always have their styles.
- Removed an unused leftover file (public/class-emojfopo-public-fixed.php).

### Version 1.3.1
- Tested and confirmed compatible with WordPress 7.1.4.

### Version 1.3.0
- New: a Reaction Analytics screen under Settings. See your total reactions, a breakdown by emoji with each one's share, and the posts people react to the most, each linked straight to its editor.

### Version 1.2.0
- New: Engagement effects. Emoji burst and floating reactions (Facebook-Live style) when visitors react.
- New: Animated reaction counts that pop as they grow.
- New: Milestone celebrations. Confetti and a toast when a post crosses 10/25/50/100/250/500/1000+ reactions.
- New: Light haptic feedback on supported mobile devices.
- New: One-tap share buttons (X, Facebook, WhatsApp, Copy link) with native mobile share sheet.
- New: Settings toggles for effects and share buttons (both on by default).
- New: "Settings" link on the plugin row in the Plugins screen.
- Accessibility: all animations respect `prefers-reduced-motion`. No external libraries.

### Version 1.1.3
- WordPress 7.0 iframed-editor hygiene: scoped admin CSS/JS to the plugin's own admin screens so nothing leaks into the editor iframe or unrelated admin pages.
- Front-end reactions are emitted server-side via the `the_content` filter, so no editor canvas assets are loaded.

### Version 1.1.2
- Updated "Tested up to" to WordPress 7.0.
- Replaced Buy Me a Coffee donation link with Ko-fi (https://ko-fi.com/gunjanjaswal).
- Added "Contact Developer" + GitHub links to plugin row meta on the Plugins screen.
- Added GitHub Plugin URI header (https://github.com/gunjanjaswal/Emojis-For-Posts-And-Pages).
- Author display name updated to "Gunjan Jaswal".

### Version 1.1.1
- Fixed WordPress coding standards: Added proper prefixes to all global variables
- Variable names now use 'emojfopo_' prefix for compliance
- Improved code quality and WordPress.org plugin check compatibility

### Version 1.1.0
- Updated for WordPress 6.9 compatibility
- Updated minimum PHP requirement to 7.4
- Added proper plugin headers (Plugin URI, Requires at least, Requires PHP, Tested up to)
- Enhanced WordPress coding standards compliance
- Verified compatibility with WordPress 6.9 features

### Version 1.0.0
- Initial release

## 🙏 Acknowledgements

- [WordPress Plugin Boilerplate](https://wppb.me/) for the plugin structure
- [Google Noto Color Emoji](https://fonts.google.com/noto/specimen/Noto+Color+Emoji) for the emoji font
