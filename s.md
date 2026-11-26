# Digital Chat Notepad — Keyboard Shortcuts

## 1. Clear All Variables

**Keyboard shortcut:** `Alt + X`

Clears the saved variable values for the active sheet and refreshes the live variables.

### Installation

Find the following line in the JavaScript section:

```javascript
const isMod = e.ctrlKey || e.metaKey;
```

Paste the following code immediately below it:

```javascript
// Clear All Variables (Alt+X)
if (e.altKey && !e.ctrlKey && !e.shiftKey && !e.metaKey && e.key.toLowerCase() === 'x') {
    e.preventDefault();
    if (!e.repeat) clearAllVariables();
    return;
}
```

---

## 2. Open Full Customer Variables Window

**Keyboard shortcut:** `Alt + M`

Opens or closes the centred Customer Variables window instead of the side panel.

### Installation

Paste the following code below the previous shortcut:

```javascript
// Toggle Full Customer Variables Window (Alt+M)
if (e.altKey && !isMod && !e.shiftKey && e.key.toLowerCase() === 'm') {
    e.preventDefault();
    if (e.repeat) return;

    if (document.getElementById('varModal').classList.contains('active')) {
        closeVarModal();
    } else {
        toggleLeftDrawer(false);
        openVarModal();
    }
    return;
}
```

---

## 3. Expand Customer Variables Window (Optional)

Enlarges the Customer Variables window and displays variables in three columns for easier access.

### Installation

Find the closing `</style>` tag.

Paste the following CSS immediately above it:

```css
/* Expanded Customer Variables Window */

#varModal .modal-box {
    width: 950px;
    max-width: 95vw;
    max-height: 90vh;
}

#varModal .var-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 14px;
}

#varModal .var-input {
    font-size: 14px;
    padding: 10px 12px;
}

#varModal .var-label {
    font-size: 12px;
}

/* Responsive Layout */

@media (max-width: 700px) {
    #varModal .var-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

@media (max-width: 450px) {
    #varModal .var-grid {
        grid-template-columns: 1fr;
    }
}
```

---

## Keyboard Shortcut Reference

| Shortcut | Function |
|---|---|
| `Alt + X` | Clear all variables |
| `Alt + M` | Open/close full variables window |
| `Alt + V` | Open/close side variables panel |
| `Alt + C` | Show/hide Claim Bar |
| `Alt + 1` | Switch to Sheet 1 |
| `Alt + 2` | Switch to Sheet 2 |
| `Alt + 3` | Switch to Sheet 3 |
| `Alt + [` | Previous sheet |
| `Alt + ]` | Next sheet |
| `Alt + N` | Next response |
| `Alt + P` | Previous response |
| `Alt + T` | Insert timestamp |
| `Alt + D` | Insert next business date |
| `Alt + Up` | Previous section |
| `Alt + Down` | Next section |
| `Ctrl + F` | Search responses |
| `Ctrl + Q` | Toggle Focus Mode |
| `Esc` | Close popups |

---

## Compatibility Notes

- Uses the existing live variable system.
- Does not modify response templates.
- Does not introduce additional dependencies.
- Preserves existing keyboard shortcuts.
- Linked sheets follow the existing variable-sharing logic.
- Verify linked-sheet behaviour before using with customer information.

