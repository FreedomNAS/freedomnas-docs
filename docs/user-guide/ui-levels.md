# UI Levels

FreedomNAS provides three interface levels to match the user's experience and
comfort with system administration. The level is selected in the topbar and
stored in the browser — it persists across sessions.

## The Three Levels

### Assisted (default)

Safe for everyday use. Destructive and advanced operations are hidden.

- Core features fully visible: storage health, shares list, user list,
  changing a user's password
- Snapshot schedules: add, change or remove them, always including the
  datasets inside; the snapshots are listed, read only
- Advanced controls hidden: snapshot creation, IP editing, timezone, reboot,
  removing a user, changing the administrator role
- Danger zone hidden: shutdown, factory reset
- Plugins page: install a module with its defaults
- Containers page: choose the pool the containers live on, install an app
  from the catalogue with its usual settings, remove an app
- Terminal not shown

### Advanced

Full control of the system. Recommended for experienced users.

- Everything in Assisted
- Snapshot creation and management; a schedule may leave out the datasets inside
- Network interface configuration: DHCP or static IPv4, DNS servers and search domains
- Removing users
- Making a user an administrator, or taking the role back
- Timezone configuration
- Reboot and shutdown buttons
- Update configuration
- Services page: start, stop and restart
- Plugins page: remove a module
- Disks tab: why a disk needs attention, last self-test, short self-test

### Expert

Everything in Advanced, plus diagnostic and low-level information.

- Everything in Advanced
- Services page: enable or disable at boot
- System: automatic rollback of a kernel update that does not boot
- Network: IPv6 (automatic, static, disabled), MTU, static routes, WireGuard VPN
- Disks tab: long self-test and the full SMART attribute table
- Terminal always visible hint on Updates page
- Extended diagnostic cards
- Raw system info panels

## Changing the Level

Click the level selector in the **topbar** (top-right area of the UI).
The change applies immediately — no page reload needed.

The level is stored in `localStorage` under the key `fnas_ui_level`.
Clearing browser storage resets it to **Assisted**.

## How It Works (CSS)

The UI level is applied as a `data-ui` attribute on `<body>`:

```html
<body data-ui="assisted">
<body data-ui="advanced">
<body data-ui="expert">
```

CSS hides elements using class selectors:

```css
[data-ui="assisted"] .advanced-only { display: none !important; }
[data-ui="assisted"] .expert-only   { display: none !important; }
[data-ui="advanced"] .expert-only   { display: none !important; }
```

Elements tagged `.advanced-only` appear at Advanced and above.
Elements tagged `.expert-only` appear only at Expert.
