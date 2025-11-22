# Group Treasury - Open Social Integration

This module provides Open Social-specific enhancements for the Group Treasury module.

## Purpose

The Group Treasury module is designed to be platform-agnostic and work with any Drupal 10+ installation with the Group module. However, Open Social has specific theme requirements, block configurations, and role naming conventions that require additional integration code.

Rather than coupling the base Group Treasury module to Open Social, this separate integration module provides:

- **Theme-specific layout adjustments** (full-width forms, tab handling)
- **Block visibility configuration** for Open Social blocks
- **Permission grants** for `flexible_group` roles
- **UI components** styled for the SocialBlue theme

## Features

### Automatic Block Configuration

On installation, this module automatically configures Open Social blocks to appear on treasury pages:

**Blocks updated:**
- `groupheroblock` / `socialblue_groupheroblock`
- `socialblue_group_statistic_block`
- `socialblue_group_add_block`
- `socialblue_group_add_event_block`
- `socialblue_group_add_topic_block`

The treasury path (`/group/*/treasury`) is added to visibility settings, and page title blocks are hidden to match Open Social's Group page design pattern.

### Theme Fixes

**Preprocessing hooks:**
- **Full-width forms**: Unsets complementary regions on treasury form routes to prevent sidebar layout
- **Tab handling**: Removes secondary tabs to prevent `navbar-secondary.js` overflow issues when both primary and secondary tabs are present

### Permission Management

Automatically grants treasury permissions to `flexible_group` roles:

**Group Manager** (`flexible_group-group_manager`):
- Create/view/delete treasury entities
- View treasury, propose transactions, sign, execute, manage

**Member** (`flexible_group-member`):
- View treasury entities
- View treasury, propose transactions

### UI Components

**GroupTreasuryProposeBlock**: A block providing a "Propose Transaction" button styled with SocialBlue theme classes (`btn-raised`, `waves-effect`, etc.). Uses Open Social's `_social_group_get_current_group()` helper function.

## Requirements

- Drupal 10.x
- Group Treasury module (`group_treasury`)
- Open Social (`social_group` module)
- SocialBlue theme (or compatible Open Social theme)

## Installation

```bash
# Enable the integration module
ddev drush en group_treasury_social -y

# Clear caches
ddev drush cr
```

The module will automatically:
1. Update block visibility settings
2. Grant permissions to `flexible_group` roles
3. Enable theme-specific layout adjustments

## Usage

Once enabled, this module works transparently alongside Group Treasury:

1. **Treasury pages** automatically use full-width layout
2. **Open Social blocks** (hero, stats, add buttons) appear correctly on treasury tabs
3. **"Propose Transaction" block** is available for placement in complementary regions
4. **flexible_group roles** have appropriate treasury permissions

## Uninstallation

```bash
ddev drush pm:uninstall group_treasury_social -y
```

On uninstall, the module:
- Removes treasury paths from block visibility settings
- Does NOT revoke permissions (allows manual review)
- Clears block caches

## Architecture

### Files

- **group_treasury_social.info.yml**: Module metadata and dependencies
- **group_treasury_social.module**: Preprocessing hooks for theme integration
- **group_treasury_social.install**: Install/uninstall hooks for configuration
- **src/Plugin/Block/GroupTreasuryProposeBlock.php**: "Propose Transaction" block

### Design Principles

This integration module follows the principle of **separation of concerns**:

**Base Module** (`group_treasury`):
- Platform-agnostic business logic
- Works with standard Drupal + Group module
- No theme-specific code
- Flexible role naming patterns

**Integration Module** (`group_treasury_social`):
- Open Social-specific UI/UX
- SocialBlue theme styling
- `flexible_group` role conventions
- Block visibility automation

This allows the base module to be:
- Published on drupal.org as a generic solution
- Used in non-Open Social Drupal sites
- Maintained independently of Open Social updates

While the integration module can:
- Track Open Social's release cycle
- Be updated for theme changes without affecting core logic
- Be disabled/replaced with other platform integrations

## Troubleshooting

**Blocks not appearing on treasury pages:**
- Clear cache: `ddev drush cr`
- Verify block visibility settings in admin UI
- Check that blocks exist (use `ddev drush config:get block.block.socialblue_groupheroblock`)

**Permissions not working:**
- Verify `flexible_group` roles exist in your installation
- Check role IDs match: `ddev drush entity:query group_role`
- Manually grant permissions via Group admin UI if needed

**Theme layout issues:**
- Ensure SocialBlue (or compatible) theme is active
- Check that treasury routes are recognized: `/group/*/treasury`
- Inspect page markup for `layout--with-complementary` class (should NOT appear)

## Contributing

To contribute improvements to this integration:

1. Test changes on an Open Social installation
2. Ensure no Open Social-specific code leaks into base `group_treasury` module
3. Document any new Open Social version requirements
4. Update this README if adding new features

## License

GPL-2.0-or-later
