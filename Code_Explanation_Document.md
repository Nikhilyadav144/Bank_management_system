# Bank Management System - Complete Code Explanation
## For Beginners - Line by Line Guide

---

## TABLE OF CONTENTS
1. [Introduction](#introduction)
2. [Import Statements](#import-statements)
3. [Transaction Class](#transaction-class)
4. [User Class](#user-class)
5. [Main Application Class](#main-application-class)
6. [Summary](#summary)

---

## INTRODUCTION

This is a **Bank Management System** built using Java. It's a desktop application with a graphical user interface (GUI) that allows users to:
- Login to their bank account
- Deposit and withdraw money
- Manage Fixed Deposits (FD)
- View debit and credit card details
- Make payments using cards
- View transaction history
- Admin can manage users

The application stores all data in a text file (`bank_users.txt`).

---

## IMPORT STATEMENTS (Lines 1-7)

```java
import java.awt.*;
import java.io.*;
import java.util.*;
import java.text.SimpleDateFormat;
import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import javax.swing.table.DefaultTableCellRenderer;
```

**What are imports?**
Imports tell Java which pre-built tools (libraries) we want to use in our program.

**Line-by-line explanation:**

- **Line 1: `import java.awt.*;`**
  - Imports all classes from `java.awt` package
  - `awt` = Abstract Window Toolkit
  - Used for creating GUI components like buttons, labels, panels, colors, fonts, layouts
  - The `*` means "import everything from this package"

- **Line 2: `import java.io.*;`**
  - Imports file input/output classes
  - Used for reading from and writing to files
  - Examples: `FileReader`, `FileWriter`, `BufferedReader`, `PrintWriter`

- **Line 3: `import java.util.*;`**
  - Imports utility classes
  - Includes: `ArrayList`, `HashMap`, `Random`, `Date`, `Scanner`
  - These are helper tools for managing data

- **Line 4: `import java.text.SimpleDateFormat;`**
  - Imports a class for formatting dates
  - Converts dates to readable strings like "25/12/2024 14:30:00"

- **Line 5: `import javax.swing.*;`**
  - Imports Swing GUI components (more modern than AWT)
  - Includes: `JFrame`, `JButton`, `JLabel`, `JTextField`, `JDialog`, `JOptionPane`
  - These create the visual interface

- **Line 6: `import javax.swing.table.DefaultTableModel;`**
  - Imports a class for creating tables
  - Used to display transaction history in a table format

- **Line 7: `import javax.swing.table.DefaultTableCellRenderer;`**
  - Imports a class for customizing how table cells look
  - Used to align text in table columns

---

## TRANSACTION CLASS (Lines 9-40)

This class represents a single transaction (like a deposit or payment).

```java
class Transaction {
```

**Line 9:** Declares a new class called `Transaction`. A class is like a blueprint for creating objects.

```java
    String type; // "Deposit", "Withdraw", "FD_Transfer", "FD_Withdraw", "Card_Payment"
    double amount;
    String date;
    String description;
    String cardType; // "Debit" or "Credit" for card payments
```

**Lines 10-14:** These are **instance variables** (fields) that store data about each transaction:
- **Line 10:** `type` - What kind of transaction (Deposit, Withdraw, etc.)
- **Line 11:** `amount` - How much money (using `double` for decimal numbers)
- **Line 12:** `date` - When the transaction happened
- **Line 13:** `description` - Additional details about the transaction
- **Line 14:** `cardType` - Which card was used (if any)

```java
    public Transaction(String type, double amount, String description, String cardType) {
```

**Line 16:** This is a **constructor** - a special method that runs when you create a new Transaction object. It takes 4 parameters (inputs).

```java
        this.type = type;
        this.amount = amount;
        this.description = description;
        this.cardType = cardType;
```

**Lines 17-20:** `this.` refers to the current object. These lines copy the input values into the object's fields.

```java
        SimpleDateFormat sdf = new SimpleDateFormat("dd/MM/yyyy HH:mm:ss");
        this.date = sdf.format(new Date());
```

**Lines 21-22:** 
- **Line 21:** Creates a date formatter that will format dates as "25/12/2024 14:30:00"
- **Line 22:** Gets the current date/time, formats it, and stores it in `this.date`

```java
    @Override
    public String toString() {
        return type + "|" + amount + "|" + date + "|" + description + "|" + cardType;
    }
```

**Lines 25-28:** 
- **Line 25:** `@Override` means we're replacing a built-in method
- **Line 26:** `toString()` converts the transaction to a string for saving to file
- **Line 27:** Combines all fields with `|` as separator (e.g., "Deposit|1000.0|25/12/2024|Cash Deposit|")

```java
    public static Transaction fromString(String str) {
        String[] parts = str.split("\\|");
        if (parts.length >= 4) {
            Transaction t = new Transaction(parts[0], Double.parseDouble(parts[1]), 
                parts.length > 3 ? parts[3] : "", parts.length > 4 ? parts[4] : "");
            if (parts.length > 2) t.date = parts[2];
            return t;
        }
        return null;
    }
```

**Lines 30-39:** This is a **static method** (can be called without creating an object):
- **Line 30:** Takes a string and converts it back to a Transaction object
- **Line 31:** Splits the string by `|` into an array
- **Line 32:** Checks if we have at least 4 parts
- **Lines 33-34:** Creates a new Transaction from the parts
- **Line 35:** Sets the date if available
- **Line 36:** Returns the transaction
- **Line 38:** Returns `null` if the string is invalid

---

## USER CLASS (Lines 42-213)

This class represents a bank user with all their account information.

```java
class User {
    String username;
    String password;
    double balance;
    double fdBalance;
```

**Lines 42-46:** Basic user information:
- `username` - Login name
- `password` - Login password
- `balance` - Current account balance
- `fdBalance` - Fixed Deposit balance

```java
    // Debit Card Details
    String debitCardNumber;
    String debitCVV;
    String debitExpiryDate;
    String debitCardType; // Visa, Master, RuPay
    String debitPIN; // 4-digit PIN
    boolean tapToPayEnabled;
    double monthlySpendingLimit;
    double dailySpendingLimit;
    double monthlySpent;
    double dailySpent;
```

**Lines 48-58:** Debit card information:
- `debitCardNumber` - 16-digit card number
- `debitCVV` - 3-digit security code
- `debitExpiryDate` - When card expires
- `debitCardType` - Brand (Visa/Master/RuPay)
- `debitPIN` - 4-digit PIN
- `tapToPayEnabled` - Whether tap-to-pay is on/off (boolean = true/false)
- `monthlySpendingLimit` - Maximum spending per month
- `dailySpendingLimit` - Maximum spending per day
- `monthlySpent` - How much spent this month
- `dailySpent` - How much spent today

```java
    // Credit Card Details
    String creditCardNumber;
    String creditCVV;
    String creditExpiryDate;
    String creditPIN; // 4-digit PIN
    double creditLimit;
    double creditUsed;
    int pendingEMIs;
    int cibilScore;
```

**Lines 60-68:** Credit card information:
- Similar fields as debit card
- `creditLimit` - Maximum credit available
- `creditUsed` - How much credit is currently used
- `pendingEMIs` - Number of pending Equated Monthly Installments
- `cibilScore` - Credit score (0-900)

```java
    // Transaction History
    ArrayList<Transaction> transactionHistory;
```

**Line 71:** `ArrayList` is like a resizable array. This stores all transactions for the user.

### CONSTRUCTOR 1 (Lines 73-102)

```java
    public User(String username, String password, double balance, double fdBalance) {
```

**Line 73:** Constructor that creates a new user with basic info. It will auto-generate card details.

```java
        this.username = username;
        this.password = password;
        this.balance = balance;
        this.fdBalance = fdBalance;
```

**Lines 74-77:** Store the basic information.

```java
        // Initialize debit card with default values
        this.debitCardNumber = generateCardNumber();
        this.debitCVV = generateCVV();
        this.debitExpiryDate = generateExpiryDate();
        this.debitCardType = generateCardType();
        this.debitPIN = generatePIN();
        this.tapToPayEnabled = true;
        this.monthlySpendingLimit = 100000;
        this.dailySpendingLimit = 50000;
        this.monthlySpent = 0;
        this.dailySpent = 0;
```

**Lines 79-89:** Initialize debit card:
- Calls helper methods to generate random card number, CVV, expiry, type, and PIN
- Sets tap-to-pay to enabled (true)
- Sets spending limits (₹1,00,000 monthly, ₹50,000 daily)
- Sets spent amounts to 0

```java
        // Initialize credit card with default values
        this.creditCardNumber = generateCardNumber();
        this.creditCVV = generateCVV();
        this.creditExpiryDate = generateExpiryDate();
        this.creditPIN = generatePIN();
        this.creditLimit = 50000;
        this.creditUsed = 0;
        this.pendingEMIs = 0;
        this.cibilScore = 750;
```

**Lines 91-99:** Initialize credit card similarly, with default credit limit of ₹50,000 and CIBIL score of 750.

```java
        // Initialize transaction history
        this.transactionHistory = new ArrayList<>();
```

**Line 102:** Creates an empty list to store transactions.

### CONSTRUCTOR 2 (Lines 105-136)

```java
    public User(String username, String password, double balance, double fdBalance,
                String debitCardNumber, String debitCVV, String debitExpiryDate, String debitCardType,
                String debitPIN, boolean tapToPayEnabled, double monthlySpendingLimit, double dailySpendingLimit,
                double monthlySpent, double dailySpent,
                String creditCardNumber, String creditCVV, String creditExpiryDate, String creditPIN,
                double creditLimit, double creditUsed, int pendingEMIs, int cibilScore,
                ArrayList<Transaction> transactionHistory) {
```

**Lines 106-112:** This constructor takes ALL user data as parameters. Used when loading from file.

**Lines 113-135:** Copies all the provided values into the object's fields.

### HELPER METHODS (Lines 138-177)

```java
    private String generateCardNumber() {
        Random rand = new Random();
        StringBuilder card = new StringBuilder();
        for (int i = 0; i < 16; i++) {
            if (i > 0 && i % 4 == 0) {
                card.append(" ");
            }
            card.append(rand.nextInt(10));
        }
        return card.toString();
    }
```

**Lines 138-148:** Generates a random 16-digit card number:
- **Line 139:** Creates a random number generator
- **Line 140:** `StringBuilder` is efficient for building strings
- **Line 141:** Loop 16 times (for 16 digits)
- **Lines 142-144:** Every 4 digits, add a space (for formatting)
- **Line 145:** Add a random digit (0-9)
- **Line 147:** Convert to string and return

```java
    private String generateCVV() {
        Random rand = new Random();
        return String.format("%03d", rand.nextInt(1000));
    }
```

**Lines 150-153:** Generates a 3-digit CVV:
- **Line 152:** `%03d` means "format as 3 digits with leading zeros" (e.g., "001", "042")

```java
    private String generateExpiryDate() {
        Random rand = new Random();
        int month = rand.nextInt(12) + 1;
        int year = 2025 + rand.nextInt(5);
        return String.format("%02d/%d", month, year);
    }
```

**Lines 155-160:** Generates expiry date:
- **Line 157:** Random month (1-12)
- **Line 158:** Random year (2025-2029)
- **Line 159:** Format as "MM/YYYY" (e.g., "03/2027")

```java
    private String generateCardType() {
        String[] types = {"Visa", "Master", "RuPay"};
        Random rand = new Random();
        return types[rand.nextInt(types.length)];
    }
```

**Lines 162-166:** Randomly picks a card type from the array.

```java
    private String generatePIN() {
        Random rand = new Random();
        return String.format("%04d", rand.nextInt(10000));
    }
```

**Lines 168-171:** Generates a 4-digit PIN (0000-9999).

```java
    public void addTransaction(Transaction transaction) {
        if (transactionHistory == null) {
            transactionHistory = new ArrayList<>();
        }
        transactionHistory.add(transaction);
    }
```

**Lines 173-177:** Adds a transaction to history:
- **Line 174:** Safety check - if history doesn't exist, create it
- **Line 177:** Add the transaction to the list

### OTHER METHODS

```java
    public void addInterestOnce() {
        double interest = fdBalance * 0.05; // 5% interest rate
        fdBalance += interest;
    }
```

**Lines 180-183:** Adds 5% interest to Fixed Deposit (called once per login).

```java
    public double getAvailableCredit() {
        return creditLimit - creditUsed;
    }
```

**Lines 185-187:** Calculates how much credit is still available.

```java
    @Override
    public String toString() {
        StringBuilder sb = new StringBuilder();
        sb.append(username).append(",").append(password).append(",").append(balance).append(",").append(fdBalance).append(",");
        // ... more appends ...
        return sb.toString();
    }
```

**Lines 189-211:** Converts user data to a string for saving to file. All fields separated by commas.

---

## MAIN APPLICATION CLASS (Lines 215-1383)

```java
public class BankManagementSystemGUI_TextFile extends JFrame {
```

**Line 215:** Main class that extends `JFrame` (creates a window).

### CLASS VARIABLES (Lines 216-225)

```java
    private static final String FILE_NAME = "bank_users.txt";
    private static HashMap<String, User> users = new HashMap<>();
    private User currentUser;
```

**Lines 216-218:**
- `FILE_NAME` - Name of the file where data is stored
- `users` - HashMap stores all users (key = username, value = User object)
- `currentUser` - The user currently logged in

```java
    private CardLayout cardLayout;
    private JPanel mainPanel, loginPanel, dashboardPanel;
    private JTextField usernameField;
    private JPasswordField passwordField;
    private JLabel balanceLabel, fdLabel, messageLabel;
    private boolean interestAddedThisSession = false;
```

**Lines 220-225:** GUI components:
- `CardLayout` - Switches between login and dashboard screens
- `JPanel` - Containers for organizing components
- `JTextField` - Text input box for username
- `JPasswordField` - Password input (hides characters)
- `JLabel` - Text display labels
- `interestAddedThisSession` - Prevents adding interest multiple times

### CONSTRUCTOR (Lines 227-248)

```java
    public BankManagementSystemGUI_TextFile() {
        setTitle("🏦 Bank Of Modi - Banking System");
        setSize(600, 600);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);
        setResizable(false);
```

**Lines 228-232:** Sets up the main window:
- Title, size (600x600 pixels)
- Closes program when X is clicked
- Centers window on screen
- Prevents resizing

```java
        loadUsers();
        cardLayout = new CardLayout();
        mainPanel = new JPanel(cardLayout);
        createLoginPanel();
        createDashboardPanel();
        mainPanel.add(loginPanel, "Login");
        mainPanel.add(dashboardPanel, "Dashboard");
        add(mainPanel);
        cardLayout.show(mainPanel, "Login");
        setVisible(true);
```

**Lines 234-247:**
- Load users from file
- Create card layout (for switching screens)
- Create login and dashboard panels
- Add panels to main panel
- Show login screen first
- Make window visible

### LOGIN PANEL (Lines 250-313)

```java
    private void createLoginPanel() {
        loginPanel = new JPanel(new GridBagLayout());
        loginPanel.setBackground(new Color(240, 248, 255));
```

**Lines 251-253:** Creates login panel with GridBagLayout (flexible grid) and light blue background.

```java
        // Bank Logo and Name
        JPanel headerPanel = new JPanel(new BorderLayout());
        JLabel logoLabel = new JLabel("🏛️", SwingConstants.CENTER);
        logoLabel.setFont(new Font("Arial", Font.PLAIN, 48));
        JLabel bankName = new JLabel("Bank Of Modi", SwingConstants.CENTER);
        bankName.setFont(new Font("Serif", Font.BOLD, 32));
        bankName.setForeground(new Color(0, 51, 102));
```

**Lines 257-269:** Creates header with logo emoji and bank name with styling.

```java
        JLabel title = new JLabel("🔐 Login to Your Account");
        usernameField = new JTextField(15);
        passwordField = new JPasswordField(15);
        JButton loginBtn = new JButton("Login");
        loginBtn.addActionListener(e -> loginUser());
```

**Lines 286-311:** Creates login form:
- Title label
- Username and password input fields
- Login button that calls `loginUser()` when clicked

### DASHBOARD PANEL (Lines 315-422)

```java
    private void createDashboardPanel() {
        dashboardPanel = new JPanel();
        dashboardPanel.setLayout(new BorderLayout());
        balanceLabel = new JLabel("Balance: ₹0", SwingConstants.CENTER);
        fdLabel = new JLabel("FD Balance: ₹0", SwingConstants.CENTER);
        messageLabel = new JLabel("Welcome!", SwingConstants.CENTER);
```

**Lines 316-324:** Creates dashboard with labels showing balance and messages.

```java
    private void updateDashboardButtons() {
        dashboardPanel.removeAll();
        // ... creates buttons based on user type (admin or regular user)
```

**Lines 336-422:** Dynamically creates buttons:
- **Admin users** get: Add User, Edit User, Delete User, View All Users
- **Regular users** get: View Balance, Deposit, Withdraw, FD options, Card views, Payment, History

### LOGIN FUNCTIONALITY (Lines 424-449)

```java
    private void loginUser() {
        String username = usernameField.getText().trim();
        String password = new String(passwordField.getPassword()).trim();
        if (users.containsKey(username)) {
            User u = users.get(username);
            if (u.password.equals(password)) {
                currentUser = u;
                messageLabel.setText("Welcome, " + username + "!");
                updateDashboardButtons();
                // Add interest once per login
                if (!username.equalsIgnoreCase("admin")) {
                    currentUser.addInterestOnce();
                }
                updateDashboard();
                cardLayout.show(mainPanel, "Dashboard");
                return;
            }
        }
        JOptionPane.showMessageDialog(this, "Invalid username or password!", "Error", JOptionPane.ERROR_MESSAGE);
    }
```

**Lines 425-448:** Login process:
1. Get username and password from fields
2. Check if username exists in users HashMap
3. Verify password matches
4. Set current user
5. Update dashboard
6. Add interest to FD (once per login)
7. Switch to dashboard screen
8. Show error if login fails

### MONEY OPERATIONS (Lines 457-544)

**Deposit (Lines 464-482):**
- Asks for amount
- Adds to balance
- Creates transaction record
- Saves to file
- Updates display

**Withdraw (Lines 484-502):**
- Checks sufficient balance
- Subtracts from balance
- Records transaction
- Saves and updates

**Transfer to FD (Lines 504-523):**
- Moves money from balance to FD
- Records transaction

**Withdraw from FD (Lines 525-544):**
- Moves money from FD back to balance
- Records transaction

### ADMIN FEATURES (Lines 546-659)

**Add User (Lines 547-586):**
- Shows input dialog
- Validates inputs
- Creates new user
- Saves to file

**Edit User (Lines 588-620):**
- Finds user
- Shows current values
- Updates user data
- Saves

**Delete User (Lines 622-641):**
- Confirms deletion
- Removes from HashMap
- Saves

**View All Users (Lines 643-659):**
- Creates table
- Displays all users (except admin)
- Shows in dialog

### CARD DISPLAY METHODS (Lines 661-1081)

**viewDebitCard() (Lines 662-799):**
- Creates dialog window
- Shows card visual with number, CVV, expiry
- Displays card type, tap-to-pay status
- Shows spending limits with progress bars
- All styled with colors and fonts

**viewCreditCard() (Lines 878-1081):**
- Similar to debit card
- Shows credit limit, available credit
- Displays credit utilization
- Shows pending EMIs
- Displays CIBIL score with color coding

**Helper Methods:**
- `createInfoSection()` - Creates styled information boxes
- `createInfoBox()` - Creates individual info boxes
- `createLimitRow()` - Creates progress bars for spending limits

### TRANSACTION HISTORY (Lines 1089-1169)

```java
    private void viewTransactionHistory() {
        JDialog dialog = new JDialog(this, "📜 Transaction History", true);
        // Creates table with columns: Date, Type, Amount, Description, Card Type
        // Sorts transactions by date (newest first)
        // Displays in scrollable table
    }
```

**Process:**
1. Creates dialog window
2. Creates table model with columns
3. Gets user's transaction history
4. Sorts by date (newest first)
5. Adds each transaction as a table row
6. Displays in scrollable table

### CARD PAYMENT (Lines 1171-1281)

```java
    private void payFromCard() {
        // Step 1: Ask for card number
        // Step 2: Verify card number matches user's card
        // Step 3: Ask for CVV and verify
        // Step 4: Ask for expiry date and verify
        // Step 5: Ask for PIN and verify
        // Step 6: Ask for payment amount
        // Step 7: Check limits (daily/monthly for debit, credit limit for credit)
        // Step 8: Process payment
        // Step 9: Update spending/credit used
        // Step 10: Record transaction
        // Step 11: Save to file
    }
```

**Detailed Flow:**
1. **Card Number:** User enters card number, system checks if it matches debit or credit card
2. **CVV:** User enters 3-digit CVV, system verifies
3. **Expiry:** User enters expiry date, system verifies
4. **PIN:** User enters 4-digit PIN (hidden input), system verifies
5. **Amount:** User enters payment amount
6. **Validation:**
   - For debit: Check daily/monthly limits, check balance
   - For credit: Check credit limit
7. **Process:** Deduct from balance (debit) or add to credit used (credit)
8. **Record:** Create transaction and save

### FILE HANDLING (Lines 1291-1377)

**loadUsers() (Lines 1292-1367):**
```java
    private void loadUsers() {
        users.clear(); // Clear existing users
        File file = new File(FILE_NAME);
        if (!file.exists()) {
            // Create default admin and test user
            users.put("admin", new User("admin", "1234", 10000, 5000));
            users.put("john", new User("john", "john123", 8000, 3000));
            saveUsers();
            return;
        }
        // Read file line by line
        // Parse each line (split by commas)
        // Handle different file formats (old vs new)
        // Recreate User objects
        // Load transaction history
    }
```

**Process:**
1. Clear existing users
2. Check if file exists
3. If not, create default users
4. If exists, read each line
5. Split line by commas
6. Handle different formats:
   - Old format (4 fields): username, password, balance, fdBalance
   - New format (22+ fields): includes all card details, PINs, transactions
7. Create User objects
8. Load transaction history

**saveUsers() (Lines 1369-1377):**
```java
    private void saveUsers() {
        try (PrintWriter pw = new PrintWriter(new FileWriter(FILE_NAME))) {
            for (User u : users.values()) {
                pw.println(u.toString()); // Write each user as a line
            }
        } catch (Exception e) {
            System.out.println("Error saving users: " + e.getMessage());
        }
    }
```

**Process:**
1. Open file for writing
2. Loop through all users
3. Convert each user to string (using toString method)
4. Write to file
5. Handle errors if file can't be written

### MAIN METHOD (Lines 1379-1382)

```java
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> new BankManagementSystemGUI_TextFile());
    }
```

**Line 1380:** `main` method - entry point of the program
**Line 1381:** `SwingUtilities.invokeLater()` - Ensures GUI is created on the correct thread
**Line 1381:** Creates a new instance of the application, which starts the constructor

---

## SUMMARY

### Key Concepts Explained:

1. **Classes:** Blueprints for creating objects (Transaction, User, BankManagementSystemGUI_TextFile)

2. **Objects:** Instances of classes (e.g., a specific user like "john")

3. **Variables:** Store data (username, balance, etc.)

4. **Methods:** Functions that perform actions (depositMoney, loginUser, etc.)

5. **GUI Components:** Visual elements (buttons, labels, text fields)

6. **Event Handling:** Code that runs when user clicks buttons

7. **File I/O:** Reading from and writing to text files

8. **Data Structures:**
   - `HashMap` - Stores users by username (key-value pairs)
   - `ArrayList` - Stores transactions (ordered list)

9. **Layout Managers:** Organize components on screen (GridBagLayout, BorderLayout, etc.)

10. **Exception Handling:** Try-catch blocks handle errors gracefully

### Program Flow:

1. **Start:** Main method creates application
2. **Initialize:** Constructor loads users, creates GUI
3. **Login:** User enters credentials, system verifies
4. **Dashboard:** User sees options based on their role
5. **Operations:** User performs actions (deposit, withdraw, view cards, etc.)
6. **Save:** All changes saved to file
7. **Logout:** User logs out, returns to login screen

### Important Features:

- **Security:** Password verification, PIN verification for payments
- **Validation:** Checks for sufficient balance, spending limits
- **Persistence:** All data saved to file, survives program restart
- **User Experience:** Clean GUI, error messages, confirmation dialogs
- **Transaction History:** Complete record of all financial activities

---

## END OF DOCUMENT

This document explains every major component of the Bank Management System code. Each section builds upon previous concepts, making it easier to understand the complete system.

**Note:** This is a simplified explanation for beginners. As you learn more Java, you'll understand advanced concepts like inheritance, polymorphism, and design patterns used in this code.

