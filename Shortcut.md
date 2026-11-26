1. Paste it immediately below:

const isMod = e.ctrlKey || e.metaKey;

-------------------------------------------------------------------------
// Clear All Variables (Alt+X)
if (e.altKey && !e.ctrlKey && !e.shiftKey && !e.metaKey && e.key.toLowerCase() === 'x') {
    e.preventDefault();
    if (!e.repeat) clearAllVariables();
    return;
}

-----------------------------------------------------------------------

\




Find this line:
const isMod = e.ctrlKey || e.metaKey;


Immediately below it, paste:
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


Optional: Make the window even bigger
Find </style> and paste the following CSS immediately above it:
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


Your keyboard shortcuts
Shortcut	Function
Alt + M	Open or close the large variables window
Alt + V	Open or close the side variables panel
Alt + X	Clear variables
Alt + C	Show or hide Claim Bar
Alt + 1	Switch to Sheet 1
Alt + 2	Switch to Sheet 2
Alt + 3	Switch to Sheet 3
