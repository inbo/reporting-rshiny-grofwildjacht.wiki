# 🚀 Implementation Guide: Adding Internal Links

Follow this protocol to successfully add a new portal link to the **Interne Links** subcategory. This requires updates to both the configuration CSVs and the R shiny logic.

---

## 📂 Phase 1: CSV Configuration
*First, define the link's identity and visibility rules.*

### 1. `uiText.csv` | **Metadata**
Add a new row for your link. Model it after the existing `biodiversiteitsportaal` or `exotenportaal` entries.
* **Key:** Enter your `plotFunction` name.
* **Title & Description:** Define what the user sees in the UI.

### 2. `output-info-blacklist.csv` | **Visibility Control**
If specific species should **not** display this link, add a row for each exclusion:
> `specie_name,your_new_key`

---

## 💻 Phase 2: Code Injection
*Wire the logic into the R Shiny application.*

### 🛠 File: `app_choices.R`

| Location | Action |
| :--- | :--- |
| **`getOutputSpecie > outputs`** | Insert your new **key** directly under the existing portals (e.g., `biodiversiteitsportaal`). |
| **`getSubcategoryOutput`** | Register the **key** within the **"Interne Links"** group to ensure it renders in the correct UI section. |

### 🛠 File: `externalLinks.R`

* **Function Header (Line 15):** Add your new key to the list of portal arguments in `externalLinksServer`.
* **Switch Statement (Lines 28–31):** Map your key to its destination URL:
    ```r
    your_key = "https://your-destination-url.com"
    ```
> [!NOTE]
> Instead of a static url you can add some R logic here like `paste0()`
---

## ⚠️ Critical Checks
> [!IMPORTANT]
> **Key Consistency:** The `key` used in `uiText.csv` **must** match the strings used in `app_choices.R` and `externalLinks.R` exactly (case-sensitive).