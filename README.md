# JAVA-PRACTICUM-1-
JAVA practicum1 (BANK ACCOUNT)
class BankAccount {
    // Data members
    String accountHolderName;
    int accountNumber;
    String accountType;
    double accountBalance;
    // Parameterized Constructor
    BankAccount(String accountHolderName, int accountNumber,
                String accountType, double accountBalance) {
        this.accountHolderName = accountHolderName;
        this.accountNumber = accountNumber;
        this.accountType = accountType;
        this.accountBalance = accountBalance;
    }
    // Deposit method
    void deposit(double amount){
        if (amount > 0) {
            accountBalance = accountBalance + amount;
            System.out.println("Deposited Amount : " + amount);
            System.out.println("Current Balance  : " + accountBalance);
        }
        else if (amount == 0) {
            System.out.println("Deposit amount must be greater than zero.");
        }
        else {
            System.out.println("Invalid deposit amount.");
        }
    }
    // Withdraw method with amount
    void withdraw(double amount) {
        if (amount <= 0) {
            if (amount == 0) {
                System.out.println("Withdrawal amount must be greater than zero.");
            }
            else {
                System.out.println("Invalid withdrawal amount.");
            }
        }
        else if (amount > accountBalance) {
            System.out.println("Insufficient Balance");
        }
        else {
            accountBalance = accountBalance - amount;
            System.out.println("Withdrawn Amount  : " + amount);
            System.out.println("Current Balance   : " + accountBalance);
        }
    }
    // Overloaded withdraw method
    // Handles withdraw() without an argument
    void withdraw() {
        System.out.println("Withdrawal amount is required.");
    }

    // Balance enquiry method
    void balanceEnquiry() {

        System.out.println("Account Holder   : " + accountHolderName);
        System.out.println("Account Number   : " + accountNumber);
        System.out.println("Account Type     : " + accountType);
        System.out.println("Account Balance  : " + accountBalance);
    }

    // Main method
    public static void main(String[] args) {

        // Creating object using new keyword
        BankAccount account1 = new BankAccount(
                "Ravi",
                1001,
                "Savings",
                10000
        );
        System.out.println("========== ACCOUNT CREATED ==========");
        account1.balanceEnquiry();
        // Test Case 2
        System.out.println("\n========== TEST CASE 2 ==========");
        account1.deposit(5000);
        // Test Case 3
        System.out.println("\n========== TEST CASE 3 ==========");
        account1.withdraw(3000);
        // Test Case 4
        System.out.println("\n========== TEST CASE 4 ==========");
        BankAccount account2 = new BankAccount(
                "Ravi",
                1001,
                "Savings",
                12000
        );
        account2.withdraw(12000);
        // Test Case 5
        System.out.println("\n========== TEST CASE 5 ==========");
        BankAccount account3 = new BankAccount(
                "Ravi",
                1001,
                "Savings",
                10000
        );
        account3.withdraw(15000);
        // Test Case 6
        System.out.println("\n========== TEST CASE 6 ==========");
        account1.balanceEnquiry();
        // Test Case 7
        System.out.println("\n========== TEST CASE 7 ==========");
        account1.deposit(0);
        // Test Case 8
        System.out.println("\n========== TEST CASE 8 ==========");
        account1.deposit(-500);
        // Test Case 9
        System.out.println("\n========== TEST CASE 9 ==========");
        account1.withdraw(0);
        // Test Case 10
        System.out.println("\n========== TEST CASE 10 ==========");
        account1.withdraw();
        // Normal method calls using object
        System.out.println("\n========== NORMAL OBJECT METHOD CALLS ==========");
        account1.deposit(1000);
        account1.withdraw(500);
        account1.balanceEnquiry();
    }
}
