# QuickCal 🧮

**QuickCal** is a high-speed, "bar-style" utility designed for users who need to perform rapid calculations without the clutter of a traditional UI. Unlike standard calculators that follow strict algebraic order of operations, QuickCal uses **Active-Trigger Logic**, where pressing specific keys calculates the **running subtotal** instantly.

---

## 🌟 How the Logic Works

QuickCal processes your input dynamically. Instead of waiting for an equals sign, you use **p**, **m**, and **d** as "Subtotal Operators." When you type one of these letters, QuickCal immediately captures the sum of everything to the left and applies the operation.

### 🧠 Active Operators
* **`p` (Percentage):** Press `p` to calculate the percentage of the current subtotal.
    * *Example:* Typing `100+100-10p` $\rightarrow$ The app sees `200`, then `p` triggers `- 10%`, resulting in **180**.
* **`m` (Multiply):** Press `m` to multiply the current subtotal.
    * *Example:* Typing `50+50m2` $\rightarrow$ The app sees `100`, then `m` triggers `x 2`, resulting in **200**.
* **`d` (Divide):** Press `d` to divide the current subtotal.
    * *Example:* Typing `450+60+80/40d` $\rightarrow$ The app sees `590`, then `d` triggers `/ 40`, resulting in **14.75**.

---

## 🚀 Key Features

* **⌨️ Global Hotkey (`Alt + Space`):** Summon or hide the calculator bar instantly from any app or game.
* **📏 Minimalist Bar UI:** A sleek, horizontal input field that stays on top of your windows for quick access.
* **🏎️ Autostart:** Built-in "Launch on Startup" feature ensures the app is ready in your system tray the moment you boot up.
* **⚡ Subtotal-First Workflow:** Optimized for tallying lists, invoices, and quick math where you need to modify a running total.

---

## 📥 Installation & Setup

1.  **Download:** Download the latest `QuickCal.exe`.
2.  **Run:** Launch the executable (Portable, no install needed).
3.  **Configure:** * Press **`Alt + Space`** to show the bar.
    * Right-click the icon in the System Tray to enable **"Run at Startup"**.

---

## 🛠 Shortcuts & Commands

| Key | Action |
| :--- | :--- |
| **`Alt + Space`** | **Show / Hide the QuickCal Bar** |
| **`Enter`** | Copy result to clipboard and hide |
| **`Esc`** | Clear current input or minimize |
| **`p`** | Trigger Percentage calculation on subtotal |
| **`m`** | Trigger Multiplication on subtotal |
| **`d`** | Trigger Division on subtotal |

---

## 💻 Technical Details

* **Format:** Lightweight Windows Executable (`.exe`)
* **Logic Style:** Active Subtotaling (Non-PEMDAS)
* **Performance:** Designed for near-zero CPU impact while idling in the tray.

---

## 📄 License
Distributed under the **Apache License 2.0**. See `LICENSE` for more information.
