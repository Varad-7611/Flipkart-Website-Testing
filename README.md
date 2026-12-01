# 🛒 Flipkart E-Commerce Automation Testing | Python + Selenium

An end-to-end web automation testing project built using **Python and Selenium WebDriver** to automate and validate key e-commerce user journeys on Flipkart.

This project demonstrates practical experience in **browser automation, dynamic web element handling, XPath locators, explicit waits, keyboard interactions, and automated UI testing**.

## 🚀 Project Overview

The automation script simulates a real-world customer journey on Flipkart, from searching for a smartphone to managing the shopping cart.

**Key Highlights:**
- Automated product search and selection.
- Tested product filtering and sorting interactions.
- Implemented smooth scrolling using JavaScript execution.
- Automated add-to-cart and delivery pincode workflows.
- Tested save-for-later and cart removal functionality.
- Used Selenium explicit waits for reliable element interactions.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Automation scripting |
| Selenium WebDriver | Browser automation |
| ChromeDriver | Chrome browser control |
| XPath | Web element identification |
| WebDriverWait | Synchronization and explicit waits |
| JavaScript | Browser scrolling automation |
| VS Code | Development environment |

## 🧪 Test Scenarios Covered

| # | Test Scenario | Description |
|---|---|---|
| 01 | Product Search | Searches for Samsung S25 Ultra using the Flipkart search bar. |
| 02 | Product Filtering | Automates product filter selection. |
| 03 | Sorting | Interacts with product sorting options. |
| 04 | Page Navigation | Performs smooth scrolling using JavaScript. |
| 05 | Product Selection | Opens the selected product in a new browser tab. |
| 06 | Add to Cart | Automates adding the selected product to the shopping cart. |
| 07 | Pincode Validation | Enters a delivery pincode to check delivery availability. |
| 08 | Save for Later | Tests the save-for-later cart functionality. |
| 09 | Remove from Cart | Automates item removal and confirmation. |

## 📂 Project Structure

```text
Flipkart-Automation/
│
├── chromedriver.exe
├── flipkart_automation.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Flipkart-Automation
```

**2. Install dependencies**

```bash
pip install selenium
```

**3. Configure ChromeDriver**

- Download ChromeDriver compatible with your installed Chrome version.
- Place `chromedriver.exe` in the project directory.

**4. Run the automation script**

```bash
python flipkart_automation.py
```

## 💡 Key Learning Outcomes

- Hands-on experience with Selenium WebDriver and browser automation.
- Understanding of XPath-based element identification.
- Handling multiple browser windows and tabs.
- Implementing explicit waits using WebDriverWait and Expected Conditions.
- Executing JavaScript commands through Selenium.
- Automating real-world e-commerce workflows.

## 🔮 Future Enhancements

- Integrate PyTest for structured test execution.
- Implement Page Object Model (POM).
- Add automated assertions and validation checkpoints.
- Generate HTML test execution reports using Allure or pytest-html.
- Implement screenshot capture for failed test cases.
- Integrate automation tests into a CI/CD pipeline using GitHub Actions.

## 👨‍💻 Author

**Varad Gotkhindikar**


---

⭐ If you find this project useful, consider giving it a star!
