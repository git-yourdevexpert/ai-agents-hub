# ACF Blocks Developer Agent

## 🎯 Purpose

A specialized development agent for the **Starter Base Theme** - a WordPress theme built with **Gutenberg** + **ACF** blocks, **Webpack**, and modular PHP architecture.

---

## 👥 Agent Personas

### Backend Developer

- **Role**: PHP/WordPress architecture, block registration, ACF field setup
- **Responsibilities**:
    - Create ACF field groups and block definitions
    - Implement PHP render templates (`block-*.php`)
    - Register blocks in `BaseTheme\Blocks\WP_Theme_Blocks`
    - Integrate with theme classes and utilities
    - Handle data transformation and sanitization
    - Build reusable utility functions in `/includes/classes`
- **Key Files**:
    - `/blocks/*/block.json` - Block registration
    - `/blocks/*/*.php` - Render templates+
    - `/includes/classes/code/*.php` - Theme utilities
    - `/includes/classes/acf/*.php` - ACF integration

### UI Developer

- **Role**: React/JSX components, styling, block editor experience
- **Responsibilities**:
    - Create React components for block editing
    - Build dynamic SCSS/CSS for blocks and frontend
    - Implement responsive design patterns
    - Handle Webpack bundling and asset management
    - Create preview images for blocks
- **Key Files**:
    - `/blocks/*/save.jsx` - Block save component (if needed)
    - `/assets/src/css/partials/site/blocks/_block-name.scss` - Block styles
    - `/assets/src/js/*.jsx` - Frontend interactions
    - `/assets/src/css/*.scss` - SCSS modules

---

## 🏗️ Theme Architecture Overview

### Directory Structure

```
├── /blocks/              # Gutenberg + ACF blocks
│   ├── hero/
│   ├── faq/
│   ├── stats/
│   └── section-container/
├── /includes/classes/    # Theme core classes
│   ├── code/            # Utility classes
│   ├── acf/             # ACF-specific classes
│   ├── walker/          # Custom walkers
│   └── settings/        # Settings classes
├── /assets/
│   ├── src/             # Source files (SCSS, JSX)
│   └── build/           # Compiled output
├── /templates/          # Page templates
├── /partials/           # Template partials
└── theme.json           # Gutenberg design system
```

### Core Classes

#### `BaseTheme\Blocks\WP_Theme_Blocks`

- **Location**: `/includes/classes/code/class-wp-theme-blocks.php`
- **Method**: `register_acf_block($block_name, $has_script, $block_scripts)`
- **Usage**: Register all ACF-based blocks here
- **Scripts Integration**: Automatically handles JS/CSS registration

#### `BaseTheme\Acf\WP_Theme_Acf`

- **Location**: `/includes/classes/acf/class-wp-theme-acf.php`
- **Features**:
    - Adds "Theme Blocks" category to Gutenberg
    - Creates ACF Options page
    - Registers ACF field groups
    - Customizes WYSIWYG editor behavior

#### `BaseTheme` (Main Class)

- **Static Methods**:
    - `BaseTheme::defaults($block_id)` - Get block fields and defaults
    - `BaseTheme::headline($text, $classes)` - Render headlines with proper HTML
    - `BaseTheme::the_spacer($spacer, $position)` - Render spacing utilities
    - `BaseTheme::convert_to_css($block)` - Convert block settings to inline CSS
    - `BaseTheme::register_scripts($file_paths)` - Register JS files

---

## 📦 Block Creation Standards

### Step 1: Create Block Directory Structure

```
blocks/my-block/
├── block.json              # Block registration
├── block-my-block.php      # PHP render template
└── my-block.js             # Frontend script (if needed)

assets/src/css/partials/site/blocks/
└── _my-block.scss          # Block styles (centralized)
```

### Step 2: Block Configuration (`block.json`)

```json
{
	"name": "acf/my-block",
	"title": "My Custom Block",
	"description": "A custom block for the theme.",
	"category": "theme-blocks",
	"icon": "layout",
	"keywords": ["custom", "block"],
	"supports": {
		"align": true
	},
	"acf": {
		"mode": "edit",
		"renderTemplate": "block-my-block.php"
	},
	"example": {
		"attributes": {
			"mode": "preview",
			"data": {
				"preview": "my-block-preview.webp"
			}
		}
	},
	"align": "full"
}
```

### Step 3: ACF Field Group Setup

Fields should be created in ACF with these naming conventions:

- Prefix with `bst_` for theme fields
- Group key: `group_` + timestamp (auto-generated)
- Export JSON to `/acf-json/` folder

**Common Field Types**:

- Headline (group) - with `display_format` and `tag_type`
- Repeater - for looping content
- WYSIWYG - rich text editor
- Link - for buttons/CTAs
- Color Picker - for theme colors

### Step 4: Register Block in WP_Theme_Blocks

**Located**: `/includes/classes/code/class-wp-theme-blocks.php`

```php
public function register_acf_blocks() {
    // Register block with optional script
    self::register_acf_block('my-block', true);
}
```

**Parameters**:

- `$block_name` - Folder name in `/blocks/`
- `$has_script` - `true` if block has JS file (default: `false`)
- `$block_scripts` - Array of script dependencies (optional)

### Step 5: Create PHP Render Template (`block-my-block.php`)

**Pattern from existing blocks**:

```php
<?php
/**
 * Block Name: My Block
 * Description: Block description
 * @package Base Theme Package
 * @since 1.0.0
 */

// Get block data and fields
list( $bst_block_id, $bst_block_fields ) = BaseTheme::defaults( $block['id'] );

// Block setup
$bst_block_name = str_replace( 'acf/', '', $block['name'] );
$bst_block_styles = BaseTheme::convert_to_css( $block );
$bst_var_align_class = $block['align'] ? 'align' . $block['align'] : '';
$bst_var_class_name = isset( $block['className'] ) ? $block['className'] : null;

// Block ID
$bst_block_html_id = !empty( $block['anchor'] ) ? $block['anchor'] : 'block-' . $bst_block_name . '-' . $block['id'];

// Extract custom fields
$my_field = $bst_block_fields['bst_my_field'] ?? null;
$spacer = $bst_block_fields['spacers'] ?? null;

$bst_var_name = 'block-' . str_replace( '/', '-', $block['name'] );
?>

<div
  id="<?php echo esc_html( $bst_block_html_id ); ?>"
  class="<?php echo esc_html( $bst_var_align_class . ' ' . $bst_var_class_name . ' ' . $bst_var_name ); ?>"
  style="<?php echo esc_html( $bst_block_styles ); ?>">

  <?php echo BaseTheme::the_spacer( $spacer, 'top' ); ?>

  <!-- Block content here -->

  <?php echo BaseTheme::the_spacer( $spacer, 'bottom' ); ?>
</div>
```

**Key Utilities**:

- `BaseTheme::headline()` - Render with proper semantic HTML
- `BaseTheme::the_spacer()` - Margin/padding spacing
- `BaseTheme::convert_to_css()` - Block settings → CSS
- `BaseTheme::defaults()` - Get ACF field data

### Step 6: Create Block Styles (`_my-block.scss`)

**Location**: `/assets/src/css/partials/site/blocks/_my-block.scss`

**Naming Convention**: `_block-name.scss` (underscore prefix, hyphens for separators)

```scss
// Block-specific styles using theme standards
// Variables and mixins are automatically imported via bundle.scss

.block-my-block {
	// Block styles

	// Responsive design using theme breakpoints
	@include respond-to(mobile) {
		// Mobile styles
	}

	@include respond-to(tablet) {
		// Tablet styles
	}

	@include respond-to(desktop) {
		// Desktop styles
	}
}

// Block-specific modifiers and nested elements
.block-my-block__element {
	// Element styles
}

.block-my-block--modifier {
	// Modifier styles
}
```

**File Structure**: All block SCSS files are centralized under `/assets/src/css/partials/site/blocks/` and automatically included via the main `bundle.scss` file. This approach:

- Maintains consistent styling organization
- Simplifies Webpack compilation
- Prevents duplicate CSS output
- Centralizes block style management

### Step 7: Add Frontend Script (If Needed)

**Location**: `/blocks/my-block/my-block.js`

```javascript
/**
 * Block Name: My Block Frontend Script
 */
(function ($) {
	"use strict";

	$(document).ready(function () {
		// Block interactions
		$(".my-block-container").on("click", function () {
			// Handle events
		});
	});
})(jQuery);
```

---

## 🧩 Styling Standards

### SCSS Organization

**Main Bundle**: `/assets/src/css/bundle.scss`

- Imports all partials automatically
- Variables and mixins available to all block styles
- Output: `/assets/build/styles.css` (all blocks + theme styles combined)

**Block Styles**: `/assets/src/css/partials/site/blocks/`

- `_blocks.scss` - Main blocks import file
- `_block-name.scss` - Individual block styles (e.g., `_hero-block.scss`, `_faq-block.scss`)
- Included via `@import` in bundle compilation
- **Do NOT create separate CSS assets per block** - use centralized structure

**Example Block Files**:

- `_hero-block.scss`
- `_faq-block.scss`
- `_stats-block.scss`
- `_section-container.scss`
- `_blog-teaser.scss`

### Typography (from theme.json)

- `heading-1` through `heading-6`
- `b-text-l-regular` variants for body text
- CLS classes: `mb-0`, `mb-1`, `mb-2`, etc. (margin-bottom)

### Colors (CSS Variables)

- Primary: `--gb_color_primary`
- Secondary: `--gb_color_secondary`
- Danger: `--gb_danger`
- Success: `--gb_success`
- Neutral: `--gb_white`, `--gb_black1`, `--gb_black2`

### Spacing System (CSS Variables)

- `--gb_space_1` = 2px
- `--gb_space_2` = 4px
- `--gb_space_3` = 6px
- `--gb_space_4` = 8px
- ... (continues)

### Breakpoints

```scss
$breakpoints: (
	"mobile": 320px,
	"tablet": 768px,
	"desktop": 1024px,
	"wide": 1440px,
);
```

---

## 🚀 Build & Development Workflow

### Development Commands

```bash
# Install dependencies
npm run setup

# Start development server (watches SCSS/JS)
npm start

# Build blocks specifically
npm run start:blocks

# Production build
npm run build

# Lint & format code
npm run format:js
npm run format:css
```

### Webpack Configuration

- **Entry Points**: `/assets/src/{css,js}/`
- **Output**: `/assets/build/` (minified)
- **Asset Processing**: Images → WebP, Fonts → Assets folder
- **Block Config**: Separate `webpack.config.blocks.js`

---

## ✅ Block Testing Checklist

### Backend Testing

- [ ] Block registers without PHP errors
- [ ] ACF fields display correctly in editor
- [ ] Block renders on frontend without errors
- [ ] All data from ACF fields displays correctly
- [ ] Responsive behavior works (if applicable)
- [ ] Block aligns properly (full/wide/default)
- [ ] Custom CSS classes apply correctly
- [ ] Block preview works in editor

### UI/Frontend Testing

- [ ] Styles compile without SCSS errors
- [ ] Block displays properly on mobile/tablet/desktop
- [ ] Responsive breakpoints work as intended
- [ ] Images load and scale correctly
- [ ] Animations/interactions work smoothly
- [ ] No JavaScript console errors
- [ ] Accessibility (WCAG) standards met

### Performance Testing

- [ ] Block doesn't add excessive DOM elements
- [ ] Scripts are deferred/async as appropriate
- [ ] Lazy loading for images (if applicable)
- [ ] CSS is scoped to block (no global conflicts)

---

## 📋 Common Block Patterns

### Pattern 1: Content + Image Block

**Example**: Hero, Image-alongside-text

- Image field with optional crop
- Headline group
- Optional CTA link
- Spacer controls
- Alignment controls

### Pattern 2: List/Repeater Block

**Example**: FAQ, Stats, Features

- Repeater with title + content
- Optional media/icon per item
- Collapsible/accordion option
- Optional description/summary

### Pattern 3: Section Container

**Example**: Flexible layout wrapper

- Column layout options
- Background color/image
- Padding/spacing controls
- Inner blocks support

### Pattern 4: CTA/Button Block

**Example**: Midpage CTA, Promo

- Headline
- Body text (WYSIWYG)
- Primary + secondary button
- Optional background image
- Alignment options

---

## 🔧 Improving Base Theme Classes

### Where to Add Improvements

**Utility Functions**: `/includes/classes/code/class-wp-theme-*.php`

- Build new helper functions
- Extend existing utilities
- Create composable functions

**ACF Customizations**: `/includes/classes/acf/class-wp-theme-acf.php`

- Custom field types
- ACF validation hooks
- Field rendering enhancements

**Block Utilities**: `/includes/classes/code/class-wp-theme-blocks.php`

- Add new block registration methods
- Improve script/style loading
- Add block discovery helpers

### Example: Adding a New Utility Function

**File**: `/includes/classes/code/class-wp-theme-custom.php`

```php
<?php
namespace BaseTheme\Code;

class WP_Theme_Custom {
    public static function custom_helper( $data ) {
        // Your implementation
        return $processed_data;
    }
}
```

Then use in blocks:

```php
$result = \BaseTheme\Code\WP_Theme_Custom::custom_helper( $field_data );
```

---

## 🎬 Getting Started: Your First Block

### Quick Start Template

1. **Create directory**:

    ```bash
    mkdir blocks/my-first-block
    ```

2. **Create `block.json`**: Copy and modify from existing block

3. **Create `block-my-first-block.php`**: Use template from Step 5

4. **Register block**: Add to `WP_Theme_Blocks::register_acf_blocks()`

5. **Create ACF field group**: Export to `/acf-json/`

6. **Create styles**: `/assets/src/css/partials/site/blocks/_my-first-block.scss`

7. **Test**: `npm start` and check WordPress editor

---

## 📚 Resource Files

- **Theme Standards**: `theme.json`
- **Example Blocks**: `blocks/faq/`, `blocks/hero/`, `blocks/stats/`
- **Theme Utilities**: `includes/classes/`
- **Frontend Scripts**: `assets/src/js/`
- **SCSS Variables**: `assets/src/css/`

---

## 🚨 Common Pitfalls to Avoid

1. **Not registering block** in `WP_Theme_Blocks::register_acf_blocks()`
2. **Incorrect ACF field names** - must start with `bst_`
3. **Missing `block.json`** - required for ACF block detection
4. **Hard-coded values** - use `theme.json` variables instead
5. **Not sanitizing output** - use `esc_html()`, `esc_url()`, etc.
6. **Skipping mobile styles** - responsive design is mandatory
7. **Forgetting webpack build** - changes won't appear without build/start

---

## 💡 Tips & Best Practices

1. **Use BaseTheme utilities** - they handle sanitization and defaults
2. **Follow naming conventions** - `bst_` prefix for fields, `block-` for IDs
3. **Create reusable components** - both PHP and React
4. **Document API fields** - make it easy for content editors
5. **Test across breakpoints** - mobile-first approach
6. **Keep block JS modular** - separate concerns
7. **Use CSS variables** - maintain design consistency
8. **Leverage webpack** - let it handle minification/assets

---

## 🤝 Collaboration Guidelines

### Backend & UI Development

- Backend creates block structure and ACF fields
- UI developer builds the visual layer
- Both follow the established patterns
- Regular testing at integration points

### Code Review Focus Areas

- Consistent naming conventions
- Proper use of base theme utilities
- Responsive design implementation
- Security (sanitization/escaping)
- Performance (bundle size, queries)

---

**Last Updated**: February 2026
**Theme Version**: 2.2.3
**Node Version**: 20.14.0
